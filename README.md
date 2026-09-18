# 🏫 스쿨 멘토 커뮤니티 앱 (School Mentor Community App)

> **헥사곤 동아리 프로젝트**  
> 학생 간 자유로운 멘토링과 AI 기반 학업 지원을 결합한 커뮤니티 애플리케이션입니다.

---

## 🛠 기술 스택 (Tech Stack)
- **Framework**: Flutter (Dart)
- **AI Engine**: Google Gemini API
- **Version Control**: Git / GitHub

---

## 📌 프로젝트 개발 일지 (Development Log)

### 1단계: 프로젝트 기본 구조 및 핵심 UI 설계
- **로그인 및 사용자 인증 화면 구축**: 앱 진입을 위한 기본 로그인 UI 및 화면 이동 흐름 설계
- **메인 커뮤니티 레이아웃 완성**: 익명 게시판, AI 챗봇, 자료실 등으로 이동할 수 있는 하단 탭 및 메인 홈 구조 구현

### 2단계: 주요 기능 구현 및 AI 연동
- **익명 게시판 기능 구현**: 학생 간 자유로운 질의응답 및 멘토링이 가능한 게시글/댓글 작성 기능 개발
- **Gemini API 기반 AI 챗봇 탑재**: 학생들의 학업/학교 생활 질문에 실시간으로 답변하는 AI 멘토 연동
- **AI 자료 자동 분류방 구축**: 첨부된 문서 및 커뮤니티 자료를 AI가 주제별로 자동 분류해 주는 공간 개발

### 3단계: 트러블슈팅 및 성능 최적화 (오류 수정)
- **AI 챗봇 무한 로딩 및 메모리 누수 문제 해결**
  - **문제 현상**: AI 응답 요청 시 네트워크 지연이 발생하면 화면이 멈추거나 메모리 점유율이 급증하는 현상 발생
  - **해결 방안**: 비동기 처리(`async/await`) 로직에 **타임아웃(Timeout) 설정**을 추가하고, 상태 관리 구조를 개선하여 메모리 누수 차단
- **API 통신 및 데이터 파싱 예외 처리**
  - **문제 현상**: AI 답변 데이터를 받아오는 과정에서 예외 상황(잘못된 응답 형태 등) 발생 시 앱이 강제 종료되는 오류
  - **해결 방안**: **예외 처리(`try-catch`) 로직 강화** 및 데이터 모델의 JSON 파싱 구조를 안정적으로 재설계하여 방어 코드 구축

### 4단계: UI/UX 고도화 및 디자인 리팩토링
- **디자인 시안 반영**: 초기 기본 컴포넌트 위주의 투박했던 디자인을 트렌디하고 세련된 맞춤형 UI로 전면 고도화
- **사용성 개선**: AI 대화 입력창 반응 속도 개선 및 게시판 로딩 애니메이션 추가로 사용자 경험 향상## 🛠️ 개발일지 (Development Log)

### 2026-09 (Firebase 연동 및 인증 환경 구축)
- **개발 환경 설정**: 
  - 윈도우 심볼릭 링크 권한 및 PowerShell 실행 정책(`RemoteSigned`) 설정 완료
  - Node.js(`OpenJS.NodeJS`) 및 공식 Firebase CLI(`firebase-tools`) 설치 완료
- **FlutterFire 연동**:
  - `flutterfire_cli` 글로벌 설치 및 `flutterfire configure` 실행
  - `lib/firebase_options.dart` 파일 생성 완료 (Web, Android, iOS, macOS, Windows 플랫폼 설정 적용)
- **Firebase 인증(Authentication) 설정**:
  - Firebase 콘솔에서 Google 로그인 제공업체 사용 설정 완료
  - 안드로이드 디버그 SHA-1 키 추출 (`54:2E:38:B1:A4:2C:40:CB:A3:64:0A:15:AF:96:E9:40:16:55:D0:74`) 및 Firebase 프로젝트 설정 등록 완료
- **앱 초기화**:
  - `lib/main.dart` 내 `Firebase.initializeApp()` 비동기 초기화 코드 적용 완료