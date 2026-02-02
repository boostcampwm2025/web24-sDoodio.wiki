## 📌 Git 브랜치 전략

### 브랜치 전략: Git Flow
- `main` → 배포  
- `develop` → 통합  
- `feature/*` → 기능 개발  
- `release/*` → 배포 준비  
- `hotfix/*` → 긴급 수정  
- 머지 방식: Squash Merge(머지 커밋 금지)

### 브랜치 네이밍 규칙
```less
[타입]/[이슈번호]-[설명]
ex) feature/#123-add-profile-image
```

### 브랜치 타입
| 종류 | 네이밍 | 예시 |
|------|---------|--------|
| 메인 배포 | `main` | `main` |
| 개발 통합 | `develop` | `develop` |
| 기능 개발 | `feature/*` | `feature/login-ui` |
| 배포 준비 | `release/*` | `release/1.2.0` |
| 긴급 수정 | `hotfix/*` | `hotfix/payment-error` |

---

## 📌 커밋 컨벤션

### **Prefix 규칙**
- `feat` : 새로운 기능  
- `fix` : 버그 수정  
- `style` : 포맷팅/세미콜론 등 구조 영향 없는 변경  
- `refactor` : 리팩토링  
- `docs` : 문서 작성/수정  
- `test` : 테스트 코드  
- `setting` : 환경 설정 변경  
- `chore` : 기타 변경

(Husky 템플릿 적용)

