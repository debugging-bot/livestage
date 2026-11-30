# LiveStage 🎸

> 밴드를 위한 홍대 공연장 대관 플랫폼 — 검색부터 비교, 예약까지 한 사이트에서

**팀명:** NEXUS · **과목:** 웹프레임워크 (React) 팀 프로젝트

> ⚠️ 공연장 정보와 대관료는 수업용 **참고용 더미 데이터**이며 실제 정보가 아닙니다.

---

## 🚀 실행 방법 (평가자용)

### 1. 실행 환경
- **Node.js 18 이상** (LTS 권장) — https://nodejs.org
- npm (Node.js를 설치하면 함께 설치됩니다)
- 크롬 등 최신 웹 브라우저
- 인터넷 연결 (`npm install` 때 필요합니다. 웹 폰트는 인터넷이 없으면 기본 글꼴로 표시되며 동작에는 영향이 없습니다)

설치 확인:

```bash
node -v
npm -v
```

### 2. 실행
압축을 푼 폴더(`package.json`이 있는 폴더)에서 터미널을 열고 아래 두 줄을 실행합니다.

```bash
npm install
npm start
```

터미널에 `Local: http://localhost:5173/` 주소가 나오면 브라우저에서 엽니다.
(5173 포트가 사용 중이면 터미널에 표시된 다른 주소를 사용합니다.) 종료는 `Ctrl + C`입니다.

### 3. 참고
- 화면 이동은 주소에 `#`이 붙는 방식(HashRouter)이라 새로고침해도 화면이 유지됩니다. 예: `http://localhost:5173/#/mypage`
- 예약과 찜 정보는 브라우저의 localStorage에 저장됩니다. 처음 상태로 되돌리려면 `F12` → Application → Local Storage → 항목 삭제 → 새로고침 합니다.
- 달력의 "마감" 표시는 수업용 더미 규칙으로 정해집니다. 예약 가능 기간은 2026-10-01 ~ 2027-01-31입니다.
- 빌드 확인: `npm run build`

---

## 📌 프로젝트 소개

밴드가 공연장을 구할 때는 정보가 여러 곳에 흩어져 있고, 날짜별 예약 가능 여부를 알기 어렵고, 평일과 주말 대관료를 비교하기도 힘듭니다.
LiveStage는 **검색 → 비교 → 예약**을 한 사이트에서 할 수 있게 만든 React 웹 프로젝트입니다.

## ✨ 주요 기능

| 화면 | 설명 |
|---|---|
| 메인 | 지역·날짜·인원·예산으로 검색, 인기 공연장 보기 |
| 검색 결과 | 종류 필터, 정렬 5가지, 예약 가능/마감 표시 |
| 지도 검색 | 지도 위 핀을 눌러 공연장 팝업 확인 후 상세로 이동 |
| 공연장 상세 | 사진과 정보·대관·장비·후기 탭, 달력 |
| 예약 4단계 | 날짜·시간 → 정보 입력(입력값 검사) → 확인 → 완료 |
| 마이페이지 | 예약 내역(전체/예정/지난), 예약 취소, 찜한 공연장 |

평일/주말 대관료가 다르게 자동 계산됩니다.

## 🛠 사용 기술

- **React 18** — 함수 컴포넌트, props, `useState`, `useEffect`, `useMemo`, Context
- **react-router-dom 6** — `HashRouter`, `Routes`/`Route`, `Link`/`NavLink`, `useParams`, `useNavigate`, `useSearchParams`
- **Vite 5** — 개발 서버와 빌드
- **localStorage** — 예약·찜 정보 저장
- **Git · GitHub** — 브랜치(main / dev / feature)로 나누어 협업

## 📁 폴더 구조

```
src/
├─ main.jsx            # 진입점 (HashRouter)
├─ App.jsx             # 주소와 화면 연결 (Routes)
├─ utils.js            # 날짜·가격·예약 가능 여부 계산
├─ index.css           # 전체 스타일
├─ components/         # Header, SearchBar, Calendar, VenueCard, VenueImage, Stepper
├─ context/            # ReservationContext (예약·찜 상태 공유)
├─ data/               # venues.js (공연장 더미 데이터)
└─ pages/              # Home, SearchResults, MapSearch, VenueDetail, Booking, MyPage
```

## 👥 역할 분담

| 조원 | 담당 |
|---|---|
| 조원 1 | 공연장 더미 데이터·가격 계산·예약 보관·마이페이지 |
| 조원 2 | 프로젝트 뼈대·화면 연결(라우터)·협업 관리(저장소, 브랜치, 합치기) |
| 조원 3 | 공연장 카드·검색 결과·지도 |
| 조원 4 | 검색바·달력·공연장 상세 |
| 조원 5 | 예약 4단계·메인·테스트 |

## 📝 라이선스

수업 과제용 프로젝트입니다.