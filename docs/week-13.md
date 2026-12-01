# 13주차 활동지 / Week 13 Worksheet

**배포와 문서화 / Deployment and documentation**

- 작성일 / Date: 2026-12-01
- 참여자 / Present: 박현준, 손민석, 오지현, 이주현
- 결과보고서 / Report chapter: 7장 검증과 실행 환경
- 최종 반영 / Feeds into: 제출물 ② ③ / Submissions ② ③

---

## 실행 방식 / How it runs

**로컬 실행** (서버 PC에서 FastAPI + Uvicorn 실행, 같은 Wi-Fi의 폰으로 접속해 테스트)

이유:
- ODsay API 키가 **등록된 IP에서만 동작**함. 클라우드에 배포하면 서버 IP를 따로 등록하고 관리해야 함
- 1~9호선 시간표 CSV(약 2.5MB)와 ODsay 경로 캐시를 서버 파일로 읽고, 그룹·회원 정보를 SQLite 파일에 저장함. 무료 호스팅에서는 파일 저장이 유지되지 않을 수 있음
- 수업 범위가 팀 테스트와 시연이라 로컬 실행으로 충분하다고 판단함
- 폰 접속: `uvicorn ... --host 0.0.0.0 --port 8000` → `http://<서버 PC 내부 IP>:8000`

## 공개 URL (선택·가점) / Public URL (optional, bonus)

없음 (배포하지 않음). 시연 영상으로 대신함: https://drive.google.com/drive/folders/117aqkyu2xwIIcRpYLBl-djR8W-VzM4Rx?usp=share_link

## 비밀 정보 처리 / Secret handling

- [x] 환경변수 분리 Env vars: 키 4종(ODSAY, DATA_GO_KR, HOLIDAY, KAKAO)을 `backend/.env`에서 읽음. 저장소에는 빈 값의 `backend/.env.example`만 둠
- [x] .gitignore: `.env`, `.venv/`, 실행 중 생기는 `rooms.db`·`users.db`를 제외
- [x] 커밋 이력에 키 없음 No key in history: 11/03에 `backend/.env`가 한 번 커밋됐다가 바로 삭제됨(ODsay 키 1개 포함). 지금은 **다른 키로 교체해서** 쓰고 있음. 예전 키는 ODsay LAB에서 폐기 완료

## 타 팀원 PC에서 README만으로 실행 / Ran elsewhere using README only

- [x] 성공 Success → 보완 Fixes:
  - macOS 팀원 PC에서 README대로 실행하며 막힌 부분을 보완 (이슈 #12, PR #49)
    - Windows 명령만 있던 설치·실행 단계에 macOS 명령(`python3 -m venv`, `source .venv/bin/activate`) 추가
    - python.org 설치판 Python의 SSL 인증서 오류(`CERTIFICATE_VERIFY_FAILED`) 해결법 추가
  - 키 없이 실행할 때 계산되는 경로 목록과 ODsay 등록 IP·공공데이터포털 활용신청 주의사항 추가 (PR #40)

## README 완성도 / README completeness

- [x] 문제정의 Problem: 상단 소개 "술자리에서 언제 일어나야 하는지" + 계산식
- [x] 사용자 Users: 술자리 뒤 막차로 귀가하는 사람, 같이 보는 그룹 일행 (주요 기능 > 막차 계산 / 그룹)
- [x] 실행방법 How to run: 설치 및 실행(Windows·macOS), 키 없이 실행, 폰 접속, 시연 모드, 테스트
- [x] 아키텍처 Architecture: 수업 팀 레포에 구조도 정리, 앱 README에는 기술 스택(FastAPI·Uvicorn·SQLite, ODsay·TAGO·카카오 API)과 폴더 구조(backend/frontend 역할별 파일 설명)
- [x] 팀원 Team: 팀 xia 4명과 역할

---

> 수업 종료 시 커밋하세요 / Commit this at the end of class
> `git add docs/week-13.md && git commit -m "docs: 13주차 활동지 작성"`
