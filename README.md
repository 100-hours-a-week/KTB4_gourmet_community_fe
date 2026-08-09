<p align="center">
  <img src="./docs/images/logo.png" width="140" alt="Gourmet Community Logo" />
</p>

<h1 align="center">Gourmet Community</h1>

<p align="center">
  게시글을 통해 정보를 공유하고 친구와 실시간으로 소통할 수 있는 커뮤니티 서비스
</p>

---

## Front-end 소개

**Gourmet Community**는 자유로운 게시글 작성과 정보 공유뿐만 아니라  
친구 추가, 실시간 알림, 1:1 채팅을 통해 사용자 간 소통할 수 있도록 구현한 커뮤니티 서비스입니다.

React를 기반으로 게시판, 검색, 친구, 알림, 채팅 UI를 구현하고  
Spring Boot REST API 및 SSE, WebSocket과 연동했습니다.

### 개발 정보

- 개발 인원: 1명
- 담당: Front-end / Back-end
- 형태: 개인 프로젝트

---

## 🛠 사용 기술

### Front-end

- React 19
- Vite 8
- React Router
- JavaScript
- CSS
- Fetch API

### 실시간 통신

- **SSE** - 댓글, 좋아요, 친구 요청 실시간 알림
- **WebSocket / STOMP** - 1:1 실시간 채팅
- **Presence** - 사용자 온라인 / 오프라인 상태
- **Typing Event** - 상대방 입력 중 상태 표시

---

## 🔗 관련 링크

### Back-end

[Back-end GitHub](https://github.com/100-hours-a-week/KTB4_gourmet_community_be)

### 프로젝트 영상

[프로젝트 시연 영상](VIDEO_URL)

---

## ✨ 주요 기능

### 게시판

- 자유 / 질문 / 학습 기록 / 프로젝트 모집 게시판
- 게시글 작성, 조회, 수정, 삭제
- 댓글 작성 및 삭제
- 게시글 좋아요
- 제목 / 내용 / 작성자 통합 검색
- 최근 7일 기준 인기 게시글

### 사용자 및 친구

- 회원가입 / 로그인
- 프로필 및 비밀번호 수정
- 회원 탈퇴
- 사용자 검색
- 친구 요청 / 수락 / 거절
- 친구 목록 관리

### 실시간 알림

- 댓글 알림
- 좋아요 알림
- 친구 요청 알림
- 읽음 / 안읽음 관리
- 전체 읽음 처리
- 새로고침 후 SSE 자동 재연결

### 1:1 채팅

- WebSocket 기반 실시간 메시지 송수신
- 메시지 읽음 처리
- 채팅방별 미읽음 메시지 표시
- 상대방 입력 중 표시
- 온라인 / 오프라인 상태 표시
- 채팅방 목록 및 최근 메시지 표시
- WebSocket 연결 종료 시 자동 재연결

---

## 📂 폴더 구조

```text
Gourmet_Community_FE
├── public
├── src
│   ├── api
│   ├── components
│   │   ├── chat
│   │   └── common
│   ├── contexts
│   ├── hooks
│   ├── pages
│   ├── styles
│   └── utils
├── docs
│   └── images
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

---

## 🖥️ 서비스 화면

### 홈 화면

| **로그인** | **회원가입** |
| --- | --- |
| ![로그인](./docs/images/login.png) | ![회원가입](./docs/images/signup.png) |

<br>

### 게시글 목록

| **자유 게시판** | **질문 게시판** | **학습 기록** | **프로젝트 모집** |
| --- | --- | --- | --- |
| ![자유 게시판](./docs/images/boardsfree.png) | ![질문 게시판](./docs/images/boardsquestion.png) | ![학습 기록](./docs/images/boardsstudy.png) | ![프로젝트 모집](./docs/images/boardsproject.png) |

<br>

### 게시물 작성 / 상세 / 수정 / 삭제

| **게시물 작성** | **게시물 상세** | **게시물 수정** | **게시물 삭제** |
| --- | --- | --- | --- |
| ![게시물 작성](./docs/images/postboardfree.png) | ![게시물 상세](./docs/images/postdetail.png) | ![게시물 수정](./docs/images/postedit.png) | ![게시물 삭제](./docs/images/postdelete.png) |

<br>

### 인기 게시글

| **인기 게시글** |
| --- |
| ![인기 게시글](./docs/images/hotpost.png) |

<br>

### 댓글 목록 / 등록 / 수정 / 삭제

| **댓글 목록** | **댓글 등록** | **댓글 수정** | **댓글 삭제** |
| --- | --- | --- | --- |
| ![댓글 목록](./docs/images/commentlist.png) | ![댓글 등록](./docs/images/commentcreate.png) | ![댓글 수정](./docs/images/commentedit.png) | ![댓글 삭제](./docs/images/commentdelete.png) |

<br>

### 프로필 수정 / 비밀번호 수정 / 회원 탈퇴 / 로그아웃

| **프로필 수정** | **비밀번호 수정** | **회원 탈퇴** | **로그아웃** |
| --- | --- | --- | --- |
| ![프로필 수정](./docs/images/profileedit.png) | ![비밀번호 수정](./docs/images/profilepassword.png) | ![회원 탈퇴](./docs/images/deleteuser.png) | ![로그아웃](./docs/images/logout.png) |

<br>

### 통합 검색

| **통합 검색** |
| --- |
| ![통합 검색](./docs/images/search.png) |

<br>

### 친구

| **친구 검색 및 추가** | **친구 목록** | **친구 요청** | **친구 수락** |
| --- | --- | --- | --- |
| ![친구 검색 및 추가](./docs/images/friendsearch.png) | ![친구 목록](./docs/images/friends.png) | ![친구 요청](./docs/images/friendrequest.png) | ![친구 수락](./docs/images/friendresponse.png) |

<br>

### 실시간 알림

| **알림 목록** |
| --- |
| ![실시간 알림](./docs/images/notification.png) |

<br>

### 실시간 채팅

| **채팅 목록** | **친구별 1:1 채팅** |
| --- | --- |
| ![채팅 목록](./docs/images/chats.png) | ![친구별 채팅](./docs/images/chatsid.png) |

---

## 🔧 트러블 슈팅

### 채팅방 전환 시 이전 채팅방 상태가 남는 문제

채팅 목록에서 다른 사용자와의 대화방으로 이동했을 때 이전 채팅방의 메시지 상태가 새로운 채팅방에 남아  
새로운 방의 메시지와 섞이거나 잘못된 읽음 요청이 발생하는 문제가 있었습니다.

채팅방 ID를 기준으로 화면 상태를 분리하고, 새로운 채팅방 최초 조회 시 이전 메시지를 병합하지 않도록 수정하여  
각 채팅방의 메시지와 읽음 상태가 독립적으로 관리되도록 개선했습니다.

### Presence 초기 상태 동기화 문제

상대방이 이미 접속 중인 상태에서 채팅방에 처음 진입하면  
온라인 상태를 바로 확인하지 못하고 `상태 확인 중`으로 남는 문제가 있었습니다.

상대 사용자 ID가 확정된 이후 현재 Presence 상태를 조회하고,  
이후 온라인 상태 변화는 WebSocket 이벤트를 통해 갱신하도록 초기 상태 조회와 실시간 상태 변경을 분리했습니다.

---

## 💭 프로젝트 후기

React를 이용한 화면 구현뿐만 아니라 REST API, SSE, WebSocket을 실제 서비스 기능과 연결하면서  
비동기 상태와 실시간 데이터의 흐름을 다루는 경험을 할 수 있었습니다.

특히 채팅방 전환, Presence 초기 동기화, 실시간 알림과 같이 단순 화면 구현만으로는 드러나지 않는 문제를 직접 확인하고 개선하면서  
사용자 상태와 컴포넌트 생명주기를 안정적으로 관리하는 방법을 고민할 수 있었습니다.
