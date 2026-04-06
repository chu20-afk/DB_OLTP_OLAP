# DB 과제

주제: `SQLite`와 `DuckDB`를 비교하면서 `OLTP`와 `OLAP`의 차이를 확인하기

## 파일 구성

- [data/orders.csv]: 제공 데이터
- [assignment.ipynb]: 실습용 노트북
- [requirements.txt]: 설치 패키지

## 진행 방법

1. https://github.com/chu20-afk/DB_OLTP_OLAP.git
2. `requirements` (duckdb) 를 설치합니다. 
3. `assignment.ipynb` 읽으면서 `TODO` 부분만 채웁니다.
4. 결과 6번을 캡처해서 제출합니다.


## 설치

```bash
python3 -m pip install -r requirements.txt
```

## 제출물

- 파일 크기 비교 화면 1장
- OLTP 실습 결과 화면 1장
- OLAP 실습 결과 화면 1장
- 최종 정리 화면 1장

## 과제 목표

- 어떤 업무가 `OLTP`인지, 어떤 업무가 `OLAP`인지 구분하기
- 같은 데이터를 서로 다른 DBMS에 저장했을 때 파일 크기와 실행 시간이 달라질 수 있음을 확인하기
- `SQLite`는 OLTP 예시, `DuckDB`는 OLAP 예시로 이해하기
