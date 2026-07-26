# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

- **프레임워크**: Next.js 15+ (App Router)
- **데이터베이스**: Supabase (PostgreSQL)
- **인증**: Supabase Auth + SSR (쿠키 기반)
- **UI**: shadcn/ui + Tailwind CSS
- **언어**: TypeScript
- **스타일**: New York (shadcn/ui)

## 개발 명령어

### 필수 설정
```bash
npm install
cp .env.example .env.local
```

`.env.local` 필수 환경 변수:
- `NEXT_PUBLIC_SUPABASE_URL`: Supabase 프로젝트 URL
- `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`: Supabase 공개 키

### 개발 서버 실행
```bash
npm run dev
```
`http://localhost:3000`에서 실행됨

### 프로덕션 빌드
```bash
npm run build
npm start
```

### 린트
```bash
npm run eslint .
```

## 프로젝트 구조

```
app/
├── auth/                    # 인증 페이지 (로그인, 회원가입, 비밀번호)
│   ├── login/
│   ├── sign-up/
│   ├── forgot-password/
│   ├── update-password/
│   └── confirm/             # 이메일 확인 콜백
├── protected/               # 인증 필요 페이지
├── layout.tsx               # 루트 레이아웃 (ThemeProvider)
├── page.tsx                 # 홈 페이지 (튜토리얼)
└── globals.css
components/
├── auth/                    # 인증 관련 컴포넌트
│   ├── login-form.tsx
│   ├── sign-up-form.tsx
│   ├── forgot-password-form.tsx
│   ├── update-password-form.tsx
│   ├── auth-button.tsx      # 로그인/로그아웃 버튼
│   └── logout-button.tsx
├── ui/                      # shadcn/ui 컴포넌트
├── tutorial/                # 튜토리얼 단계 컴포넌트
├── deploy-button.tsx        # Vercel 배포 버튼
├── env-var-warning.tsx      # 환경변수 경고
├── hero.tsx                 # 히어로 섹션
├── theme-switcher.tsx       # 다크 모드 토글
└── ...로고 및 기타 컴포넌트
lib/
├── supabase/
│   ├── client.ts            # 클라이언트 사이드 Supabase 인스턴스
│   ├── server.ts            # 서버 사이드 Supabase 인스턴스
│   ├── proxy.ts             # 쿠키 기반 프록시 설정
│   └── database.types.ts    # 생성된 타입 (supabase gen types)
├── utils.ts                 # 유틸리티 함수 (hasEnvVars 등)
└── ...기타
```

## 핵심 아키텍처

### Supabase 클라이언트 설정

**클라이언트 사이드 (`lib/supabase/client.ts`)**:
```typescript
import { createBrowserClient } from "@supabase/ssr";

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY!,
  );
}
```

**서버 사이드 (`lib/supabase/server.ts`)**:
- `createServerClient` 사용 (쿠키 자동 관리)
- 각 함수 내에서 새로운 클라이언트 생성 (Fluid Compute 대비)
- 서버 컴포넌트/액션에서만 사용

### 인증 흐름

1. **로그인/가입**: Supabase Auth 폼 (`components/auth/*-form.tsx`)
2. **이메일 확인**: `app/auth/confirm/route.ts` (콜백)
3. **세션 관리**: SSR 쿠키 자동 처리
4. **보호된 페이지**: `app/protected/` (미들웨어로 보호)

### 라우팅 패턴

- **공개 페이지**: `/` (홈), `/auth/login`, `/auth/sign-up`
- **보호된 페이지**: `/protected` (로그인 필요)
- **API 라우트**: 필요시 `app/[route]/route.ts`에서 구현

## 스타일링 규칙

- **CSS 프레임워크**: Tailwind CSS
- **컴포넌트 라이브러리**: shadcn/ui (New York 스타일)
- **다크 모드**: `next-themes` 지원 (HTML class 기반)
- **색상**: CSS 변수 (`var(--foreground)` 등)

### 컴포넌트 추가
```bash
npx shadcn-ui@latest add [component-name]
```

`components.json`에 정의된 별칭:
- `@/components` → components
- `@/components/ui` → ui
- `@/lib` → lib
- `@/hooks` → hooks

## 개발 가이드라인

### TypeScript
- 엄격 모드 활성화 (`strict: true`)
- 모든 컴포넌트에 타입 지정
- `lib/supabase/database.types.ts`에서 DB 타입 import

### Supabase 데이터베이스 타입 생성
```bash
npx supabase gen types typescript --db-url [connection_string] > lib/supabase/database.types.ts
```

### 컴포넌트 구조
- 클라이언트 컴포넌트는 `'use client'` 지시어 사용
- 서버 컴포넌트 선호 (기본값)
- 폼은 `Server Actions` 사용 권장

### 환경 변수
- `NEXT_PUBLIC_*`: 클라이언트 사이드에서 접근 가능
- 기타: 서버 사이드만 접근 가능
- `.env.local` 파일에서 관리 (git ignore)

## 주요 라이브러리 버전

- Next.js: latest (15+)
- React: ^19.0.0
- TypeScript: ^5
- Tailwind CSS: ^3.4.1
- shadcn/ui components
- Supabase: @supabase/ssr latest, @supabase/supabase-js latest

## 배포

- **플랫폼**: Vercel (권장)
- **자동 배포**: GitHub 연동
- **환경 변수**: Vercel 대시보드에서 설정
- **Supabase 통합**: Vercel Supabase Integration 지원

## 디버깅 팁

1. **Supabase 연결 확인**: 환경 변수 먼저 확인
2. **쿠키 문제**: 브라우저 DevTools > Storage > Cookies 확인
3. **타입 에러**: `database.types.ts` 재생성 필요할 수 있음
4. **Next.js 빌드 에러**: `.next` 폴더 삭제 후 재빌드

## 참고 사항

- 이 프로젝트는 Vercel의 공식 Next.js + Supabase 스타터 템플릿 기반
- Supabase Fluid Compute 사용 시 서버 클라이언트는 전역 변수로 선언하지 말 것
- 인증 상태는 쿠키로 자동 관리되며, 세션 갱신도 자동 처리
