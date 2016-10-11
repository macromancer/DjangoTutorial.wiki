# 0. Django Project 준비
## 0.1. Python 준비
### 0.1.1. Anaconda 설치
- **[Anaconda Download](https://www.continuum.io/downloads)** 에서 설치 파일 다운로드 후 실행
  - python2나 python3이나 아무거나 깔면 됨 (어차피 나중에 가상환경 만들 때는 python2 사용)
- 설치 막바지에 PATH에 추가하겠냐고 물으면 yes를 선택하자.
- 터미널을 재시작하고 `python -V` 명령을 실행했을 때 `Python x.x.xx :: Continuum Analytics, Inc.` 이렇게 출력되면 성공  
  

### 0.1.2. 가상환경 설정
- python2에 django package가 설치된 가상환경(이름을 django2로 하자)을 생성한다.  
  ``` $ conda create -n django2 django```
  - `conda env list` 명령으로 사용가능한 가상환경을 조회할 수 있다.
- `source activate django2` 명령으로 django2 가상환경을 활성화 한다.
  - 0.1.1 에서처럼 `python -V` 명령으로 python이 2.x 버전으로 실행되는지 확인한다.
  ```
  $ source activate django2
  (django2)$ python -V      
  Python 2.7.11 :: Continuum Analytics, Inc.
  ```
- `python -c "import django"` 명령을 실행했을 때 에러가 없으면 성공

### 0.1.3. django tutorial project 생성
- [django tutorial](https://docs.djangoproject.com/en/1.10/intro/tutorial01/)을 참고해서 Part 2까지 만들어보자. 만약 시간이 없다면 예제 코드를 사용한다.
'''
$ cd ~  
$ mkdir Projects  
$ cd Projects  
$ git clone https://github.com/macromancer/DjangoTutorial.git DjangoTutorial
$ cd DjangoTutorial
$ git checkout Part2   # Part2까지 작성된 Release checkout
'''
- django 버전을 확인한다.
 

# 1. Google App Engine Project 생성
## 1.0. Google App Engine Free Trial 신청
Google 계정에 로그인하고, [Google Cloud Platform Console](https://console.cloud.google.com)에 접속해보자. 이전에 Free Trial을 신청한 적이 없다면, 60일동안 $300의 Credit을 제공하는 [Free Trial 신청](https://cloud.google.com/free-trial/) 안내가 상단에 떠 있을 것이다. 만약 이전에 신청한 Free Tier가 만료되었다면, 새 Google 계정을 만들어 접속하면 신청 가능하다. 단, 해외 결제가 가능한 신용카드가 있어야 신청가능하다.

## 2.0. Project 생성
[Google Cloud Platform Console](https://console.cloud.google.com)에서



# 2. Google Cloud SQL 인스턴스 생성 및 연결
## 2.1. MySQL client 설치  
1세대는 mysql 5.5, 5.6 버전을 지원하고, 2세대는 5.6, 5.7 버전을 지원하므로, 5.6 버전 클라이언트를 설치하자.  
### 2.1.1 Ubuntu
- `apt-get` 명령으로 설치하면 된다.
```
$ mysql -V                                      # 현재 깔려있는 버전 확인
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install mysql-client-core-5.6    # 설치
$ mysql -V                                      # 설치된 버전 확인
```
### 2.1.2 Mac OS
이 [페이지](https://github.com/helloheesu/SecretlyGreatly/wiki/%EB%A7%A5%EC%97%90%EC%84%9C-mysql-%EC%84%A4%EC%B9%98-%ED%9B%84-%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)를 참고하자.

## 2.2. MySQL Python 설치
- Anaconda로 [MySQL Python](https://anaconda.org/alefnula/mysql-python) 패키지를 설치한다.  
  ```$ conda install -c alefnula mysql-python ```
  - MySQL sever나 client 가 설치되어있지 않으면 에러가 발생한다.
- `python -c "import MySQLdb"` 명령을 실행했을 때 에러가 없으면 성공
  - 만약에 라이브러리 관련 에러(`Library not loaded: libmysqlclient.18.dylib`)가 발생하면 여기 [답변](http://stackoverflow.com/questions/6383310/python-mysqldb-library-not-loaded-libmysqlclient-18-dylib)을 보고 심볼릭 링크를 만들어 준다.

## 2.3. Google Cloud SQL 인스턴스 생성 및 설정
cloud console의 [SQL](https://console.cloud.google.com/sql) 페이지에서 인스턴스를 생성할 수 있다. 1세대와 2세대가 있는데, 2세대는 MySQL 새 버전을 지원하고 가격이 저렴한 반면에, 응답속도가 늦고 대부분 설정을 콘솔 페이지가 아닌 mysql-client로 접속해서 설정해야 한다. GAE+Django 문서에는 1세대만 사용할 수 있다고 나와있지만, 2세대로도 연결 가능하다.

### 2.3.1 Google Cloud SQL 1세대
### 2.3.2 Google Cloud SQL 2세대
## 2.4. django 설정 및 배포