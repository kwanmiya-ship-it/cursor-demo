# cursor-demo

회원 목록에서 이메일을 추출하고 RFC 5322 형식으로 검증하는 유틸리티 모듈입니다.

## 사용법

```javascript
import { getValidEmails, uniqueValidEmails } from './src/email.js';

const members = [
  { email: 'good@example.com' },
  { email: 'bad-email' },
  { email: 'good@example.com' },
];

getValidEmails(members);       // ['good@example.com']
uniqueValidEmails(members);    // ['good@example.com']
```

## 테스트

```bash
npm test
```

## 릴리스 노트

### v1.0.0

**v1.0.0 — 회원 목록에서 유효한 이메일을 추출·검증하는 기능을 추가했습니다.**

#### ✨ 기능

- RFC 5322 형식과 길이 제한(RFC 3696)을 적용한 `isValidEmail()` 이메일 검증 추가
- 회원 배열에서 이메일 추출(`extractEmails`), 유효 이메일 필터링(`getValidEmails`), 중복 제거(`uniqueValidEmails`) API 추가
- `node:test` 기반 이메일 모듈 단위 테스트 추가

#### 🧹 기타

- ES Module(`type: "module"`)로 전환 및 `index.js`에서 email API re-export
- `validator.js` 스펙 문서(`docs/validator.md`) 추가
