## EDA란?
**Exploratory Data Analysis** <br>
-> 데이터를 살펴보는 행동! csv파일 보고있기, list에 있는 값들을 살펴보기..

---
### 상관관계 (Correlation)
통계에서 한 변수가 변할 때, 다른 변수가 함께 변하면 상관관계가 있다고 함

### 상관분석 (Correlation Analysis)
두 확률 변수 간에 어떤 선형적 관계를 가지는지 분석하는 기법 <br> 상관계수를 이용해 측정 <br> 상관관계를 분석하는데 있어 가장 직관적인 방법은 산점도를 그려 직선의 형태와 가까운지 확인하는 것

### 상관계수 (Correlation Coefficient)
비교하고자 하는 두 확률 변수 X, Y가 함께 변하는 정도를 의미하며 r로 표현 <br>
상관계수는 -1~1 사이의 값을 가짐

![상관계수예시](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2F2cpOl%2FbtrKB1fLTlc%2FAAAAAAAAAAAAAAAAAAAAADJuM6KZNdMgiJk0Dd8FGi5nuT1tApyDLtFsfEDGoufy%2Fimg.png%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1774969199%26allow_ip%3D%26allow_referer%3D%26signature%3DKHapS3fba6lQEhl3ETOTbmNBrWY%253D)

### 상관계수를 찾기 위한 시각화
데이터 기반의 시각화 후 선형회귀선을 추가해본 사진

![상관계수시각화](https://img1.daumcdn.net/thumb/R1280x0.fpng/?fname=http://t1.daumcdn.net/brunch/service/user/7Pib/image/ruuyBZAaq1nd6LWzLJgJo3UpzEI.png)

---
## 상관관계를 확인하기 위한 방법
### 히트맵
데이터 값의 크기나 빈도에 따라 색상이 변함 <br>
각 변수별로 상관관계를 한눈에 파악할 수 있음

![히트맵 예시](https://mblogthumb-phinf.pstatic.net/MjAyNTAyMTRfNzUg/MDAxNzM5NTQwODk0Mjg4.4_u1bNzn7fCxjfitU83nEXrS-v0DYeJMnyR4boqb13og.0v2ykaNZjvqgYm89xsJelhJLGDeSnxqj5fYxI7I9nJUg.PNG/15._%ED%9E%88%ED%8A%B8%EB%A7%B5_(Heatmap).png?type=w800)

### pairplot
1. EDA 할 때 상관관계를 히트맵으로 볼 수 있었음 <br>
2. 이 때 어디에 값이 몰려있는지, 모양을 보고 싶으면 분포를 확인하면 됨 <br>

    **위 1, 2번 두 개를 한 번에 볼 수 있는 것이 pairplot**

다변량 데이터의 상관관계, 이상치, 클러스터링 패턴을 빠르게 파악할 수 있음

![pairplot예시](https://seaborn.pydata.org/_images/pairplot_1_0.png)