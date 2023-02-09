### :alarm_clock: 1. 게임 중 원하는 방의 원하는 이벤트 타이머 종료 처리 트러블 슈팅 :alarm_clock:
- :question: **문제상황** :grey_question:
    - 개별 방/이벤트마다 돌고 있는 Promise 객체로 감싼 게임 타이머를 식별하여 상황에 따라 원하는 타이머를 종료시킨 후 게임 턴을 재시작해야 하는 상황
    - clearTimeout 함수를 활용해 해결을 시도했으나 실패
        - 전역에 mapper 객체를 선언하고, Promise 블럭 안에서 mapper 객체의 key를 동적으로 할당하면서 타이머 함수를 선언 → 타이머 함수는 잘 작동함
        - 원하는 곳에서 clearTimeout함수를 사용하여 객체의 키 값으로는 원하는 타이머 함수를 특정할 수 없었음
- **해결전략** :sparkles:
    1. eval 함수
        - eval 함수를 사용하면 string 값으로 동적으로 네이밍과 함수 선언을 할 수 있음
    2. abort controller
    - node api 중 timer/promises는 abort controller 기능을 지원하며, setTimeout 타이머를 Promise 객체로 기본 생성해줌
    - mapper 객체에 abort controller와 setTimeout 함수를 선언해두고, 원하는 타이머를 abort할 수 있음
- :ballot_box_with_check: **해결 방법 선택**
    - eval 함수는 위치만 알면 해커가 악의적인 어떤 코드든 심을 수 있기 때문에 위험하다고 판단되어 대안에서 제외
    - 결론 : timer/promises 모듈에서 제공하는 abort controller를 매퍼 객체에 매핑하여 사용
        - timer/promises는 노드의 기본 제공 api이기 때문에 추가적인 설치도 필요 없었음
        - 프로미스 타이머는 옵션으로 미리 선언한 ac를 갖기 때문에 매퍼 객체의 키 값으로 ac를 특정할 수 있음
- :relaxed: **적용 후**
    - 타이머를 삭제함과 동시에 게임이 비 정상적으로 종료 되었다는 에러를 반환해야 했는데, abort controller를 사용하여 timer를 중지시키면 AbortError를 반환하기 때문에 게임을 중단 위해 추가적인 처리가 필요 없음

<br/><br/>

### :lock: 2. 카카오 오어스 로그인시 ERR EMPTY RESPONSE 에러 :key:
- :question: **문제상황** :grey_question:
    - 아직 로드밸런서를 달기 전, 단일 WAS 상태일때 발생한 문제
    - 서비스 배포 후 첫 일부 유저의 피드백 중 카카오 오어스 로그인시에 서비스 페이지로 redirect가 되지 않고, ERR EMPTY RESPONSE 에러가 난다는 제보가 있었음
    - 개발팀에서는 아무도 겪지 않았던 문제이고, 깃허브 오어스 로그인에서는 해당 문제가 발생하지 않아 처음에는 이를 개별 유저의 브라우저에 캐쉬가 너무 많이 쌓인 탓으로 생각하였음
    - 하지만 이러한 유저 피드백이 지속적으로 들어와 문제로 인식하게 됨
- **문제재현** :sweat_drops:
    - 해당 문제를 겪는 유저와 최대한 같은 상황을 연출하고자, 서비스 서버와 동일한 환경으로 구성된 테스트 DB를 새로 구성하여 최초 가입 조건을 만듬
    - 개발팀 크롬 브라우저의 인터넷 사용기록을 모두 삭제하고 서비스에 로그인 시도 → 첫 로그인시에 카카오 인증 페이지에서 로그인 후 ERR EMPTY RESPONSE 에러 페이지가 뜨면 서비스가 끊김을 확인
    - 에러가 난 페이지를 종료하고 다시 브라우저를 켜서 로그인 시도를 했을 때는, 크롬 브라우저에 카카오 로그인 기록이 남아 있어, 바로 서비스 페이지에 로그인이 완료된 채로 redirect가 잘 되었음
- **해결 전략** :sparkles:
    1. 코드확인
        - 동일한 코드로 로컬 환경에서 문제를 재현하였으나, 에러 없이 로그인이 잘 됨을 확인 하였기 때문에, 코드 단의 문제는 아니라고 판단
    2. nginx log 확인
        - 로컬과 배포환경의 차이가 nginx proxy 설정 밖에 없었으므로, 서버의 nginx error 로그를 확인해 보았음 → kakao 로그인 요청을 보내오는 도메인이 하나가 아니었음 ( logins.daum.net | kauth.kakao.com | accounts.kakao.com | gachimind.com )
    3. 구글링
        - 리버스 프록시 구성에서 SSE(Server Sent Event)와 같은 이벤트 스트림을 사용하는 경우 버퍼링 옵션을 비활성화 해야 함
        - nginx 1.18 버전 이상에서는  `proxy_buffering off;` 설정해야 SSE 이벤트 스트림을 받을 수 있음
        - 대부분의 경우, 브라우저에서 서버의 response를 오랫동안 받지 않을 때 나는 에러였는데, 우리 서비스의 경우, 로그인을 시도하고 바로 444에러를 발생시켰기 때문에 이와는 달라 보였음
    4. nginx http_referer 설정 확인
        - nginx config 파일 내 http_referer 설정에 지정된 url을 다시 한번 확인 → http_referer 설정에 허용되 도메인 외의 것이 들어오면 444(connection closed without response)를 반환하도록 설정 되어 있었음 → **ERR EMPTY RESPONSE 에러를 발생시키는 원인이었음을 확인함**
- :ballot_box_with_check: **문제 해결** :relaxed:
    - **(http_referer)** 이상한 도메인/ip에서 들어오는 요청을 차단하기 위해 설정했던 http_referer 설정에 nginx 로그로 확인된 모든 kakao 인증 서버의 도메인을 추가함
    - **(alias 설정)** 도메인 alias 설정을 통해 kakao와 daum 도메인으로 들어올 수 있는 다른 인증 도메이도 대비 함
    - **(문제 해결 확인)** 서버 개선 작업에 관한 사전 공지를 띄움 → 테스트 서버를 활용해 적용했던 nginx config 세팅을 미리 서비스 서버 nginx config 파일에 저장해 둠 → 서비스 서버에 접속 유저가 없는 시간대에, 확인 후 서버를 업데이트 → 브라우저에서 인터넷 사용 기록을 모두 삭제 및 서비스 db에서 개발팀의 아이디를 삭제하고 로그인 해보았을 때, 에러 없이 로그인 처리가 잘 됨을 확인

<br/><br/>

### :zap: 3. 게임 중 휘발성 데이터 처리 트러블 슈팅 :zap:
- :question: **문제상황** :grey_question:
    - 게임 진행에 필요한 모든 데이터를 DB를 거쳐 I/O를 하는 상황에서 테스트 했을 때, 게임을 한 판 진행하기 위해 DB에 I/O를 최대 120회 이상을 거치게 설계되어 있었음
    - 처음 유저가 방에 입장했을 때 단순 webRTC offer/answer를 보내기 위해 거쳐야 하는 DB I/O 횟수가 6번이었음, 이후에도 미디어를 켜고 끌때마다 이와 같은 횟수의 I/O를 거쳐야 했음 → 실제 테스트에서 미디어 교환 실패와 딜레이 발생
- **해결전략** :sparkles:
    - 원활한 webRTC 미디어 교환과 게임 진행을 위해 I/O가 많고 휘발성인 게임 데이터를 모두 RDBMS에 담는 것은 바람직하지 않다고 판단
    - 데이터 종류를 게임 진행 중 휘발되는 데이터와 게임 종료 후 저장해야 하는 영속적 종류로 나누어 휘발성은 인메모리에 저장하고, 나머지는 DB에 저장하는 형태로 수정
    - 게임 진행 데이터를 mapper 객체에 담아 인메모리 캐쉬 db **redis** vs **서버 메모리**에 저장
    - MySQL의 cache 기능 사용
- :ballot_box_with_check: **해결 방법 선택**
    - 인메모리 캐쉬 db인 redis를 붙이고자 하였으나, 개발 스케쥴상 여건이 되지 않는다고 판단 → 서버 메모리에 사용을 결정
        - **(update)** 로드밸런싱과 오토스케일링을 추가해야 할 필요성이 느껴져, 인프라 환경을 변경하였고, 이를 위해 elasticache redis를 활용하여 캐슁 전략을 사용
        - in-memory cache db를 선택할따, memcached와 비교하였는데, memcached의 경우, pub/sub 기능을 제공하지 않아 socket adaptor로 사용할 수 없어 redis로 선택
    - 빈번히 조회되지만, 값이 변하지 않는 keyword 데이터의 경우, MySQL db에 캐슁하여 사용하기로 결정
- :relaxed: **적용 후**
    - 유저의 방 입장/퇴장/게임 시작/턴 시작/턴 종료/게임 종료 시에만 각각 1~2회씩 DB를 거치는 것으로 I/O 횟수를 줄였으며, 게임 중 업데이트되는 데이터는 모두 mapping 객체에 담아 서버 메모리에 올려 사용
    - 유저가 한 판의 게임을 진행하기 위해 DB에 다녀와야 하는 횟수가 최대 50회 정도로 줄었음
    - 미디어 스트림을 교환하기 위해 DB를 조회하는 횟수를 6회 → 2회로 줄여 원활한 미디어 스트림이 가능하도록 개선하였음