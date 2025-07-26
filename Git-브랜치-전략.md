# Git 브랜치 전략

## 브랜치 유형
- **main**: 항상 안정된 프로덕션 코드
- **develop**: 다음 배포용 통합 브랜치
- **feature/**: 기능 단위 작업 (ex: feature/123-user-auth)
- **release/**: QA 완료 후 버그 수정 전용
- **hotfix/**: 프로덕션 긴급 수정

## 작업 흐름 예시 (GitFlow)
1. `git checkout develop`
2. `git checkout -b feature/XXX-short-desc`
3. 개발 → `commit` → `push`
4. PR 생성 → 코드리뷰 → `develop`에 머지
5. 릴리스 시 `develop` → `release/v1.0.0` → QA → `main`·`develop`에 머지 → 태그
6. 긴급 이슈 시 `main` → `hotfix/XXX` → `main`·`develop`에 머지