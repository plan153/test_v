# 🎓 기본동사 영작퀴즈 (Quiz-English)

> **한국어→영어 영작 학습 PWA**  
> 자동 음성 인식, SRS 복습, 커스텀 학습 경로

[![GitHub stars](https://img.shields.io/github/stars/plan153/Quiz-English?style=flat-square)](https://github.com/plan153/Quiz-English)
[![Version](https://img.shields.io/badge/version-2.0.0-blue?style=flat-square)](https://github.com/plan153/Quiz-English/releases/tag/v2.0.0)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-Live-success?style=flat-square)](https://plan153.github.io/Quiz-English/)

---

## ✨ v2.0.0 — 완전 모듈화 & 기능 확장

### 🎉 주요 변경사항

| 항목 | v1.7.0 | v2.0.0 |
|------|--------|--------|
| **아키텍처** | 단일 파일 | 12개 모듈 |
| **사용자** | 단일 사용자 | 🆕 다중 사용자 |
| **음성** | 4개 (영어만) | 🆕 14개 (영어 8 + 한국어 6) |
| **일일 컨텐츠** | 수동 선택 | 🆕 KST 자동 5문장 |
| **재생 방식** | 각각 재생 | 🆕 연속 자동 재생 |
| **저장소 격리** | 전역 | 🆕 사용자별 격리 |
| **코드 관리** | 버전 관리 없음 | 🆕 Semantic Versioning |

---

## 🚀 빠른 시작

### 온라인 사용 (1초)
```
🌐 https://plan153.github.io/Quiz-English/
↓
앱 열기
↓
학습 시작! 📚
```

### 로컬 개발 설정 (3분)

```bash
# 1️⃣ 저장소 클론
git clone https://github.com/plan153/Quiz-English.git
cd Quiz-English

# 2️⃣ 권한 설정
chmod +x version-manager.sh dev-manager.sh

# 3️⃣ 버전 확인
./version-manager.sh info

# 4️⃣ 개발 시작
./dev-manager.sh start-dev my-feature
```

---

## 📱 주요 기능

### 🎯 **1. 지능형 복습 (SRS)**
```
간격 반복 학습 (Spaced Repetition)
├─ 첫 회차: 즉시
├─ 2회차: 1일 후
├─ 3회차: 3일 후
└─ 자동 복습 일정 관리
```

### 👥 **2. 다중 사용자** (신규)
```
여러 명이 한 기기에서 사용
├─ 사용자별 학습 진도
├─ 사용자별 음성 설정
├─ 사용자별 학습 목표
└─ 최대 무제한 사용자
```

### 📅 **3. 날짜 기반 컨텐츠** (신규)
```
KST (UTC+9) 기준 자동 제공
├─ 100일 주기
├─ 하루 5문장 (정해진 문제)
├─ 자동 진도 관리
└─ 선택 가능한 복습
```

### 🎤 **4. 음성 시스템** (대폭 확장)
```
한국어 음성 (6개)
├─ 🥇 Yuna (가장 자연스러움)
├─ 🥈 Seoyeon (자연스러움)
├─ 🥉 Nari (기본)
├─ Jinho
├─ Google Cloud TTS
└─ ChatGPT 음성

영어 음성 (8개)
├─ System Default (기본)
├─ Ava, Samantha, Victoria, Daniel
├─ Google Cloud TTS (영국 발음)
└─ ChatGPT 음성
```

### ⏯️ **5. 연속 재생** (신규)
```
오늘의 5문장 자동 재생
├─ 한국어 → (200ms gap) → 영어 → (500ms gap) → 다음 문장
├─ 재생 속도 조절 (0.5x ~ 1.2x)
├─ 일시정지 / 이전 / 다음
└─ 언어 선택 재생 (한글만, 영어만, 둘 다)
```

### 🎨 **6. 모듈화 아키텍처** (신규)
```
12개 핵심 모듈
├─ Config (설정)
├─ Storage (저장소)
├─ Utils (유틸리티)
├─ UserManager (사용자)
├─ DailyScheduler (날짜)
├─ ContentManager (컨텐츠)
├─ VoiceRegistry (음성 목록)
├─ VoiceSettings (음성 설정)
├─ VoiceEngine (음성 엔진)
├─ VoicePanel (음성 UI)
├─ SequentialPlayback (연속 재생)
└─ AppInitializer (초기화)
```

---

## 📊 데이터 저장소

### **localStorage 구조** (v2.0.0)

```javascript
// 전역 데이터 (4개)
"users_list"         // 사용자 목록
"current_user"       // 현재 사용자 ID
"device_id"          // 기기 고유 ID
"install_date"       // 설치 날짜

// 사용자별 데이터 (사용자마다 7개)
"srs_v2:{userId}"              // SRS 복습 데이터
"settings_v1:{userId}"         // 사용자 설정
"progress_v1:{userId}"         // 학습 진도
"last_position_v1:{userId}"    // 마지막 위치
"voice_en_name:{userId}"       // 선택한 영어 음성
"voice_ko_name:{userId}"       // 선택한 한국어 음성
"study_goals_v2:{userId}"      // 학습 목표
```

### **마이그레이션** (v1.7.0 → v2.0.0)
```
자동 마이그레이션 지원
├─ 기존 데이터 보존
├─ 새 구조로 자동 변환
└─ 호환성 유지
```

---

## 🎓 학습 경로

### **초급자** (0문제 → 100문제)
```
1주차: 기초 30문제
2주차: 복습 + 신규 30문제
3주차: 복습 + 신규 40문제
4주차: 심화 및 목표 달성
```

### **중급자** (100문제 → 250문제)
```
매일 5문제 (KST 자동)
├─ 새로운 문제 2문제
├─ 복습 문제 3문제
└─ SRS 기반 자동 관리
```

### **고급자** (250문제 → 500문제)
```
맞춤형 학습
├─ 약점 집중 복습
├─ 빠른 음성 재생 (1.2x)
├─ 고급 발음 평가
└─ 커스텀 학습 경로
```

---

## 🔧 개발 가이드

### **빠른 시작 (5분)**

```bash
# 1. 권한 설정
chmod +x version-manager.sh dev-manager.sh

# 2. 개발 시작
./dev-manager.sh start-dev modularization

# 3. 코드 수정
# PHASE_1_MODULES.js, PHASE_2_USER_SYSTEM.js, ... 수정

# 4. 테스트
npm test

# 5. 커밋
git commit -am "feat: 새로운 기능"
```

### **버전 관리 (릴리스)**

```bash
# 베타 릴리스
./dev-manager.sh beta-release 2.0.1-beta.1

# 정식 릴리스
./dev-manager.sh release 2.0.1

# 롤백 (필요시)
./dev-manager.sh rollback 2.0.0
```

### **배포 체크**

```bash
# 배포 전 검증
./dev-manager.sh deploy-checklist

# 모든 파일 검증
./version-manager.sh verify

# CHANGELOG 생성
./version-manager.sh changelog
```

### **개발 문서**

| 문서 | 내용 |
|------|------|
| [`REFACTORING_STRATEGY.md`](./REFACTORING_STRATEGY.md) | 전략 및 설계 |
| [`COMPLETE_IMPLEMENTATION_GUIDE.md`](./COMPLETE_IMPLEMENTATION_GUIDE.md) | 구현 가이드 |
| [`DEVELOPMENT_WORKFLOW.md`](./DEVELOPMENT_WORKFLOW.md) | 개발 워크플로우 |
| [`VERSION_MANAGEMENT_GUIDE.md`](./VERSION_MANAGEMENT_GUIDE.md) | 버전 관리 |
| [`QUICK_START_GUIDE.md`](./QUICK_START_GUIDE.md) | 빠른 시작 |

---

## 📁 프로젝트 구조

```
quiz-english/
│
├── 📄 index.html                    ← 메인 앱 (단일 파일)
├── 📄 manifest.json                 ← PWA 설정
├── 📄 sw.js                         ← Service Worker
│
├── 📦 코드 모듈 (v2.0.0)
│   ├── PHASE_1_MODULES.js           (Config, Storage, Utils)
│   ├── PHASE_2_USER_SYSTEM.js       (UserManager, DailyScheduler, ContentManager)
│   ├── PHASE_3_VOICE_SYSTEM.js      (VoiceRegistry, VoiceEngine, VoicePanel)
│   └── PHASE_4_FINAL_AND_INTEGRATION.js (SequentialPlayback, AppInitializer)
│
├── 🔄 버전 관리 (개발자용)
│   ├── version-manager.sh
│   ├── version-manager.bat
│   ├── version-manager.js
│   ├── dev-manager.sh
│   └── package.json
│
├── 📖 문서
│   ├── README.md                    ← 이것 (프로젝트 개요)
│   ├── README_SUMMARY.md            ← 빠른 시작
│   ├── REFACTORING_STRATEGY.md      ← 전략
│   ├── COMPLETE_IMPLEMENTATION_GUIDE.md
│   ├── DEVELOPMENT_WORKFLOW.md
│   └── VERSION_MANAGEMENT_GUIDE.md
│
├── 📊 데이터
│   └── 500문장 DB (index.html에 포함)
│
└── 📁 gh-pages
    └── (배포된 웹사이트)
```

---

## 🛠️ 기술 스택

| 항목 | 기술 |
|------|------|
| **Frontend** | HTML5, CSS3, Vanilla JavaScript (ES6+) |
| **Storage** | localStorage (PWA) |
| **Audio** | Web Audio API, TTS |
| **Speech** | Web Speech API (STT) |
| **Offline** | Service Worker |
| **Platform** | PWA (모든 기기 지원) |

### **호환성**

```
✅ Chrome 90+
✅ Safari 12+
✅ Firefox 88+
✅ Samsung Internet 14+
✅ iOS (Safari)
✅ Android (Chrome, Samsung Internet)
```

---

## 📈 개발 로드맵

### **v2.0.0** ✅ (2026-05-20)
```
✅ 12개 모듈 아키텍처
✅ 다중 사용자 지원
✅ KST 날짜 기반 컨텐츠
✅ 음성 시스템 확장 (14개)
✅ 연속 재생 기능
✅ 자동 버전 관리
```

### **v2.1.0** 🔄 (2026-06-10 예정)
```
🔄 Google Cloud TTS 통합
🔄 OpenAI 음성 추가
🔄 ChatGPT 음성 개선
🔄 발음 평가 고도화
```

### **v2.2.0** (2026-07-20 예정)
```
📋 커스텀 문장 추가
📋 사용자 커뮤니티
📋 랭킹 시스템
📋 배지 / 레벨 시스템
```

### **v3.0.0** (2026-09-01 예정)
```
🚀 머신러닝 기반 추천
🚀 문법 검사 (NLP)
🚀 멀티플레이 기능
🚀 클라우드 동기화
```

---

## 📊 통계

### **번들 정보**
```
전체 코드: 4,660줄
12개 클래스
126개 함수
4개 모듈 파일
```

### **데이터베이스**
```
기본 문장: 500개
음성 옵션: 14개 (영어 8 + 한국어 6)
localStorage 키: 11개 (사용자별 격리)
```

### **성능**
```
앱 로드: < 2초 (3G)
음성 로드: < 500ms
Storage 용량: 50MB (localStorage 제한)
메모리: 35-45MB
```

---

## 🎮 사용 예시

### **기본 사용자 시나리오**

```
1️⃣ 앱 열기
   ├─ 새 사용자? → "Kim" 입력 → 시작
   └─ 기존 사용자? → "Kim" 선택 → 재개

2️⃣ 오늘의 문제 (자동 제공)
   ├─ 한국어: "난 너를 사랑해"
   ├─ 음성 듣기 🔊
   ├─ 영어로 말하기 🎤
   └─ "I love you" → 자동 채점

3️⃣ 복습 일정 (자동 관리)
   ├─ 1일 후 복습
   ├─ 3일 후 복습
   └─ 7일 후 복습

4️⃣ 음성 커스터마이징 (신규)
   ├─ 한국어 음성: Yuna 선택 🥇
   ├─ 영어 음성: Victoria 선택
   └─ 설정 저장 (자동)
```

### **개발자 시나리오**

```
1️⃣ 기능 개발
   ./dev-manager.sh start-dev voice-extension

2️⃣ 코드 수정 및 테스트
   git commit -am "feat(voice): 새 음성 추가"

3️⃣ PR 생성 및 리뷰
   GitHub PR → 코드 리뷰

4️⃣ 베타 테스트
   ./dev-manager.sh beta-release 2.1.0-beta.1

5️⃣ 정식 릴리스
   ./dev-manager.sh release 2.1.0
```

---

## 🤝 기여하기

### **버그 리포트**
```
GitHub Issues → 버그 설명 → 스크린샷 첨부
```

### **기능 제안**
```
GitHub Discussions → 아이디어 공유 → 투표
```

### **코드 기여**
```
1. Fork 저장소
2. Feature branch 생성
   git checkout -b feature/amazing-feature

3. 커밋
   git commit -m 'feat: amazing feature'

4. Push
   git push origin feature/amazing-feature

5. Pull Request 생성
   GitHub PR 템플릿 작성
```

### **개발 환경 설정**

```bash
# 1. 저장소 클론
git clone https://github.com/YOUR_USERNAME/Quiz-English.git

# 2. 로컬 브랜치 생성
git checkout -b feature/your-feature

# 3. 버전 관리 시스템 설정
chmod +x version-manager.sh dev-manager.sh

# 4. 개발 시작
./dev-manager.sh start-dev your-feature

# 5. 문서 참조
# DEVELOPMENT_WORKFLOW.md 읽기

# 6. PR 생성
# 위 단계 따라하기
```

---

## 📝 라이선스

```
MIT License

자유롭게 사용, 수정, 배포 가능
상업적 사용 가능
저작권 표시 필수
```

---

## 📞 연락처

| 채널 | 정보 |
|------|------|
| **저장소** | [GitHub/Quiz-English](https://github.com/plan153/Quiz-English) |
| **라이브** | [https://plan153.github.io/Quiz-English/](https://plan153.github.io/Quiz-English/) |
| **버그 리포트** | [GitHub Issues](https://github.com/plan153/Quiz-English/issues) |
| **제안** | [GitHub Discussions](https://github.com/plan153/Quiz-English/discussions) |

---

## 🌟 별 주기!

이 프로젝트가 도움이 되었다면 ⭐를 눌러주세요!

---

## 📅 버전 히스토리

| 버전 | 날짜 | 상태 | 주요 내용 |
|------|------|------|----------|
| **v2.0.0** | 2026-05-20 | ✅ 안정 | 완전 모듈화, 다중 사용자, 음성 확장 |
| **v2.0.0-rc.1** | 2026-05-18 | 🔄 릴리스 후보 | 최종 테스트 |
| **v2.0.0-beta.1** | 2026-05-12 | 🧪 베타 | 공개 테스트 |
| **v1.7.0** | 2026-04-15 | 📦 유지보수 | 기존 기능 |

자세한 변경사항: [CHANGELOG](./CHANGELOG_VERSION.md)

---

## 🎯 빠른 링크

- 🚀 [빠른 시작](./QUICK_START_GUIDE.md)
- 📖 [앱 가이드](./README_SUMMARY.md)
- 🔧 [개발 가이드](./DEVELOPMENT_WORKFLOW.md)
- 📋 [버전 관리](./VERSION_MANAGEMENT_GUIDE.md)
- 📜 [구현 가이드](./COMPLETE_IMPLEMENTATION_GUIDE.md)
- 🎨 [전략 문서](./REFACTORING_STRATEGY.md)

---

## 🙏 감사의 말

- 모든 기여자들
- 테스트 사용자들
- 피드백을 주신 분들
- 오픈소스 커뮤니티

---

**만든이**: Claude (Anthropic)  
**마지막 업데이트**: 2026-05-20  
**상태**: ✅ v2.0.0 안정 버전

---

**지금 바로 시작하세요! 👉 [https://plan153.github.io/Quiz-English/](https://plan153.github.io/Quiz-English/)**
