
## 🎯 FitFriends MSA 구조 설계 및 Participations 도메인 분리 고민 공유

현재 FitFriends 서비스의 ERD는 다음과 같습니다:

![755b310a-6284-4a95-8b66-94552914cbce](https://github.com/user-attachments/assets/8da4c6bc-2948-4ea9-b14b-05be261a958a)


현재 다음과 같이 3개의 서비스로 분리가 되어 있습니다:
* `post-service`
  * posts, tags 테이블 관리
* `match-service`
  * matches, participations 테이블 관리
* users-service
***

  * users 테이블 관리


***


## 🤔 Participations 도메인을 분리해야 할까?

이 부분에 대한 고민 끝에, Participations는 별도의 서비스로 분리하지 않고 match-service에 포함시키는 것이 좋다는 결론을 ChatGPT가 잘 설명해줘서 공유합니다!


***


### ✅ 추천하는 MSA 분할 구조

1️⃣ User Service (사용자 관리)
* 관리 테이블: users
* 기능:
  * 회원가입, 로그인, 인증
  * 사용자 프로필 관리 (이름, 성별, 나이, 레벨 등)
  * 사용자 통계 (출석률, 승률 등)


***


2️⃣ Match Service (매칭 관리)
* 관리 테이블: matches, participations
* 기능:
  * 매칭 생성/수정/삭제
  * 참여 등록/취소, 출석, 승패 관리
  * 경기 결과 처리

***


3️⃣ Post Service (게시글 관리)
* 관리 테이블: posts, tags
* 기능:
  * 모집 게시글 생성/수정/삭제
  * 태그 기반 검색 및 필터링
  * 관심 있는 매칭 탐색


***


🔄 서비스 간 통신 구조
* User Service ↔ Match Service
  * 사용자 ID 검증 (API or 메시지 큐)
* User Service ↔ Post Service
  * 게시글 작성 시 사용자 ID 검증
* Post Service ↔ Match Service
  * 게시글과 매칭 연결 (match_id 기준)


***


🧩 Participations 도메인 분리를 안 하는 이유

✅ 포함시키는 게 더 나은 경우
* participations는 matches와 강하게 결합되어 있음
* 참여 상태, 출석, 승패 정보는 매칭의 일환으로 간주 가능
* 불필요한 마이크로서비스를 줄일 수 있음
* 매칭 관련 쿼리가 간결해짐

📌 예시 구조

match-service에서 아래 기능 포함:
* 참여 등록/취소 API
* 출석/승패 관리
* 참여 리스트 조회 (User 기준)


***


🧠 언제 분리할 수 있을까?

✅ 분리 고려할 만한 경우
* 승인 요청, 출석률 계산, 알림 발송 등의 복잡한 참여 로직이 생기는 경우
* participations의 기능이 단순 CRUD를 넘어서게 될 때
* 이벤트 기반으로 출석률/승률 등의 통계 처리 필요 시


***

✅ 결론

현재는 participations 테이블을 match-service에 포함하는 것이 가장 적절함.
다만, 향후 복잡한 참여 로직이 추가된다면 분리를 고려할 수 있음.

