# Common Patterns

## API Response Format

```python
from typing import Generic, TypeVar
from pydantic import BaseModel

T = TypeVar("T")

class PaginationMeta(BaseModel):
    total: int
    page: int
    limit: int

class ApiResponse(BaseModel, Generic[T]):
    success: bool
    data: T | None = None
    error: str | None = None
    meta: PaginationMeta | None = None
```

## Debounce/Throttle Pattern

```python
import asyncio
from functools import wraps
from typing import Callable, ParamSpec, TypeVar

P = ParamSpec("P")
R = TypeVar("R")

def debounce(delay: float) -> Callable[[Callable[P, R]], Callable[P, R]]:
    """Debounce decorator for async functions."""
    def decorator(func: Callable[P, R]) -> Callable[P, R]:
        task: asyncio.Task | None = None

        @wraps(func)
        async def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
            nonlocal task
            if task:
                task.cancel()

            async def delayed():
                await asyncio.sleep(delay)
                return await func(*args, **kwargs)

            task = asyncio.create_task(delayed())
            return await task

        return wrapper
    return decorator
```

## Repository Pattern

```python
from abc import ABC, abstractmethod
from typing import Generic, TypeVar

T = TypeVar("T")
CreateDTO = TypeVar("CreateDTO")
UpdateDTO = TypeVar("UpdateDTO")
Filters = TypeVar("Filters")

class Repository(ABC, Generic[T, CreateDTO, UpdateDTO, Filters]):
    @abstractmethod
    async def find_all(self, filters: Filters | None = None) -> list[T]:
        ...

    @abstractmethod
    async def find_by_id(self, id: str) -> T | None:
        ...

    @abstractmethod
    async def create(self, data: CreateDTO) -> T:
        ...

    @abstractmethod
    async def update(self, id: str, data: UpdateDTO) -> T:
        ...

    @abstractmethod
    async def delete(self, id: str) -> None:
        ...
```

## Service Layer Pattern

```python
from dataclasses import dataclass

@dataclass
class UserService:
    user_repo: UserRepository
    email_service: EmailService

    async def register_user(self, data: CreateUserDTO) -> User:
        user = await self.user_repo.create(data)
        await self.email_service.send_welcome(user.email)
        return user
```

## Skeleton Projects

When implementing new functionality:
1. Search for battle-tested skeleton projects
2. Use parallel agents to evaluate options:
   - Security assessment
   - Extensibility analysis
   - Relevance scoring
   - Implementation planning
3. Clone best match as foundation
4. Iterate within proven structure
