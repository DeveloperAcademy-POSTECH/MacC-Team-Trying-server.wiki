- 여러 기기에서 로그인을 허용할지?
  - 허용한다면, 여러 기기에 대해 Device Token을 저장해야 한다.
  - 허용하지 않는다면, 다른 기기에서 로그인시 다른 기기에서 사용중이라면 push를 이용해서 로그아웃시키고, 사용중이 아니라면 다른기기에서 로그인시 재로그인을 요구해야한다.

- [Mysql] Public key retrieval is not allowed 에러 해결
  - 에러가 발생하는 원인은 useSSL=false로 설정하고 allowPublicKeyRetrieval 설정을 하지 않은 경우입니다.
  - jdbc:mysql://localhost:3306/test_db?useSSL=false&allowPublicKeyRetrieval=true
  - [Reference]: [[Mysql] Public key retrieval is not allowed 에러 해결](https://deeplify.dev/database/troubleshoot/public-key-retrieval-is-not-allowed)

- Https - letsencrypt
  - [스프링 서버 HTTPS(Nginx, letsencrypt 활용) 적용](https://livelyoneweek.tistory.com/13)
  - [Spring Boot + Nginx 연동해서 배포하기](https://velog.io/@u-nij/Spring-Boot-Nginx-%EC%97%B0%EB%8F%99%ED%95%B4%EC%84%9C-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0)

- Python을 이용해서 csv 가게 정보를 mysql에 저장하기
  - [6 장 Python에서 MySQL데이터의 접근](http://bigdata.dongguk.ac.kr/lectures/DB/_book/python%EC%97%90%EC%84%9C-mysql%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9D%98-%EC%A0%91%EA%B7%BC.html)
  - [MySQL 데이타로드에서 일어날 수 있는 두가지 문제](https://koreabigname.tistory.com/14)
  - [[MacOS] ERROR 1290(HY000): The MySQL server is running with the --secure-file-priv option 해결하기](https://cocoze.tistory.com/93)
  - [CSV파일을 MySQL에 적재하는 세 가지 방법 비교](https://wooiljeong.github.io/server/csv-to-mysql/)
  - [python - configparser 기본 사용법](https://junho85.pe.kr/1452)
  - [[Python] argparse 사용법 (파이썬 인자값 추가하기)](https://brownbears.tistory.com/413)
  - [f-string 문자열에 변수 넣기 (3.6)](https://dejavuqa.tistory.com/270)
  - [파이썬 python replace 함수 치환](https://fhaktj8-18.tistory.com/entry/%ED%8C%90%EB%8B%A4%EC%8A%A4-pandas-replace-%ED%95%A8%EC%88%98-%EC%B9%98%ED%99%98)
  - [[pandas] 배열에 포함된 row만 남기기](https://soundprovider.tistory.com/entry/pandas-%EB%B0%B0%EC%97%B4%EC%97%90-%ED%8F%AC%ED%95%A8%EB%90%9C-row%EB%A7%8C-%EB%82%A8%EA%B8%B0%EA%B8%B0)
  - [Python DataFrame 문자열 포함 확인 str.contains()](https://ponyozzang.tistory.com/622)
  - [How to test if a string contains one of the substrings in a list, in pandas?](https://stackoverflow.com/questions/26577516/how-to-test-if-a-string-contains-one-of-the-substrings-in-a-list-in-pandas)
  - [R, Python 분석과 프로그래밍의 친구 (by R Friend)](https://rfriend.tistory.com/)

- RDS, ElastiCache, Docker
  - [아마존 RDS의 개념과 RDS와 EC2 연동하기](https://developer111.tistory.com/52)
  - [[AWS] Spring Boot로 ElastiCache 간단한 실습해보기](https://devlog-wjdrbs96.tistory.com/314)
  - [Ubuntu에 Redis-Cli 설치하려면?](https://webisfree.com/2017-11-07/ubuntu%EC%97%90-redis-cli-%EC%84%A4%EC%B9%98%ED%95%98%EB%A0%A4%EB%A9%B4)
  - [[Linux ]Ubuntu 22.04 에 Docker Desktop 설치하기(+추가설정)](https://velog.io/@denver_almighty/Linux-Ubuntu-22.04-%EC%97%90-Docker-Desktop-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0%EC%B6%94%EA%B0%80%EC%84%A4%EC%B2%AD)
  - [[Springboot + MySQL + Docker] 도커를 이용한 멀티 컨테이너 환경 구성 (Docker-compose)](https://velog.io/@dhk22/Springboot-MySQL-Docker-%EB%8F%84%EC%BB%A4%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EB%A9%80%ED%8B%B0-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%84%B1-Docker-compose)
  - [Docker Compose에서 각 서비스 컨테이너에 쓰이는 환경변수를 다루는 방법](https://seongjin.me/environment-variables-in-docker-compose/)
  - [[Docker] 도커 컨테이너 내부에서 외부 mysql 접속](https://gitlab.mintech.kr/-/snippets/140)
  - [Docker Docs - Using the “--env-file” option](https://docs.docker.com/compose/environment-variables/)
  - [[Docker] Ubuntu에 도커 설치하기](https://cigiko.cafe24.com/docker-ubuntu%EC%97%90-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0/)
  - [도커 권한문제 해결하기: "Got permission denied while trying to connect to the Docker daemon socket"](https://seulcode.tistory.com/557)
  - [Docker 배포하기](https://phin09.tistory.com/80)