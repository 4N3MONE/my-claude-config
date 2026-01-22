# My Claude Config

[everything-claude-code](https://github.com/anthropics/claude-code) 원본을 기반으로 수정한 개인 Claude Code 설정 파일입니다.

## 변경 사항

### Rules (Python 중심으로 수정)

원본의 JavaScript/TypeScript 예제를 Python으로 변경했습니다.

| 파일 | 변경 내용 |
|------|----------|
| `coding-style.md` | Immutability (dataclass frozen), Error Handling (structlog), Input Validation (pydantic) |
| `patterns.md` | API Response (pydantic), Debounce (asyncio), Repository Pattern, Service Layer Pattern |
| `security.md` | Secret Management (pydantic-settings), SQL Injection Prevention (SQLAlchemy) |

### Plugins

| 플러그인 | 설명 |
|---------|------|
| `session-wrap` | 세션 종료 시 분석 및 문서화를 위한 커스텀 플러그인 |

## 설치 방법

```bash
# rules 복사
cp -r rules/* ~/.claude/rules/

# plugins 복사
cp -r plugins/* ~/.claude/plugins/
```

## 원본 저장소

- [everything-claude-code](https://github.com/anthropics/claude-code)
