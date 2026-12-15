---
layout: post
title: "Module3 차량 번호 기반 고객 검색 개선"
date: 2026-12-08 18:00:00 +0900
categories: [Database]
tags: [mysql, jpa, query, performance]
---

![표지: 차량 번호 기반 고객 검색 개선]({{ site.baseurl }}/assets/images/2026-12-08-plate-search-1.png)

차량 번호를 기반으로 하는 고객 검색을 개선해 보았다.

## 들어가며 (Situation)

![핵심: 측정, 조회 방식 개선, 재측정 검증]({{ site.baseurl }}/assets/images/2026-12-08-plate-search-2.png)

정비소 서비스 차곡의 고객 검색은 검색어가 이름, 전화번호, 차량 번호 중 어디에 들어 있어도 고객을 찾아 준다. 차량 번호는 고객 표가 아니라 차량 표에 따로 저장되어 있다.

이전 방식은 차량 번호를 확인할 때 고객 한 명마다 차량 표를 다시 조회해, 고객 수에 비례해 시간이 걸렸다. 이를 차량 표를 먼저 읽어 고객 id 목록을 만든 뒤 고객을 검색하도록 수정했다.

성능은 이전 방식의 시간을 먼저 측정하고, 조회 방식을 개선한 후 다시 측정해 비교했다.

## 문제 상황 (Task)

![진단: 측정 조건과 발견한 것]({{ site.baseurl }}/assets/images/2026-12-08-plate-search-3.png)

측정 조건은 다음과 같다.

| 항목 | 내용 |
|---|---|
| 환경 | MySQL 8, 로컬 프로젝트 |
| 데이터 | 하나의 DB에 정비소 4곳 |
| 정비소별 고객 수 | 1,000명, 10,000명, 30,000명, 100,000명 (전체 241,000명) |
| 검색어 | `1234` |

측정해 보니 고객마다 차량 정보를 반복 조회하고 있었다. 고객이 10만 명인 정비소에서는 검색에 약 2.2초가 걸렸다.

## 해결 과정 (Action)

### 먼저 시도한 것

처음에는 `replace` 함수를 의심해 빼 보았지만 시간은 같았다. `LEFT JOIN`, `UNION`, `COLLATE`를 바꿔 보아도 차이가 없었다. 효과가 있었던 것은 차량을 먼저 좁히는 방식이었다.

### 조회 방식 바꾸기

![개선: 10만 번에서 1번으로]({{ site.baseurl }}/assets/images/2026-12-08-plate-search-4.png)

개선 전에는 고객이 10만 명이면 차량 표를 10만 번 검색했다. 개선 후에는 차량 표를 한 번 먼저 읽어 `1234`에 해당하는 차량의 고객 id 목록을 모은다. 그 후 이름이나 전화번호가 검색어와 일치하거나, id가 목록에 있는 고객을 조회한다.

### 코드 비교

![코드 비교: 개선 전 쿼리와 개선 후 쿼리]({{ site.baseurl }}/assets/images/2026-12-08-plate-search-5.png)

한 번에 검색하던 쿼리를 두 단계로 나눴다. 아래는 읽기 쉽게 줄여 적은 쿼리이며, 실제 코드는 공백과 하이픈을 빼고 비교한다.

개선 전

```sql
select c from Customer c
where c.shopId = :shopId
  and ( 이름에 1234 있음
     or 전화에 1234 있음
     or exists ( select 1 from Vehicle v
                 where v.customerId = c.id
                   and 차량번호에 1234 있음 ) )
```

개선 후

```sql
-- 1단계: 차량 표를 한 번 읽어 고객 id 목록 만들기
select distinct v.customerId from Vehicle v
where 차량번호에 1234 있음

-- 2단계: 그 목록으로 고객 검색
select c from Customer c
where c.shopId = :shopId
  and ( 이름에 1234 있음
     or 전화에 1234 있음
     or c.id in :차주목록 )
```

JPQL로는 한 문장으로 쓰기 어려워 두 단계로 나눴다.

## 결과 (Result)

![결과: 고객 수별 검색 시간 표와 그래프]({{ site.baseurl }}/assets/images/2026-12-08-plate-search-6.png)

| 정비소 고객 수 | 개선 전 | 개선 후 | 배수 |
|---|---:|---:|---:|
| 1,000명 | 약 16ms | 약 7ms | 2.2배 |
| 10,000명 | 약 179ms | 약 50ms | 3.6배 |
| 30,000명 | 약 605ms | 약 207ms | 2.9배 |
| 100,000명 | 약 2,202ms | 약 832ms | 2.6배 |

그래프를 보면 고객 수가 늘어나는 만큼 검색 시간도 증가한다. 개선 전후를 비교하면 네 구간 평균 약 2.8배 빨라졌다. 고객 10만 명 기준 API 응답은 2.72초에서 1.17초로 줄었고, 응답 본문은 같았다.

### 한계

![한계]({{ site.baseurl }}/assets/images/2026-12-08-plate-search-7.png)

- 1,000명 이하에서는 두 방식 모두 수~십수 ms라 속도 차이를 체감하기 어렵다.
- 정비소 한 곳에 1만 명 이상의 데이터가 쌓일지는 알 수 없다.
- 고객이 많은 대형 정비소에서 유의미한 개선이다.
- 로컬 PC 한 대에서 측정한 값이라 실제 배포 환경에서는 다를 수 있다.
- 검색어에 걸리는 차량 id가 1,000개를 넘으면 코드가 개선 전 방식으로 돌아간다. 이 구간은 측정하지 않았다.

## 더 학습하면 좋은 개념

- **실행 계획 (EXPLAIN)**: DB가 쿼리를 어떤 순서로 처리하는지 보여 준다. 느린 원인을 추측이 아니라 근거로 확인할 수 있다.
- **세미조인 (Semijoin)**: MySQL이 `IN`, `EXISTS` 서브쿼리를 최적화하는 방식이다. 어떤 조건에서 적용되는지 알면 이번 쿼리의 동작을 더 깊이 이해할 수 있다.
- **B-Tree 인덱스와 LIKE**: `%1234%`처럼 와일드카드로 시작하는 검색에는 B-Tree 인덱스를 쓰지 못한다. 부분 검색이 왜 어려운지 알 수 있다.
- **n-gram 색인**: 글자를 일정한 길이의 조각으로 나눠 색인한다. 번호 중간의 조각을 찾는 검색의 다음 개선 후보이다.

### 수억 명이 쓰는 서비스는 검색을 어떻게 할까?

대규모 서비스는 검색 전용 시스템(Elasticsearch 등)이나 n-gram 색인을 사용해 데이터를 전부 훑지 않고 찾는 방법을 쓴다. 입력하는 대로 결과를 보여 주는 자동완성에는 앞글자 검색이 흔히 쓰인다. 차곡은 `%1234%`처럼 번호의 어느 조각이든 찾아야 해서 앞글자 검색만으로는 부족하다. n-gram 색인은 후보가 될 수 있지만, 이번에는 적용하거나 측정하지 않았다.

## 참고 자료

- [MySQL 8.4 - Semijoin and Antijoin Transformations](https://dev.mysql.com/doc/refman/8.4/en/semijoins-antijoins.html)
- [MySQL 8.4 - Comparison of B-Tree and Hash Indexes](https://dev.mysql.com/doc/refman/8.4/en/index-btree-hash.html)
- [MySQL 8.4 - ngram Full-Text Parser](https://dev.mysql.com/doc/refman/8.4/en/fulltext-search-ngram.html)
- [MySQL 8.4 - EXPLAIN Output Format](https://dev.mysql.com/doc/refman/8.4/en/explain-output.html)
