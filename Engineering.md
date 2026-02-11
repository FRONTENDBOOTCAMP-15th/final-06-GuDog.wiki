## 🏗️ Engineering

### :bar_chart:  아키텍처 및 기술 스택
- **프레임 워크**: Next.js 14 (App Router)
- **상태 관리**: Zustand (전역 상태), TanStack Query (서버 상태)
- **스타일링**: Tailwind CSS & Headless UI
- **데이터 베이스**: MongoDB (Flexible Schema for Pet Profiles)

### :bookmark_tabs: 데이터 베이스 설계 (ERD)
- 반려견의 알러지, 나이, 활동량 등 다각도 데이터를 수용하기 위한 유연한 데이터 모델링
- [ERD 이미지 링크]

### :pushpin:  핵심 기술 구현 로직
- **추천 알고리즘**: 설문 데이터(JSON)와 상품 태그 간의 매칭 알고리즘 구현
- **인증 시스템**: NextAuth.js를 이용한 소셜 및 이메일 로그인 통합 관리
- **반응형 디자인**: Mobile-First 기반의 반응형 레이아웃 구현

### :technologist: 코드 품질 및 개발 표준
- **TypeScript**: Strict Mode 적용으로 타입 안정성 확보
- **협업 컨벤션**: 커밋 컨벤션 준수 및 코드 리뷰를 통한 머지(Merge) 진행