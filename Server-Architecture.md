## 개요
서버의 전체구조를 설명하기 위한 문서


## 구조
* LoginServer(Load balancer)
  * 로그인/회원가입
  * 로드밸런싱(PcId를 모듈러 연산을 통해서 접속되어있는 게임서버로 뿌려줌)

* GameServer
  * 실제 게임 로직 담당

* Database(Couchbase)
  * 유저 데이터 저장 
  * 캐시 (memcache)

