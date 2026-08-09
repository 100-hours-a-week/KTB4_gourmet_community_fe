<p align="center">
  <img src="./docs/images/logo.png" width="140" alt="Gourmet Community Logo" />
</p>

<h1 align="center">Gourmet Community</h1>

<p align="center">
  게시글을 통해 정보를 공유하고 친구와 실시간으로 소통할 수 있는 개발 학습 커뮤니티 서비스
</p>

---

## Front-end 소개

**Gourmet Community**는 게시글을 통해 개발 경험과 학습 정보를 공유하고,  
친구 추가, 실시간 알림, 1:1 채팅을 통해 사용자 간 소통할 수 있도록 구현한 개발 학습 커뮤니티 서비스입니다.

React 기반 SPA로 게시판, 검색, 친구, 알림, 채팅 UI를 구현했으며  
Spring Boot REST API와 SSE, WebSocket/STOMP를 연동하여 실시간 기능까지 구현했습니다.

### 개발 정보

- 개발 기간: 2026.06 ~ 2026.08
- 개발 인원: 1명
- 담당: Front-end / Back-end
- 형태: 개인 프로젝트

---

## 🛠 사용 기술

### Front-end

- React 19
- Vite 8
- React Router 8
- JavaScript
- CSS
- Fetch API
- Context API / Custom Hooks

### 실시간 통신

- **SSE** - 댓글, 좋아요, 친구 요청 실시간 알림
- **WebSocket / STOMP** - 1:1 실시간 채팅
- **Presence** - 사용자 온라인 / 오프라인 상태 관리
- **Typing Event** - 상대방 입력 중 상태 표시

---

## 🔗 관련 링크

### Back-end

[Back-end GitHub](https://github.com/100-hours-a-week/KTB4_gourmet_community_be)

### 프로젝트 영상

[프로젝트 시연 영상](https://drive.google.com/file/d/1Fiyv7lNETs2dxzbJxfoM5fhiPRzSPUek/view?usp=sharing)

---

## ✨ 주요 기능

### 게시판

- 자유 / 질문 / 학습 기록 / 프로젝트 모집 게시판
- 게시글 작성 / 조회 / 수정 / 삭제
- 댓글 작성 / 수정 / 삭제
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

- 댓글 / 좋아요 / 친구 요청 알림
- 읽음 / 안읽음 관리
- 전체 읽음 처리
- 새로고침 후 SSE 재연결

### 1:1 채팅

- WebSocket 기반 실시간 메시지 송수신
- 메시지 읽음 처리
- 채팅방별 미읽음 메시지 표시
- 상대방 입력 중 표시
- 온라인 / 오프라인 상태 표시
- 채팅방 목록 및 최근 메시지 표시
- 연결 종료 시 WebSocket 자동 재연결

---

## 📂 폴더 구조

```text
Gourmet_Community_FE
├── docs
│   └── images
├── public
├── src
│   ├── api
│   ├── components
│   │   ├── chat
│   │   └── common
│   ├── constants
│   ├── contexts
│   ├── events
│   ├── hooks
│   ├── layouts
│   ├── pages
│   ├── routes
│   ├── styles
│   ├── utils
│   ├── App.jsx
│   └── main.jsx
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

### 1. 채팅방 전환 시 이전 채팅방 상태가 남는 문제

채팅 목록에서 다른 사용자와의 대화방으로 이동했을 때 이전 방의 메시지 상태가 새로운 방에 남아  
서로 다른 채팅방의 메시지가 섞이고, 이전 방의 `sequence`를 기준으로 잘못된 읽음 요청이 전송되는 문제가 발생했습니다.

원인을 확인해보니 URL의 `roomId`는 변경되지만 기존 컴포넌트의 메시지 상태가 재사용되고 있었고,  
새로운 채팅방의 최초 메시지를 조회할 때도 기존 `messages`와 결과를 병합하고 있었습니다.

채팅방 ID 변경 시 화면 상태를 분리하고, 새로운 방의 최초 조회 결과는 이전 메시지와 병합하지 않도록 수정했습니다.  
이를 통해 메시지, 읽음 위치, 입력 상태 등 채팅방 단위의 상태가 서로 영향을 주지 않도록 개선했습니다.

### 2. Presence 초기 상태와 실시간 이벤트의 동기화 문제

상대방이 이미 온라인인 상태에서 채팅방에 진입하면  
Presence 이벤트가 새롭게 발생하지 않아 `상태 확인 중`으로 계속 남는 경우가 있었습니다.

실시간 이벤트만으로 현재 상태까지 복원하려 했던 것이 원인이었습니다.

채팅방 진입 시에는 REST 조회를 통해 **현재 Presence Snapshot**을 먼저 확보하고,  
그 이후의 온라인 / 오프라인 변경만 WebSocket 이벤트로 반영하도록 역할을 분리했습니다.

이를 통해 `초기 상태 조회`와 `실시간 상태 변화`를 각각 다른 책임으로 처리하도록 개선했습니다.

### 3. 친구 요청 수락 후 화면 상태가 즉시 갱신되지 않는 문제

친구 요청을 수락해도 요청을 보낸 사용자의 친구 목록에는  
새로고침하기 전까지 변경된 상태가 반영되지 않는 문제가 있었습니다.

요청을 처리한 브라우저의 REST 응답만으로 화면 상태를 변경하고 있었기 때문에  
다른 사용자의 화면에서는 변경 사실을 알 수 없는 것이 원인이었습니다.

친구 상태 변경을 SSE 이벤트와 연결하여 상대방의 수락 결과가 도착하면  
관련 친구 및 요청 상태를 다시 반영하도록 수정했습니다.

이를 통해 서버의 상태 변경과 클라이언트의 화면 상태가 실시간으로 동기화되도록 개선했습니다.

### 4. macOS 한글 IME 조합 중 Enter 입력 문제

macOS 환경에서 한글 입력 중 Enter를 누르면  
현재 IME가 조합 중인 문자열이 메시지 전송 이후 다시 입력되어 일부 글자가 중복 전송되는 문제를 확인했습니다.

Windows 환경에서는 재현되지 않았으며, macOS의 한글 입력 시 표시되는 조합 영역과  
`compositionstart`, `compositionend`, `keydown` 이벤트의 발생 순서가 브라우저마다 다를 수 있다는 점을 확인했습니다.

현재 `isComposing`, Composition Event와 키보드 이벤트를 분리하여  
IME 조합 확정용 Enter와 실제 메시지 전송용 Enter를 구분하는 방향으로 보완하고 브라우저별 동작을 검증하고 있습니다.

---

## 💭 프로젝트 후기

초기에는 React를 이용해 REST API 기반의 게시판 화면을 구현하는 것이 중심이었지만,  
친구, 알림, 1:1 채팅 기능을 추가하면서 프론트엔드에서 관리해야 하는 상태의 범위와 생명주기가 크게 달라졌습니다.

특히 실시간 기능을 구현하면서 단순히 데이터를 빠르게 받아오는 것보다  
**어떤 통신 방식이 기능의 성격에 적합한지, 최초 상태와 이후 변경 이벤트를 어떻게 구분할지, 연결이 끊기거나 화면이 전환됐을 때 기존 상태를 어떻게 정리할지**가 더 중요하다는 것을 경험했습니다.

알림은 서버에서 클라이언트로 전달하는 단방향 이벤트가 중심이기 때문에 SSE를 사용하고,  
메시지 전송과 읽음 상태, 입력 중 상태처럼 양방향 상호작용이 필요한 채팅에는 WebSocket/STOMP를 사용했습니다.

또한 채팅 기능에서는 메시지를 단순 배열에 추가하는 방식에서 끝내지 않고  
채팅방별 상태 격리, 메시지 순서, 읽음 위치, 재연결, Presence, 입력 중 상태 등을 각각 분리해서 관리했습니다.  
낙관적으로 화면에 추가한 메시지와 서버에서 전달된 메시지가 중복되지 않도록 `clientMessageId`를 기준으로 병합하는 방식도 적용했습니다.

기능이 많아질수록 페이지 컴포넌트 하나에 모든 로직을 넣는 방식으로는 상태 흐름을 추적하기 어렵다고 판단하여  
API 호출, 전역 연결 상태, 채팅방별 실시간 상태, 화면 컴포넌트의 책임을 Context와 Custom Hook, 컴포넌트로 분리하는 방향으로 구조를 개선했습니다.

이 프로젝트를 통해 React의 상태 변경 자체보다  
**상태의 소유 위치와 갱신 시점, 비동기 요청과 실시간 이벤트 간의 경쟁 상태, 컴포넌트 생명주기와 외부 연결의 관계를 설계하는 것이 안정적인 프론트엔드를 만드는 핵심**이라는 점을 배울 수 있었습니다.
