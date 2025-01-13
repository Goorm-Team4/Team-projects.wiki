# 👺 Liar Game
<br>

## Intro
AI를 활용한 라이어 게임  
<br>

## Stacks
- Front: React, styled-components
- Backend: Spring
- Design: Figma
<br>

## Functional Specification

### [메인 페이지]
| 메인 |
| ---------- |
|<img src="https://github.com/user-attachments/assets/c740953c-090d-4e29-89a8-1ec4641cdafd" alt="Main Page" width="400">|

- **방 만들기 (버튼)**  
  - 대기실 페이지 URL 생성 및 이동
  
- **플레이 방법 (버튼)**  
  - 플레이 방식 설명 팝업 생성
  
---

### [대기실 페이지]
| 방장 | 유저 |
|-----------|-----------|
|<img src="https://github.com/user-attachments/assets/8832f3a9-47d3-4de9-a55c-a71f866229c3" alt="Waiting Manager Page" width="400"> | <img src="https://github.com/user-attachments/assets/ad8176a2-551d-42df-b2d0-e472f449be2d" alt="Waiting User Page" width="400">|

- **링크 복사 (버튼)**  
  - 대기실 페이지 URL 복사

- **AI 플레이어 (- 버튼, + 버튼)**   
  - AI 플레이어 추가 및 삭제

- **게임 시작 (버튼)**  
  - 역할 분배 알림 페이지로 이동  
  - 최대 인원 초과 시 알림 표시

- **기능 상세**  
  - 최대 참여 인원: 6명 고정  
  - AI와 본인 분류 태그 표시  
  - **방장 권한:** AI 추가 및 게임 시작 가능  
  - 유저 퇴장 및 AI 제거 시 자동 정렬 (빈 공간 제거)

---

### [역할 분배 알림 페이지]
| 라이어 | 시민 |
|-----------|-----------|
|<img src="https://github.com/user-attachments/assets/b0c0b426-21b6-45ad-98b7-f0c5152ed603" alt="Liar Role Page" width="400"> | <img src="https://github.com/user-attachments/assets/c6279644-3432-4f0d-886b-4e8f1117774e" alt="Citizen Role Page" width="400">|

- **역할 출력**
  
  - 시민: 제시어 출력  
  - 라이어: 주제 출력  
  - 1.5초 동안 역할 출력 후 턴 페이지로 이동

---

### [턴 페이지]
| 본인 턴일 경우 | 본인 턴이 아닐 경우 |
|-----------|-----------|
|<img src="https://github.com/user-attachments/assets/06f41d3d-18e9-4b8e-841c-f337318b48fe" alt="Turn Page" width="400"> | <img src="https://github.com/user-attachments/assets/7b0299dd-48e1-46d4-860b-0c32633f49c0" alt="Turn Page" width="400"> |

- **입력창 및 전송 버튼**

  - 본인 턴일 경우만 활성화
  - 자신의 턴이 아닐 경우 입력 불가 처리
  - 전송 버튼 클릭 혹은 Enter 시 입력값 표시
    
- **기능 상세**
  
  - 랜덤으로 플레이어 턴 설정
  - 모든 플레이어는 1회씩 30초 동안 제시어 설명 가능  
  - 입력 내용 출력 전까지 말풍선에 `...` 표시
  - 전송 버튼 클릭 또는 30초 타임아웃 시 10초 동안 입력 내용 출력 후 다음 플레이어로 이동
    - 타임아웃 시 해당 시점까지 입력한 입력값 출력
  - 모든 턴 종료 후 라이어 투표 페이지로 이동  

---

### [라이어 투표 페이지]
| 투표 |
| -------- |
|<img src="https://github.com/user-attachments/assets/2e51f090-0abb-46a4-8aac-077e3eb9aea9" alt="Liar Vote Page" width="400">|

- **기능 상세**  
  - 10초 동안 라이어 투표 진행
  - 유저 위에 cursor 시, `hover` 효과 부여
  - 유저 클릭 시, 지목한 유저 알 수 있도록 `background` 효과 부여
  - 유저 테두리 내부 클릭: 투표 및 유저 하단에 투표자 아이콘 표시  
  - 클릭된 유저 다시 클릭: 투표 취소 및 투표자 아이콘 표시 제거
    
  - 시간 내 미투표 시: 무효표 처리  
  - 시간 종료 후
    - 지목 효과 초기화 
    - 페이지 아래에 무효표 인원 표시 
    - 당선된 유저 강조 효과 부여

---

### [최후 변론 페이지]
| 변론 |
| -------- |
|<img src="https://github.com/user-attachments/assets/821d54b7-a9a6-4490-8336-f1a99cc37381" alt="Argument Page" width="400">|

- **기능 상세**  
  - 30초 동안 최후 변론 진행
    
  - **동점 발생:** 라이어 투표 페이지로 이동  
  - **동점 미발생:** 찬반 투표 페이지로 이동  
  - **도배 제재:**  
    - 2초 기준 6번 이상 입력 시 10초간 채팅 금지  
    - 도배 제재 메시지 표시  
  - 채팅 글자 수 제한: 100자

---

### [찬반 투표 페이지]
| 찬반 투표 |
| ------- |
|<img src="https://github.com/user-attachments/assets/63179caa-b8dc-4976-9aea-00776350bb26" alt="Against Vote Page" width="400">|

- **찬성 및 반대 버튼**
  - 찬반 버튼 클릭 시, 클릭한 유저 아이콘을 버튼 하단에 표시
    
- **기능 상세**
  
  - 10초 동안 라이어 후보 찬반 투표 진행
    
  - **찬성 다수:**  
    - 라이어가 맞을 시: 최후의 저항 페이지 이동  
    - 라이어가 아닐 시: 라이어 승리 페이지 이동  
  - **반대 다수 또는 동점:** 턴 페이지로 이동  
  - 라이어 후보는 투표 불가

---

### [최후의 저항 페이지]
| 최후의 저항 |
| -------- |
|<img src="https://github.com/user-attachments/assets/373fe6e7-b98e-4a8a-b485-24dfa633cdc5" alt="Regist Page" width="400">|

- **입력창**
  - 입력은 라이어만 가능
    
- **기능 상세**  
  - 10초 동안 라이어가 예상 단어 입력
    
  - **결과:**  
    - 맞출 경우: 라이어 승리  
    - 틀릴 경우: 시민 승리  

---

### [결과 페이지]
| 라이어 승리 | 시민 승리 |
| -------- | -------- |
|<img src="https://github.com/user-attachments/assets/12de71ad-c7e6-4a81-a966-8f362d53eb5b" alt="Win Liar Page" width="400"> | <img src="https://github.com/user-attachments/assets/d2743921-6e22-4ce7-a202-a209bb7149ec" alt="Win Citizen Page" width="400">|

- **다시 하기 (버튼)**  
  - 새로운 대기실 페이지 생성 및 이동  
  - 가장 먼저 누른 사람이 방장이 됨  

- **홈으로 (버튼)**  
  - 메인 페이지 이동  

- **기타:**  
  - 승패 여부에 따라 유저 결과 표시

---

### 🛠 기타 기능
- **게임 중 유저 퇴장 처리**  
  - AI가 자동 대체  
  - 유저가 재입장 시 다시 유저로 대체

- **주제/단어 설정**  
  - 미리 정의된 DB에서 추출

- **닉네임 및 캐릭터 설정**  
  - 닉네임 및 캐릭터는 랜덤 지정
  - 닉네임 예시: `배고픈 거북이` `물먹는 하마`
  - 캐릭터 이미지 예시: `거북이` `하마`