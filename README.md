# Daily Standup Board

팀원들의 오늘 할 일, 어제 한 일, 블로커를 Notion에 작성하면 웹에서 칸반 보드처럼 보여주는 스탠드업 대시보드입니다.

## 📋 개요

Notion 데이터베이스에 입력된 데이터를 실시간으로 3칸 레이아웃(어제 완료 / 오늘 할 일 / 블로커)으로 표시하는 팀 협업 도구입니다.

## 🎯 주요 기능

- **3칸 칸반 보드**: 어제 완료, 오늘 할 일, 블로커를 한눈에 확인
- **담당자별 필터링**: 팀원별로 작업 현황을 조회
- **날짜별 히스토리**: 특정 날짜의 스탠드업 내용 확인

## 🛠️ 기술 스택

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript 5
- **Styling**: TailwindCSS 4, shadcn/ui
- **Database**: Notion API
- **State Management**: React Query
- **Icons**: Lucide React
- **Theme**: next-themes (라이트/다크 모드)

## 🚀 시작하기

### 1. 환경 변수 설정

`.env.local` 파일을 생성하고 다음 정보를 추가합니다:

```bash
NOTION_API_KEY=your_notion_integration_token
NOTION_DATABASE_ID=your_notion_database_id
```

**Notion 설정 방법:**
1. [Notion Integrations](https://www.notion.com/my-integrations)에서 새 통합 생성
2. API 키 복사
3. Notion 데이터베이스에서 통합 연결

### 2. 개발 서버 실행

```bash
npm install
npm run dev
```

[http://localhost:3000](http://localhost:3000)에서 앱 확인

### 3. 프로덕션 빌드

```bash
npm run build
npm start
```

## 📁 프로젝트 구조

```
src/
├── app/                    # Next.js App Router
│   ├── layout.tsx         # 루트 레이아웃
│   ├── page.tsx           # 스탠드업 대시보드 페이지
│   └── globals.css        # 글로벌 스타일
├── components/            # React 컴포넌트
│   ├── ui/                # shadcn/ui 컴포넌트
│   └── standup/           # 스탠드업 관련 컴포넌트
├── lib/                   # 유틸리티 및 상수
│   ├── utils.ts          # 헬퍼 함수
│   └── constants.ts      # 앱 상수
├── hooks/                 # 커스텀 훅
├── types/                 # TypeScript 타입 정의
└── providers/             # React Context Providers
```

## 📖 상세 가이드

프로젝트의 자세한 요구사항과 구현 계획은 [docs/PRD.md](./docs/PRD.md)를 참고하세요.

## 📝 License

MIT
