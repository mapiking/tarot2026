# 🔮 타로 2026 - AI 타로 리딩 웹 애플리케이션

Claude AI를 활용한 전문적인 타로 카드 해석 서비스

## ✨ 주요 기능

- 🎴 **78장 전체 카드**: 메이저 아르카나 22장 + 마이너 아르카나 56장
- 📱 **5가지 스프레드**: 원 카드, 쓰리 카드, 관계, 호스슈, 켈틱 크로스
- 🤖 **Claude AI 해석**: Sonnet 4 모델 기반 전문적인 타로 해석
- 📊 **통계 & 차트**: 카드 빈도, 시간대별 분석, TOP 5 카드
- 💾 **히스토리 관리**: 리딩 기록 저장 및 CSV/JSON 백업
- 🔗 **URL 공유**: 결과를 링크로 공유 가능
- 📱 **반응형 디자인**: PC, 태블릿, 모바일 완벽 지원

## 🚀 배포 방법

자세한 배포 가이드는 **`배포가이드.md`** 파일을 참고하세요.

### 빠른 시작

1. GitHub 저장소 생성
2. 파일 업로드
3. Vercel 연동 및 배포
4. Claude API 키 설정

## 📂 프로젝트 구조

```
tarot2026/
├── tarot2026-v2.1-API.html   # 메인 웹 페이지
├── api/
│   └── tarot.js              # Serverless API 함수
├── vercel.json               # Vercel 배포 설정
├── package.json              # 프로젝트 정보
└── 배포가이드.md              # 배포 가이드
```

## 🔑 API 키 설정

1. https://console.anthropic.com 에서 API 키 발급
2. 웹사이트의 "⚙️ 설정" 메뉴에서 키 입력
3. 저장 후 바로 사용 가능

## 💻 기술 스택

- **Frontend**: React (Babel Standalone), TailwindCSS
- **Backend**: Vercel Serverless Functions
- **AI**: Claude Sonnet 4 (Anthropic API)
- **Charts**: Chart.js
- **Storage**: localStorage

## 📊 데이터 관리

- **내보내기**: CSV, JSON 형식 지원
- **백업/복원**: JSON 파일로 전체 데이터 백업
- **자동 저장**: 최근 20개 리딩 자동 저장

## 🎨 스프레드 종류

1. **원 카드** (1장): 오늘의 운세, 간단한 질문
2. **쓰리 카드** (3장): 과거-현재-미래 흐름
3. **관계 스프레드** (5장): 관계와 상황 분석
4. **호스슈 스프레드** (7장): 종합적인 상황 분석
5. **켈틱 크로스** (10장): 가장 상세한 종합 분석

## 🛡️ 보안

- API 키는 브라우저 localStorage에 저장
- 백엔드에서 API 호출 처리 (CORS 문제 해결)
- 공용 PC 사용 후 키 삭제 권장

## 📱 B2B 활용

- 이벤트/컨퍼런스 부스 운영
- 기업 행사 엔터테인먼트
- 팀 빌딩 액티비티

## 📝 라이선스

MIT License

## 👨‍💼 개발자

**MICEPEOPLE Co., Ltd.**
- CEO: Gwanggi
- 용도: B2B 이벤트, MICE 산업

## 🔗 링크

- [Vercel](https://vercel.com) - 배포 플랫폼
- [Anthropic](https://console.anthropic.com) - Claude API
- [GitHub](https://github.com) - 소스 코드 관리

---

**버전: v2.1 - Claude AI 연동**

배포 및 사용 중 문제가 있으면 `배포가이드.md`를 참고하세요.
