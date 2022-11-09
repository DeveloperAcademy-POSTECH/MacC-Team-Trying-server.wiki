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