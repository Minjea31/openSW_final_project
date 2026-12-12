# 코로나19 시기 배달·교통 데이터 분석

오픈소스 소프트웨어 수업의 Python 기말 프로젝트입니다. 지역별 코로나19 확진자 수와 배달 주문 변화를 시각화하고, 2020년 이륜차 등록 현황과 교통사고 건수를 비교합니다.

![2020년 1월부터 12월까지의 이륜차 등록 대수와 사고 건수를 각각 그린 선 그래프](docs/motorcycle-2020.png)

## 코드와 데이터

| 경로 | 내용 |
| --- | --- |
| [Grouping.py](Grouping.py) | 지역별 코로나19·배달 주문·교통사고 데이터 처리 |
| [bike_plus.py](bike_plus.py) | 2020년 월별 이륜차 신고 현황 정리 |
| [main.py](main.py) | 지역별 비교와 이륜차·사고 건수 그래프 |
| [원본 CSV](openSW_final%20project_data/) | 날짜별 배달 자료, 지역별 확진자, 월별 이륜차 신고 및 교통사고 자료 |

## 실행

[Grouping.py](Grouping.py)와 [bike_plus.py](bike_plus.py)에 있는 Windows 절대 경로를 저장소 내 CSV 경로로 바꿉니다. 이륜차 등록 CSV를 읽을 때는 소스의 `CP949` 인코딩을 사용합니다. 저장소 루트를 기준으로 한 상대 경로를 쓰면 됩니다.

Python 3.10 환경에서 아래 패키지를 설치합니다. 실습 코드는 pandas 1.x의 `DataFrame.append()`를 사용합니다.

```bash
python -m pip install "numpy<2" "pandas==1.5.3" "matplotlib<3.9"
python main.py
```

그래프의 한글 레이블이 깨지면 [main.py](main.py)에 설정된 글꼴 이름을 시스템에 설치된 한글 글꼴로 맞춥니다.
