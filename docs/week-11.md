# 12주차 활동지 / Week 12 Worksheet

**핵심 경로 테스트 / Testing the core paths**

- 작성일 / Date: 2026-11-24
- 참여자 / Present: 박현준, 손민석, 오지현, 이주현

---

## ① 착수 점검표 / Start checklist

수업 시작 후 10분 안에 확인합니다. 체크되지 않은 항목이 있으면 그것부터 해결하고 개발을 시작합니다.
*Check within the first 10 minutes. Fix any unchecked item before you start coding.*

- [v] 초기 파일이 저장소에 올라와 있다 / Initial files are in the repository
  - `frontend/`, `backend/`(logic·data·tests), `docs/`, `README.md`, `PROMPTS.md`, `.env.example`
- [v] 7주차 이슈가 GitHub에 등록되어 있고 담당자가 지정되어 있다 / Week 7 issues are on GitHub with owners
  - #1~#12 등록, 담당자 지정 (week-07.md 2절). #12 실행 패키지만 남음
- [v] 팀원 모두 같은 환경에서 실행된다 / Everyone can run it in the same environment
  - Python `.venv` + `backend/requirements.txt`, API 키는 `backend/.env`(`.env.example` 참고)
  - 실행 (Windows): `.venv\Scripts\python -m uvicorn main:app --app-dir backend --host 0.0.0.0 --port 8000`
  - 실행 (macOS): `backend/.venv/bin/python -m uvicorn main:app --app-dir backend --host 0.0.0.0 --port 8000`
  - macOS에서 python.org Python을 쓰면 `Install Certificates.command`를 한 번 실행해야 TAGO·공휴일 API가 동작함 (`CERTIFICATE_VERIFY_FAILED` 해결)
  - 폰은 같은 Wi-Fi에서 `http://<PC IP>:8000`으로 접속
- [v] 브랜치 규칙을 정했다 / Branch rule agreed — `main` 직접 커밋 금지. 이슈·기능 단위로 브랜치를 만들고 PR로 `main`에 머지한다. 커밋 메시지에는 이슈 번호를 붙인다. ODsay 캐시 추가는 기능 PR과 따로 올린다.
  - 이번 주 머지 대기 브랜치: `line-name-branch-fix`, `home-group-entry`, `ios-app`

---

## ② 개발 일정 / Development schedule

- 선행 이슈가 끝나기 전에 뒤 이슈를 넣지 않습니다. / Never schedule an issue before the ones it depends on.
- 한 사람에게 몰리지 않았는지 확인합니다. / Check that no one is overloaded.

| 주차 Week | 수업 일정 Class | 끝낼 이슈 # Issues to close | 담당 Owner |
|---|---|---|---|
| 9주차 | 개발 착수 | ✅ #1 시간 변환, #4 막차 역산, #5 종착 열차 제외, #2 ODsay 경로 검색, #3 요일별 시간표, #7 역 검색, #8 입력 화면, #6 상태 판정 | 손민석(#1 #4 #5), 박현준(#2 #3), 오지현(#7 #8), 이주현(#6) |
| 10주차 | 막힘 진단 · 데모 시나리오 초안 | ✅ #9 구간 타임라인, #11 결과 화면(막차 놓침 화면, 자정 넘김 버그 수정), 실제 ODsay·시간표 연결, 시연 모드, 수도권 전체 역 추가 | 오지현(#9), 이주현(#11), 손민석(실데이터 연결) |
| 11주차 | MVP 완료 · 중간 데모 | ✅ MVP 마일스톤(#1~#9, #11) 완료 → ✅ #10 팀 기능(같이 보기 방) + 추가 기능 4개(귀가 목표 시각 역산, 위치로 출발역 찾기, 플랜 B 택시비, 캘린더 알림) | 이주현(#10), 박현준,손민석,오지현,이주현(추가 기능) |
| 12주차 | **핵심 경로 테스트** | ✅ 평택 방면 ODsay 경로 캐시(PR #32) · 🔄 지선 열차 오판·수인분당선 시간표 수정(`line-name-branch-fix`) · 🔄 앱 형태 전환: 로그인·하단 툴바·그룹 대시보드·노선 지도(`home-group-entry`) · 🔄 iOS 앱 감싸기 + 화면 개편(`ios-app`) · ✅ 발표 자료·시연 대본 초안 · ⬜ 핵심 경로 수동 테스트 기록, 택시비 정확도 보완 | 손민석(지선 수정·캐시), 오지현(앱 형태 전환), 이주현(iOS 앱), 박현준(발표 자료), 전원(핵심 경로 테스트) |
| 13주차 | **배포 · 실행 패키지** | 머지 대기 브랜치 3개 통합(화면 방향 하나로 결정), #12 실행 패키지(README만 보고 설치·실행·계산까지, macOS 포함), HTTPS 배포, 시연 리허설 3회 | 박현준(#12·시연 리허설), 손민석(배포·지선 수정 머지), 오지현·이주현(화면 통합) |

> 일정이 맞지 않으면 기능을 줄입니다. 뺀 기능은 5주차 Won't 목록에 옮깁니다.
> *If it doesn't fit, cut scope and move the feature to your Week 5 Won't list.*
>
> - Won't로 옮김: 방장 권한(장소 바꾸기·멤버 내보내기), 방 나가기, 토큰을 잃었을 때 다시 연결
> - 배포 이후로 미룸(HTTPS 필요): 웹 푸시 알림, 그룹 단체 알림("다 같이 일어나기"), 카카오톡 공유 버튼
> - 5주차 Won't의 "푸시 알림 발송"은 **캘린더 알림(.ics)** 으로 대신 구현함 (화면이 꺼져 있어도 알림이 옴)
> - **다시 정할 것:** 5주차 Won't였던 "회원가입·로그인"이 앱 형태 전환 브랜치 두 곳에 모두 들어감 → 13주차 통합 전에 범위에 넣을지 팀 결정 필요

---

## ③ 이번 주 목표 이슈 / This week's issues

| # | 제목 Title | 담당 Owner | 완료 Done |
|---|---|---|---|
| PR #32 | ODsay 경로 캐시 추가: 사리·한대앞 → 평택 (시연용) | 손민석 | [v] |
| `line-name-branch-fix` | 수인분당선 시간표 조회 실패 수정, 갈림역 표로 다른 갈래로 빠지는 열차(예: 수원→평택의 서동탄행, 신도림→금정의 인천행)를 목적지 미도달로 제외, 플랜 B는 갈림역에서 내리도록 수정 — 테스트 270개 통과 | 손민석 | [ ] PR 대기 |
| `home-group-entry` | 앱 형태 전환: 스플래시·로그인/회원가입, 하단 툴바(지도·홈·그룹), 홈 대시보드, 그룹 관리, 실제 역 좌표 노선 지도, 다크/화이트 모드 — 테스트 330개 통과 | 오지현 | [ ] PR 대기 |
| `ios-app` | Capacitor로 감싼 iOS 앱, 로그인·메인·지도·그룹·내 정보·설정 화면 개편, 밝은 테마, 시연용 가짜 모드(`FAKE_MODE=1`)·`demo.html` — 테스트 273개 통과 | 이주현 | [ ] PR 대기 |
| 테스트 | 핵심 경로 수동 테스트: 입력 → 계산 → 결과 / 막차 놓침 → 플랜 B / 방 만들기 → 들어가기, 아이폰 사파리 확인 | 전원 | [ ] |
| 발표 | 10분 발표 자료(11장)·시연 대본 초안 — 시연 경로는 인터넷 없이 계산되는 건대입구 → 한대앞 | 박현준 | [v] |
| #12 | 실행 패키지 정리 (README 설치·실행 방법, macOS 실행·인증서 안내 추가) | 박현준 | [ ] |

---

## ④ 오늘 진행한 것 / Progress today

- `main` 최신 상태 확인: 평택 방면 경로 캐시 머지(PR #32), 백엔드 테스트 261개 모두 통과
- 지선 열차 오판 버그 확인·수정: 신도림 → 금정 구간에 구로에서 경인선으로 빠지는 인천행이 잡히던 문제를 갈림역 표로 해결(`line-name-branch-fix`, 테스트 270개)
- 앱 형태 전환 작업이 두 브랜치(`home-group-entry`, `ios-app`)에서 따로 진행됨 — 로그인·그룹·지도 화면과 `main.py`, `style.css` 등 **13개 파일이 겹쳐** 그대로 머지하면 충돌함. 테마도 다크(오지현)와 밝은 테마(이주현)로 갈려 있어 **하나로 정한 뒤 합치기로 함**
- 발표 자료 초안과 시연 대본 작성, 시연 시 `ODSAY_CACHE_ONLY=1` + 녹화 백업 준비
- 남은 과제: 핵심 경로 수동 테스트 기록, 아이폰 확인, 택시비 정확도, #12 README, 브랜치 통합 → 13주차 일정에 반영
- [ ] 이번 활동에서 AI를 사용했다면 `PROMPTS.md`에 기록했습니다 / Logged any AI use in `PROMPTS.md`
  - 현재 기록 1건뿐. AI 공동 작성 커밋(`home-group-entry`, `ios-app` 등)과 #2·#3 작업 기록을 각자 추가해야 함

---

> 수업 종료 시 커밋하세요 / Commit this at the end of class
> `git add docs/week-12.md && git commit -m "docs: 12주차 활동지 작성"`
