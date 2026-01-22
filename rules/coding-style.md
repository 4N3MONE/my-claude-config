# Coding Style

## Immutability (CRITICAL)

ALWAYS create new objects, NEVER mutate:

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class User:
    name: str
    email: str

# WRONG: Mutation (frozen=True prevents this)
# user.name = new_name  # raises FrozenInstanceError

# CORRECT: Immutability - create new instance
def update_user(user: User, name: str) -> User:
    return replace(user, name=name)

# For dicts: create new dict instead of mutating
# WRONG
def update_config_bad(config: dict, key: str, value: str) -> dict:
    config[key] = value  # MUTATION!
    return config

# CORRECT
def update_config(config: dict, key: str, value: str) -> dict:
    return {**config, key: value}
```

## File Organization

MANY SMALL FILES > FEW LARGE FILES:
- High cohesion, low coupling
- 200-400 lines typical, 800 max
- Extract utilities from large components
- Organize by feature/domain, not by type

## Error Handling

ALWAYS handle errors comprehensively:

```python
import structlog

logger = structlog.get_logger()

async def perform_operation() -> Result:
    try:
        result = await risky_operation()
        return result
    except SpecificError as e:
        logger.error("Operation failed", error=str(e), context="operation_name")
        raise ApplicationError("Detailed user-friendly message") from e
```

## Input Validation

ALWAYS validate user input:

```python
from pydantic import BaseModel, EmailStr, Field

class UserInput(BaseModel):
    email: EmailStr
    age: int = Field(ge=0, le=150)

# Usage
validated = UserInput.model_validate(input_data)
```

## Code Quality Checklist

Before marking work complete:
- [ ] Code is readable and well-named
- [ ] Functions are small (<50 lines)
- [ ] Files are focused (<800 lines)
- [ ] No deep nesting (>4 levels)
- [ ] Proper error handling
- [ ] No print statements (use structlog)
- [ ] No hardcoded values
- [ ] No mutation (immutable patterns used)
