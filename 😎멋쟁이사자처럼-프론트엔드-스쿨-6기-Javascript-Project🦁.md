# Team. 6 CAN DO IT
<p align="center"><img src="https://github.com/JS-Project-Karly-6-can-do-it/js-project-karly/assets/31871923/1f34eac7-8041-44cb-8571-4a2784452cf0" width="40%"></p>

# Member
Name | GitHub 
----- | ----- 
**권혜미** | https://github.com/GwonH
**김승연** | https://github.com/sssseungk
**백수빈** | https://github.com/BBIIN
**신현주** | https://github.com/shju0317

# Project. 마켓칼리
[📑 발표 자료](https://docs.google.com/presentation/d/1nFO8Z8hW0dYeKs8GheWNfc6Zeaj1I3wIgI2JctmnzzU/edit?pli=1#slide=id.p)

### 기술스택
![tailwindcss-icon](https://github.com/GwonH/project-taing/assets/130988491/276535d3-2164-47df-8990-3c07aac006eb) <img src="https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white"> <img src="https://img.shields.io/badge/git-F05032?style=for-the-badge&logo=git&logoColor=white"> <img src="https://img.shields.io/badge/github-181717?style=for-the-badge&logo=github&logoColor=white"> <img src="https://img.shields.io/badge/html5-E34F26?style=for-the-badge&logo=html5&logoColor=white"> <img src="https://img.shields.io/badge/css-1572B6?style=for-the-badge&logo=css3&logoColor=white"> <img src="https://img.shields.io/badge/javascript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black%22%3E">
### 요구사항
- 슬라이드가 필요한 ui에서는 [**[swiper.js](https://swiperjs.com/)**](https://swiperjs.com/)를 사용해주세요.
    - 각 슬라이드를 데이터로 받아 동적으로 렌더링 되도록 만들어주세요.
    - 슬라이드의 `prev`, `next` 버튼도 구현해주세요.
    - 키보드 키로도 작동되도록 구현해주세요.
- [[localStorage](https://developer.mozilla.org/ko/docs/Web/API/Window/localStorage)](https://developer.mozilla.org/ko/docs/Web/API/Window/localStorage)를 사용하여 “최근 본 항목”의 UI를 구성해주세요.
- “마이크로 애니메이션”이 필요하다면 추가해주세요.
- “회원가입 기능”을 구현해주세요.
    - 최소한 이메일, 비밀번호 입력 필드(`input`), 제출 버튼(`button`)을 가지도록 구성해주세요.
- 이메일과 비밀번호의 유효성을 확인합니다.
    - 이메일 조건 : 최소 `@`, `.` 포함
    - 비밀번호 조건 : 특수문자 포함 최소 6자 - 최대 16자
    - 이메일과 비밀번호가 모두 입력되어 있고, 조건을 만족해야 제출 버튼이 활성화 되도록 구현해주세요.
- 회원가입을 통해 사용자(user)를 생성하고 관리합니다.
    - 랜덤 한 문자값 (10자 이상) 을 생성 후 사용자의 Unique ID 값으로 넣어주세요.
    - 해당 유저의 Unique ID를 확인 후 로그인합니다.
    - 응답받은 Unique ID는 `localStorage`에 저장해주세요
    - 다음 번에 로그인 시 Unique ID가 존재한다면 루트 경로로 리디렉션 시켜주세요
    - 어떤 경우든 Unique ID가 유효하지 않다면 사용자에게 알리고 로그인 페이지로 리디렉션 시켜주세요
    - 로그아웃은 클라이언트 단에서 `localStorage`에 저장된 Unique ID를 삭제하는 방식으로 구현합니다.
- 장바구니 기능을 구현해 주세요
    - 사용자가 장바구니에 항목을 담으면 장바구니 페이지에 랜더링이 되도록 구현해 주세요.