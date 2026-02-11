## 🏗️ Engineering

### 1️⃣ Architecture & Stack
- **Framework**: Next.js 14 (App Router)
- **State**: Zustand (전역 상태), TanStack Query (서버 상태)
- **Styling**: Tailwind CSS & Headless UI
- **Database**: MongoDB (Flexible Schema for Pet Profiles)

### 2️⃣ Database Design (ERD)
- 반려견의 알러지, 나이, 활동량 등 다각도 데이터를 수용하기 위한 유연한 데이터 모델링
- [ERD 이미지 링크]

### 3️⃣ Key Technical Logic
- **Recommendation Logic**: 설문 데이터(JSON)와 상품 태그 간의 매칭 알고리즘 구현
- **Auth System**: NextAuth.js를 이용한 소셜 및 이메일 로그인 통합 관리
- **Responsive Design**: Mobile-First 기반의 반응형 레이아웃 구현

### 4️⃣ Code Quality Control
- **TypeScript**: Strict Mode 적용으로 타입 안정성 확보
- **Convention**: 커밋 컨벤션 준수 및 코드 리뷰를 통한 머지(Merge) 진행