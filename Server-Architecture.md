## 개요
서버의 전체구조를 설명하기 위한 문서


## 구조
* LoginServer(Load balancer)
  * 로그인/회원가입
  * 로드밸런싱(PcId를 모듈러 연산을 통해서 접속되어있는 게임서버로 뿌려줌)

* GameServer
  * 실제 게임 로직 담당

* CouchDB
  * 유저 데이터 저장 
  * 캐시 (memcache)

* 연결 관계
  * LoginServer <- GameServer(N개) 
  * LoginServer, GameServer -> CouchDB (로그인, 게임서버 모두 DB연결)


## CouchDB
CouchDB Buckets 구조를 대략적으로 설명한다.

* CouchBase
    * PcIdCounter : CouchBase의 Atomic 연산과 Add 연산을 이용해서 유일한 PcId 키 값을 받아온다.
    * PcAccount : PcId Key로 Value 저장
* Memcache
  * PcCache : PcId를 Key로 Pc가 현재 어느 게임서버에서 어떤 상태인지 저장
