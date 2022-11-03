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