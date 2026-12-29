# The Complete Python Full Stack Technical Guide
### From Architecture & Internals to Production Deployment — With Complete Examples & Solutions

---

## Table of Contents

1. [Modern Python Full-Stack Architecture](#1-modern-python-full-stack-architecture)
2. [Advanced Python for Full-Stack Engineers](#2-advanced-python-for-full-stack-engineers)
3. [Frontend Foundations & Integration Strategies](#3-frontend-foundations--integration-strategies)
4. [Backend Engineering with FastAPI (Async REST APIs)](#4-backend-engineering-with-fastapi-async-rest-apis)
5. [Backend Engineering with Django & Django REST Framework](#5-backend-engineering-with-django--django-rest-framework)
6. [Databases, ORMs & Migrations (PostgreSQL, SQLAlchemy 2.0, Alembic)](#6-databases-orms--migrations-postgresql-sqlalchemy-20-alembic)
7. [Caching, Message Brokers & Background Jobs (Redis & Celery)](#7-caching-message-brokers--background-jobs-redis--celery)
8. [Authentication, Authorization & Web Security](#8-authentication-authorization--web-security)
9. [Real-Time Communication (WebSockets & Server-Sent Events)](#9-real-time-communication-websockets--server-sent-events)
10. [Automated Testing Strategy (Unit, Integration, E2E)](#10-automated-testing-strategy-unit-integration-e2e)
11. [DevOps, Docker, CI/CD & Production Deployment](#11-devops-docker-cicd--production-deployment)
12. [Observability, Logging, Metrics & Performance Tuning](#12-observability-logging-metrics--performance-tuning)
13. [End-to-End Capstone Project: TaskFlow API & UI](#13-end-to-end-capstone-project-taskflow-api--ui)
14. [Real-World Engineering Problems & Complete Solutions](#14-real-world-engineering-problems--complete-solutions)
15. [Production Readiness Checklist & Reference Sheet](#15-production-readiness-checklist--reference-sheet)

---

## 1. Modern Python Full-Stack Architecture

A production Python full-stack system separates concerns clearly across presentation, API gateway/reverse proxy, application logic, background workers, caching, and persistent storage.

### 1.1 High-Level Reference Architecture

```
                         ┌──────────────────────────────┐
                         │      Browser / Mobile        │
                         │  (React/Next.js or HTMX UI)  │
                         └──────────────┬───────────────┘
                                        │ HTTPS / WSS
                         ┌──────────────▼───────────────┐
                         │    Nginx / Reverse Proxy     │
                         │  (TLS, Rate Limit, Static)   │
                         └──────────────┬───────────────┘
                                        │
              ┌─────────────────────────┴─────────────────────────┐
              ▼                                                   ▼
┌──────────────────────────────┐                 ┌──────────────────────────────┐
│     FastAPI / Gunicorn       │                 │      Django / Daphne         │
│   (Async REST & WebSockets)  │                 │   (Admin, CMS, SSR, DRF)     │
└──────────────┬───────────────┘                 └──────────────┬───────────────┘
               │                                                │
       ┌───────┴─────────────────────────┬──────────────────────┘
       ▼                                 ▼
┌─────────────────┐             ┌─────────────────┐
│   PostgreSQL    │             │      Redis      │
│ (Primary Store) │             │ (Cache / Broker)│
└─────────────────┘             └────────┬────────┘
                                         │
                                ┌────────▼────────┐
                                │  Celery Worker  │
                                │  & Celery Beat  │
                                └─────────────────┘
```

### 1.2 Choosing the Right Stack

| Use Case | Recommended Backend | Recommended Frontend | Database |
| :--- | :--- | :--- | :--- |
| High-concurrency JSON API / Microservices | FastAPI + Uvicorn | React / TypeScript (Vite) | PostgreSQL + SQLAlchemy 2.0 |
| Content-heavy app, SaaS MVP, Admin panel | Django + DRF | HTMX + Alpine.js + Tailwind | PostgreSQL + Django ORM |
| Data Science / AI-powered Web App | FastAPI + Pydantic v2 | Next.js or Streamlit | PostgreSQL (`pgvector`) + Redis |
| Real-time Dashboards / Collaboration | FastAPI WebSockets | React + Zustand | PostgreSQL + Redis Pub/Sub |

### 1.3 Monorepo Directory Structure

```text
taskflow/
├── .github/workflows/ci.yml
├── docker-compose.yml
├── docker-compose.prod.yml
├── nginx/
│   └── nginx.conf
├── backend/
│   ├── alembic/
│   ├── alembic.ini
│   ├── pyproject.toml
│   ├── Dockerfile
│   ├── app/
│   │   ├── main.py
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   ├── security.py
│   │   │   └── logging.py
│   │   ├── db/
│   │   │   ├── base.py
│   │   │   └── session.py
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── api/v1/
│   │   ├── services/
│   │   └── workers/
│   └── tests/
└── frontend/
    ├── package.json
    ├── tsconfig.json
    ├── Dockerfile
    └── src/
        ├── api/
        ├── components/
        ├── hooks/
        ├── pages/
        └── store/
```

---

## 2. Advanced Python for Full-Stack Engineers

Modern full-stack Python relies heavily on type safety, asynchronous I/O, structured data validation, and clean resource management.

### 2.1 Type Hinting & Generics

```python
from typing import Generic, TypeVar
from pydantic import BaseModel

T = TypeVar("T")

class PaginatedResponse(BaseModel, Generic[T]):
    items: list[T]
    total: int
    page: int
    page_size: int

    @property
    def total_pages(self) -> int:
        return (self.total + self.page_size - 1) // self.page_size
```

### 2.2 Asynchronous Programming (`asyncio`)

I/O-bound workloads (HTTP calls, DB queries, Redis calls) scale dramatically better with `asyncio`. Never block the event loop with CPU-heavy work or synchronous libraries (e.g., `requests`, `time.sleep`).

```python
import asyncio
import httpx
import time

async def fetch_url(client: httpx.AsyncClient, url: str) -> dict:
    response = await client.get(url, timeout=10.0)
    response.raise_for_status()
    return {"url": url, "status": response.status_code, "size": len(response.content)}

async def fetch_all(urls: list[str]) -> list[dict]:
    async with httpx.AsyncClient() as client:
        tasks = [fetch_url(client, url) for url in urls]
        return await asyncio.gather(*tasks, return_exceptions=False)

async def main() -> None:
    urls = [
        "https://httpbin.org/delay/1",
        "https://httpbin.org/delay/1",
        "https://httpbin.org/delay/1",
    ]
    start = time.perf_counter()
    results = await fetch_all(urls)
    elapsed = time.perf_counter() - start
    print(f"Fetched {len(results)} URLs in {elapsed:.2f}s (concurrently)")

if __name__ == "__main__":
    asyncio.run(main())
```

### 2.3 Pydantic v2 Validation & Settings Management

```python
from functools import lru_cache
from pydantic import Field, PostgresDsn, RedisDsn, field_validator
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", case_sensitive=False, extra="ignore")

    APP_NAME: str = "TaskFlow API"
    ENVIRONMENT: str = Field(default="development", pattern="^(development|staging|production)$")
    DEBUG: bool = False
    SECRET_KEY: str = Field(min_length=32)
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    REFRESH_TOKEN_EXPIRE_DAYS: int = 7

    DATABASE_URL: PostgresDsn
    REDIS_URL: RedisDsn
    ALLOWED_ORIGINS: list[str] = ["http://localhost:5173"]

    @field_validator("ALLOWED_ORIGINS", mode="before")
    @classmethod
    def parse_origins(cls, v: str | list[str]) -> list[str]:
        if isinstance(v, str):
            return [origin.strip() for origin in v.split(",") if origin.strip()]
        return v

@lru_cache
def get_settings() -> Settings:
    return Settings()
```

### 2.4 Decorators for Retries & Execution Timing

```python
import asyncio
import functools
import logging
import time
from collections.abc import Callable
from typing import Any

logger = logging.getLogger(__name__)

def async_retry(max_attempts: int = 3, base_delay: float = 0.5) -> Callable:
    def decorator(func: Callable) -> Callable:
        @functools.wraps(func)
        async def wrapper(*args: Any, **kwargs: Any) -> Any:
            last_exc: Exception | None = None
            for attempt in range(1, max_attempts + 1):
                try:
                    return await func(*args, **kwargs)
                except Exception as exc:
                    last_exc = exc
                    if attempt == max_attempts:
                        raise
                    delay = base_delay * (2 ** (attempt - 1))
                    logger.warning(
                        "Attempt %d/%d failed for %s: %s. Retrying in %.2fs",
                        attempt, max_attempts, func.__name__, exc, delay,
                    )
                    await asyncio.sleep(delay)
            raise last_exc  # type: ignore[misc]
        return wrapper
    return decorator

def measure_time(func: Callable) -> Callable:
    @functools.wraps(func)
    async def wrapper(*args: Any, **kwargs: Any) -> Any:
        start = time.perf_counter()
        try:
            return await func(*args, **kwargs)
        finally:
            logger.info("%s executed in %.3f ms", func.__name__, (time.perf_counter() - start) * 1000)
    return wrapper
```

### 2.5 Async Context Managers

```python
from contextlib import asynccontextmanager
from collections.abc import AsyncIterator
import logging

logger = logging.getLogger(__name__)

@asynccontextmanager
async def unit_of_work(session) -> AsyncIterator[None]:
    """Ensures atomic commit or rollback for database operations."""
    try:
        yield
        await session.commit()
    except Exception:
        await session.rollback()
        logger.exception("Transaction rolled back due to error")
        raise
```

---

## 3. Frontend Foundations & Integration Strategies

Python full-stack engineers typically integrate backends using either a **Decoupled SPA (React + TypeScript)** or a **Hypermedia-driven SSR approach (HTMX + Jinja2/Django Templates)**.

### 3.1 Modern React + TypeScript API Client (Axios + JWT Refresh)

```typescript
// frontend/src/api/client.ts
import axios, { AxiosError, InternalAxiosRequestConfig } from "axios";

const API_BASE_URL = import.meta.env.VITE_API_URL ?? "http://localhost:8000/api/v1";

export const apiClient = axios.create({
  baseURL: API_BASE_URL,
  headers: { "Content-Type": "application/json" },
  withCredentials: true,
});

apiClient.interceptors.request.use((config: InternalAxiosRequestConfig) => {
  const token = localStorage.getItem("access_token");
  if (token && config.headers) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

apiClient.interceptors.response.use(
  (response) => response,
  async (error: AxiosError) => {
    const originalRequest = error.config as InternalAxiosRequestConfig & { _retry?: boolean };
    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;
      try {
        const refreshToken = localStorage.getItem("refresh_token");
        const { data } = await axios.post(`${API_BASE_URL}/auth/refresh`, {
          refresh_token: refreshToken,
        });
        localStorage.setItem("access_token", data.access_token);
        originalRequest.headers.Authorization = `Bearer ${data.access_token}`;
        return apiClient(originalRequest);
      } catch {
        localStorage.removeItem("access_token");
        localStorage.removeItem("refresh_token");
        window.location.href = "/login";
      }
    }
    return Promise.reject(error);
  }
);
```

### 3.2 React Component with Optimistic UI & Error Handling

```tsx
// frontend/src/components/TaskList.tsx
import React, { useEffect, useState } from "react";
import { apiClient } from "../api/client";

interface Task {
  id: number;
  title: string;
  description?: string;
  status: "todo" | "in_progress" | "done";
  priority: "low" | "medium" | "high";
}

export const TaskList: React.FC = () => {
  const [tasks, setTasks] = useState<Task[]>([]);
  const [title, setTitle] = useState("");
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const fetchTasks = async () => {
      try {
        const res = await apiClient.get<{ items: Task[] }>("/tasks");
        setTasks(res.data.items);
      } catch {
        setError("Failed to load tasks. Please try again.");
      } finally {
        setLoading(false);
      }
    };
    fetchTasks();
  }, []);

  const handleCreate = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!title.trim()) return;
    try {
      const res = await apiClient.post<Task>("/tasks", {
        title: title.trim(),
        priority: "medium",
      });
      setTasks((prev) => [res.data, ...prev]);
      setTitle("");
    } catch {
      setError("Could not create task.");
    }
  };

  const toggleStatus = async (task: Task) => {
    const nextStatus = task.status === "done" ? "todo" : "done";
    const previous = tasks;
    setTasks((curr) =>
      curr.map((t) => (t.id === task.id ? { ...t, status: nextStatus } : t))
    );
    try {
      await apiClient.patch(`/tasks/${task.id}`, { status: nextStatus });
    } catch {
      setTasks(previous); // Rollback optimistic update
      setError("Failed to update task status.");
    }
  };

  if (loading) return <div className="p-6 text-gray-500">Loading tasks...</div>;

  return (
    <div className="max-w-2xl mx-auto p-6">
      <h1 className="text-2xl font-bold mb-4">My Tasks</h1>
      {error && (
        <div className="mb-4 p-3 bg-red-100 text-red-700 rounded">{error}</div>
      )}
      <form onSubmit={handleCreate} className="flex gap-2 mb-6">
        <input
          type="text"
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          placeholder="Add a new task..."
          className="flex-1 border rounded px-3 py-2"
        />
        <button
          type="submit"
          className="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700"
        >
          Add
        </button>
      </form>
      <ul className="space-y-2">
        {tasks.map((task) => (
          <li
            key={task.id}
            className="flex items-center justify-between p-3 border rounded shadow-sm"
          >
            <label className="flex items-center gap-3 cursor-pointer">
              <input
                type="checkbox"
                checked={task.status === "done"}
                onChange={() => toggleStatus(task)}
              />
              <span className={task.status === "done" ? "line-through text-gray-400" : ""}>
                {task.title}
              </span>
            </label>
            <span className="text-xs uppercase font-semibold px-2 py-1 rounded bg-gray-100">
              {task.priority}
            </span>
          </li>
        ))}
      </ul>
    </div>
  );
};
```

### 3.3 Hypermedia Alternative: FastAPI + Jinja2 + HTMX

For server-rendered apps that avoid complex JavaScript build chains:

```html
<!-- templates/tasks.html -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>TaskFlow (HTMX)</title>
  <script src="https://unpkg.com/htmx.org@1.9.12"></script>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-50 p-8">
  <div class="max-w-xl mx-auto bg-white p-6 rounded shadow">
    <h1 class="text-xl font-bold mb-4">Tasks</h1>
    <form
      hx-post="/ui/tasks"
      hx-target="#task-list"
      hx-swap="afterbegin"
      hx-on::after-request="this.reset()"
      class="flex gap-2 mb-4"
    >
      <input name="title" required placeholder="New task..." class="flex-1 border rounded px-3 py-2" />
      <button type="submit" class="bg-indigo-600 text-white px-4 py-2 rounded">Add</button>
    </form>
    <ul id="task-list" class="space-y-2">
      {% for task in tasks %}
        {% include "partials/task_item.html" %}
      {% endfor %}
    </ul>
  </div>
</body>
</html>
```

```html
<!-- templates/partials/task_item.html -->
<li id="task-{{ task.id }}" class="flex justify-between items-center p-3 border rounded">
  <span>{{ task.title }}</span>
  <button
    hx-delete="/ui/tasks/{{ task.id }}"
    hx-target="#task-{{ task.id }}"
    hx-swap="outerHTML"
    class="text-red-500 text-sm hover:underline"
  >
    Delete
  </button>
</li>
```

---

## 4. Backend Engineering with FastAPI (Async REST APIs)

FastAPI combines Starlette (ASGI web framework) and Pydantic (data validation) to provide automatic OpenAPI documentation, high performance, and dependency injection.

### 4.1 Application Factory & Lifespan Management

```python
# backend/app/main.py
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request, status
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import JSONResponse
import logging

from app.core.config import get_settings
from app.core.logging import setup_logging
from app.api.v1.router import api_router
from app.db.session import engine

settings = get_settings()
logger = logging.getLogger(__name__)

@asynccontextmanager
async def lifespan(app: FastAPI):
    setup_logging()
    logger.info("Starting %s in %s mode", settings.APP_NAME, settings.ENVIRONMENT)
    yield
    await engine.dispose()
    logger.info("Database connections closed cleanly.")

def create_app() -> FastAPI:
    app = FastAPI(
        title=settings.APP_NAME,
        version="1.0.0",
        openapi_url="/api/v1/openapi.json" if settings.ENVIRONMENT != "production" else None,
        lifespan=lifespan,
    )

    app.add_middleware(
        CORSMiddleware,
        allow_origins=settings.ALLOWED_ORIGINS,
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )

    @app.exception_handler(Exception)
    async def global_exception_handler(request: Request, exc: Exception):
        logger.exception("Unhandled error on %s %s", request.method, request.url.path)
        return JSONResponse(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            content={"detail": "Internal server error"},
        )

    @app.get("/health", tags=["Health"])
    async def health_check():
        return {"status": "ok", "environment": settings.ENVIRONMENT}

    app.include_router(api_router, prefix="/api/v1")
    return app

app = create_app()
```

### 4.2 Layered Architecture: Router → Service → Repository

Separating HTTP concerns from business logic makes code testable and maintainable.

```python
# backend/app/schemas/task.py
from datetime import datetime
from enum import Enum
from pydantic import BaseModel, ConfigDict, Field

class TaskStatus(str, Enum):
    TODO = "todo"
    IN_PROGRESS = "in_progress"
    DONE = "done"

class TaskPriority(str, Enum):
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"

class TaskCreate(BaseModel):
    title: str = Field(min_length=1, max_length=200)
    description: str | None = Field(default=None, max_length=2000)
    priority: TaskPriority = TaskPriority.MEDIUM

class TaskUpdate(BaseModel):
    title: str | None = Field(default=None, min_length=1, max_length=200)
    description: str | None = Field(default=None, max_length=2000)
    status: TaskStatus | None = None
    priority: TaskPriority | None = None

class TaskRead(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    title: str
    description: str | None
    status: TaskStatus
    priority: TaskPriority
    owner_id: int
    created_at: datetime
    updated_at: datetime
```

```python
# backend/app/api/v1/tasks.py
from fastapi import APIRouter, Depends, HTTPException, Query, status
from sqlalchemy.ext.asyncio import AsyncSession

from app.db.session import get_db
from app.api.deps import get_current_user
from app.models.user import User
from app.schemas.task import TaskCreate, TaskRead, TaskUpdate, TaskStatus
from app.services.task_service import TaskService

router = APIRouter(prefix="/tasks", tags=["Tasks"])

@router.post("/", response_model=TaskRead, status_code=status.HTTP_201_CREATED)
async def create_task(
    payload: TaskCreate,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    return await TaskService(db).create_task(owner_id=current_user.id, data=payload)

@router.get("/", response_model=dict)
async def list_tasks(
    page: int = Query(1, ge=1),
    page_size: int = Query(20, ge=1, le=100),
    status_filter: TaskStatus | None = Query(None, alias="status"),
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    items, total = await TaskService(db).list_tasks(
        owner_id=current_user.id,
        page=page,
        page_size=page_size,
        status=status_filter,
    )
    return {
        "items": [TaskRead.model_validate(item) for item in items],
        "total": total,
        "page": page,
        "page_size": page_size,
    }

@router.get("/{task_id}", response_model=TaskRead)
async def get_task(
    task_id: int,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    task = await TaskService(db).get_task(task_id=task_id, owner_id=current_user.id)
    if not task:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Task not found")
    return task

@router.patch("/{task_id}", response_model=TaskRead)
async def update_task(
    task_id: int,
    payload: TaskUpdate,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    task = await TaskService(db).update_task(
        task_id=task_id, owner_id=current_user.id, data=payload
    )
    if not task:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Task not found")
    return task

@router.delete("/{task_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_task(
    task_id: int,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    deleted = await TaskService(db).delete_task(task_id=task_id, owner_id=current_user.id)
    if not deleted:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Task not found")
```

---

## 5. Backend Engineering with Django & Django REST Framework

Django is ideal when you want "batteries included": ORM, migrations, authentication, admin UI, forms, and security middlewares out of the box.

### 5.1 Models with Indexes & Constraints

```python
# django_app/tasks/models.py
from django.conf import settings
from django.db import models

class Task(models.Model):
    class Status(models.TextChoices):
        TODO = "todo", "To Do"
        IN_PROGRESS = "in_progress", "In Progress"
        DONE = "done", "Done"

    class Priority(models.TextChoices):
        LOW = "low", "Low"
        MEDIUM = "medium", "Medium"
        HIGH = "high", "High"

    title = models.CharField(max_length=200)
    description = models.TextField(blank=True, default="")
    status = models.CharField(max_length=20, choices=Status.choices, default=Status.TODO)
    priority = models.CharField(max_length=10, choices=Priority.choices, default=Priority.MEDIUM)
    owner = models.ForeignKey(
        settings.AUTH_USER_MODEL, on_delete=models.CASCADE, related_name="tasks"
    )
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ["-created_at"]
        indexes = [
            models.Index(fields=["owner", "status"]),
            models.Index(fields=["-created_at"]),
        ]

    def __str__(self) -> str:
        return f"{self.title} ({self.status})"
```

### 5.2 DRF Serializer & ViewSet with Object Permissions

```python
# django_app/tasks/views.py
from rest_framework import permissions, serializers, viewsets
from rest_framework.decorators import action
from rest_framework.response import Response
from .models import Task

class TaskSerializer(serializers.ModelSerializer):
    owner_email = serializers.ReadOnlyField(source="owner.email")

    class Meta:
        model = Task
        fields = [
            "id", "title", "description", "status",
            "priority", "owner_email", "created_at", "updated_at",
        ]
        read_only_fields = ["id", "created_at", "updated_at"]

class IsOwner(permissions.BasePermission):
    def has_object_permission(self, request, view, obj) -> bool:
        return obj.owner_id == request.user.id

class TaskViewSet(viewsets.ModelViewSet):
    serializer_class = TaskSerializer
    permission_classes = [permissions.IsAuthenticated, IsOwner]
    filterset_fields = ["status", "priority"]
    search_fields = ["title", "description"]

    def get_queryset(self):
        # Prevent N+1 queries with select_related
        return Task.objects.select_related("owner").filter(owner=self.request.user)

    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)

    @action(detail=True, methods=["post"])
    def complete(self, request, pk=None):
        task = self.get_object()
        task.status = Task.Status.DONE
        task.save(update_fields=["status", "updated_at"])
        return Response(self.get_serializer(task).data)
```

---

## 6. Databases, ORMs & Migrations (PostgreSQL, SQLAlchemy 2.0, Alembic)

### 6.1 Async SQLAlchemy 2.0 Engine & Session

```python
# backend/app/db/session.py
from collections.abc import AsyncGenerator
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from app.core.config import get_settings

settings = get_settings()

engine = create_async_engine(
    str(settings.DATABASE_URL),
    echo=settings.DEBUG,
    pool_size=20,
    max_overflow=10,
    pool_pre_ping=True,
    pool_recycle=1800,
)

AsyncSessionLocal = async_sessionmaker(
    bind=engine,
    class_=AsyncSession,
    expire_on_commit=False,
    autoflush=False,
)

async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with AsyncSessionLocal() as session:
        try:
            yield session
        except Exception:
            await session.rollback()
            raise
```

### 6.2 Declarative Models with SQLAlchemy 2.0

```python
# backend/app/models/base.py
from datetime import datetime
from sqlalchemy import DateTime, func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase):
    pass

class TimestampMixin:
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), nullable=False
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), onupdate=func.now(), nullable=False
    )
```

```python
# backend/app/models/user.py
from sqlalchemy import Boolean, String
from sqlalchemy.orm import Mapped, mapped_column, relationship
from app.models.base import Base, TimestampMixin

class User(Base, TimestampMixin):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True, index=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True, nullable=False)
    hashed_password: Mapped[str] = mapped_column(String(255), nullable=False)
    full_name: Mapped[str] = mapped_column(String(120), nullable=False)
    is_active: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)
    is_superuser: Mapped[bool] = mapped_column(Boolean, default=False, nullable=False)

    tasks: Mapped[list["Task"]] = relationship(back_populates="owner", cascade="all, delete-orphan")
```

```python
# backend/app/models/task.py
from sqlalchemy import Enum as SQLEnum, ForeignKey, Index, String, Text
from sqlalchemy.orm import Mapped, mapped_column, relationship
from app.models.base import Base, TimestampMixin
from app.schemas.task import TaskPriority, TaskStatus

class Task(Base, TimestampMixin):
    __tablename__ = "tasks"
    __table_args__ = (
        Index("ix_tasks_owner_status", "owner_id", "status"),
    )

    id: Mapped[int] = mapped_column(primary_key=True, index=True)
    title: Mapped[str] = mapped_column(String(200), nullable=False)
    description: Mapped[str | None] = mapped_column(Text, nullable=True)
    status: Mapped[TaskStatus] = mapped_column(
        SQLEnum(TaskStatus, name="task_status"), default=TaskStatus.TODO, nullable=False
    )
    priority: Mapped[TaskPriority] = mapped_column(
        SQLEnum(TaskPriority, name="task_priority"), default=TaskPriority.MEDIUM, nullable=False
    )
    owner_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), nullable=False)

    owner: Mapped["User"] = relationship(back_populates="tasks")
```

### 6.3 Alembic Migrations Workflow

```bash
# Initialize Alembic (async template)
alembic init -t async alembic

# Generate a migration from model changes
alembic revision --autogenerate -m "create users and tasks tables"

# Apply migrations to database
alembic upgrade head

# Rollback one migration
alembic downgrade -1

# Inspect current revision
alembic current
```

---

## 7. Caching, Message Brokers & Background Jobs (Redis & Celery)

### 7.1 Redis Cache Utility (Cache-Aside Pattern)

```python
# backend/app/core/cache.py
import json
from typing import Any
import redis.asyncio as aioredis
from app.core.config import get_settings

settings = get_settings()
redis_client = aioredis.from_url(str(settings.REDIS_URL), decode_responses=True)

async def cache_get(key: str) -> Any | None:
    raw = await redis_client.get(key)
    return json.loads(raw) if raw else None

async def cache_set(key: str, value: Any, ttl_seconds: int = 300) -> None:
    await redis_client.set(key, json.dumps(value, default=str), ex=ttl_seconds)

async def cache_delete(key: str) -> None:
    await redis_client.delete(key)

async def cache_delete_pattern(pattern: str) -> None:
    keys = [key async for key in redis_client.scan_iter(match=pattern)]
    if keys:
        await redis_client.delete(*keys)
```

### 7.2 Celery Worker for Async Emails & Heavy Processing

```python
# backend/app/workers/celery_app.py
from celery import Celery
from app.core.config import get_settings

settings = get_settings()

celery_app = Celery(
    "taskflow_worker",
    broker=str(settings.REDIS_URL),
    backend=str(settings.REDIS_URL),
)

celery_app.conf.update(
    task_serializer="json",
    result_serializer="json",
    accept_content=["json"],
    timezone="UTC",
    enable_utc=True,
    task_acks_late=True,
    worker_prefetch_multiplier=1,
    task_routes={
        "app.workers.tasks.send_welcome_email": {"queue": "emails"},
        "app.workers.tasks.generate_report": {"queue": "reports"},
    },
)
```

```python
# backend/app/workers/tasks.py
import logging
from app.workers.celery_app import celery_app

logger = logging.getLogger(__name__)

@celery_app.task(bind=True, max_retries=3, default_retry_delay=10)
def send_welcome_email(self, user_email: str, full_name: str) -> dict:
    try:
        logger.info("Sending welcome email to %s (%s)", full_name, user_email)
        # Integrate SMTP / SES / SendGrid here
        return {"status": "sent", "email": user_email}
    except Exception as exc:
        raise self.retry(exc=exc)

@celery_app.task
def generate_report(owner_id: int) -> str:
    logger.info("Generating CSV report for owner_id=%s", owner_id)
    return f"/reports/owner_{owner_id}.csv"
```

Run the worker:
```bash
celery -A app.workers.celery_app worker --loglevel=info -Q default,emails,reports
```

---

## 8. Authentication, Authorization & Web Security

### 8.1 Password Hashing (Argon2 / Bcrypt) & JWT Tokens

```python
# backend/app/core/security.py
from datetime import datetime, timedelta, timezone
from typing import Any
from jose import JWTError, jwt
from passlib.context import CryptContext
from app.core.config import get_settings

settings = get_settings()
ALGORITHM = "HS256"

pwd_context = CryptContext(schemes=["argon2", "bcrypt"], deprecated="auto")

def hash_password(password: str) -> str:
    return pwd_context.hash(password)

def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)

def create_token(subject: str | int, expires_delta: timedelta, token_type: str = "access") -> str:
    expire = datetime.now(timezone.utc) + expires_delta
    payload: dict[str, Any] = {
        "sub": str(subject),
        "type": token_type,
        "exp": expire,
        "iat": datetime.now(timezone.utc),
    }
    return jwt.encode(payload, settings.SECRET_KEY, algorithm=ALGORITHM)

def decode_token(token: str) -> dict[str, Any]:
    try:
        return jwt.decode(token, settings.SECRET_KEY, algorithms=[ALGORITHM])
    except JWTError as exc:
        raise ValueError("Invalid or expired token") from exc
```

### 8.2 OWASP Top 10 Mitigations for Python Full-Stack

| Vulnerability | Mitigation |
| :--- | :--- |
| **SQL Injection** | Always use parameterized queries via SQLAlchemy / Django ORM. Never interpolate user input into `text(f"...")`. |
| **XSS (Cross-Site Scripting)** | Escape output in Jinja2/Django (`autoescape=True`), sanitize rich HTML with `nh3`/`bleach`, enforce CSP headers. |
| **CSRF** | Use `SameSite=Lax` or `Strict` cookies and CSRF tokens for cookie-authenticated state-changing endpoints. |
| **Broken Access Control** | Check `obj.owner_id == current_user.id` or RBAC roles on **every** endpoint. |
| **Sensitive Data Exposure** | Store secrets in env vars/Vault, hash passwords with Argon2/bcrypt, enforce HTTPS/HSTS. |
| **Rate Limiting / Brute Force** | Enforce Redis-backed sliding window rate limiting at Nginx or FastAPI middleware. |

---

## 9. Real-Time Communication (WebSockets & Server-Sent Events)

### 9.1 FastAPI WebSocket Connection Manager

```python
# backend/app/api/v1/ws.py
from fastapi import APIRouter, WebSocket, WebSocketDisconnect
from collections import defaultdict

router = APIRouter()

class ConnectionManager:
    def __init__(self) -> None:
        self.active_connections: dict[int, list[WebSocket]] = defaultdict(list)

    async def connect(self, room_id: int, websocket: WebSocket) -> None:
        await websocket.accept()
        self.active_connections[room_id].append(websocket)

    def disconnect(self, room_id: int, websocket: WebSocket) -> None:
        if websocket in self.active_connections[room_id]:
            self.active_connections[room_id].remove(websocket)

    async def broadcast(self, room_id: int, message: dict) -> None:
        for connection in list(self.active_connections[room_id]):
            try:
                await connection.send_json(message)
            except Exception:
                self.disconnect(room_id, connection)

manager = ConnectionManager()

@router.websocket("/ws/tasks/{room_id}")
async def task_updates_ws(websocket: WebSocket, room_id: int):
    await manager.connect(room_id, websocket)
    try:
        while True:
            data = await websocket.receive_json()
            await manager.broadcast(room_id, {"event": "task_update", "data": data})
    except WebSocketDisconnect:
        manager.disconnect(room_id, websocket)
```

---

## 10. Automated Testing Strategy (Unit, Integration, E2E)

### 10.1 Async Pytest Fixtures (`conftest.py`)

```python
# backend/tests/conftest.py
import pytest_asyncio
from httpx import ASGITransport, AsyncClient
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

from app.main import app
from app.db.session import get_db
from app.models.base import Base

TEST_DATABASE_URL = "sqlite+aiosqlite:///:memory:"

@pytest_asyncio.fixture(scope="function")
async def db_session():
    engine = create_async_engine(TEST_DATABASE_URL, echo=False)
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)

    session_factory = async_sessionmaker(bind=engine, class_=AsyncSession, expire_on_commit=False)
    async with session_factory() as session:
        yield session

    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
    await engine.dispose()

@pytest_asyncio.fixture(scope="function")
async def client(db_session: AsyncSession):
    async def override_get_db():
        yield db_session

    app.dependency_overrides[get_db] = override_get_db
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        yield ac
    app.dependency_overrides.clear()
```

### 10.2 Integration Test Example

```python
# backend/tests/test_tasks.py
import pytest
from httpx import AsyncClient

@pytest.mark.asyncio
async def test_health_endpoint(client: AsyncClient):
    response = await client.get("/health")
    assert response.status_code == 200
    assert response.json()["status"] == "ok"

@pytest.mark.asyncio
async def test_auth_and_task_crud(client: AsyncClient):
    # Register user
    reg = await client.post("/api/v1/auth/register", json={
        "email": "alice@example.com",
        "password": "StrongPassword123!",
        "full_name": "Alice Doe",
    })
    assert reg.status_code == 201

    # Login
    login = await client.post("/api/v1/auth/login", json={
        "email": "alice@example.com",
        "password": "StrongPassword123!",
    })
    assert login.status_code == 200
    token = login.json()["access_token"]
    headers = {"Authorization": f"Bearer {token}"}

    # Create task
    create = await client.post("/api/v1/tasks/", json={
        "title": "Write tests",
        "priority": "high",
    }, headers=headers)
    assert create.status_code == 201
    task_id = create.json()["id"]

    # List tasks
    listed = await client.get("/api/v1/tasks/", headers=headers)
    assert listed.status_code == 200
    assert listed.json()["total"] == 1

    # Update task
    patch = await client.patch(f"/api/v1/tasks/{task_id}", json={"status": "done"}, headers=headers)
    assert patch.status_code == 200
    assert patch.json()["status"] == "done"

    # Delete task
    delete = await client.delete(f"/api/v1/tasks/{task_id}", headers=headers)
    assert delete.status_code == 204
```

---

## 11. DevOps, Docker, CI/CD & Production Deployment

### 11.1 Production Multi-Stage Dockerfile (Backend)

```dockerfile
# backend/Dockerfile
FROM python:3.12-slim AS builder

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends gcc libpq-dev && rm -rf /var/lib/apt/lists/*
COPY requirements.txt .
RUN pip wheel --no-cache-dir --no-deps --wheel-dir /app/wheels -r requirements.txt

FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

RUN groupadd -r appgroup && useradd -r -g appgroup appuser
WORKDIR /app

COPY --from=builder /app/wheels /wheels
RUN pip install --no-cache /wheels/* && rm -rf /wheels

COPY . .
RUN chown -R appuser:appgroup /app
USER appuser

EXPOSE 8000
CMD ["gunicorn", "app.main:app", "-k", "uvicorn.workers.UvicornWorker", "-w", "4", "-b", "0.0.0.0:8000"]
```

### 11.2 Docker Compose Stack

```yaml
# docker-compose.yml
version: "3.9"

services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: taskflow
      POSTGRES_PASSWORD: taskflow_password
      POSTGRES_DB: taskflow_db
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U taskflow -d taskflow_db"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data

  backend:
    build: ./backend
    env_file: ./backend/.env
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    ports:
      - "8000:8000"

  worker:
    build: ./backend
    command: celery -A app.workers.celery_app worker --loglevel=info
    env_file: ./backend/.env
    depends_on:
      - db
      - redis

  frontend:
    build: ./frontend
    ports:
      - "5173:80"
    depends_on:
      - backend

volumes:
  postgres_data:
  redis_data:
```

### 11.3 GitHub Actions CI Pipeline

```yaml
# .github/workflows/ci.yml
name: CI Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  backend-ci:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./backend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install dependencies
        run: |
          pip install --upgrade pip
          pip install -r requirements.txt pytest pytest-asyncio ruff mypy
      - name: Lint with Ruff
        run: ruff check app tests
      - name: Type check with MyPy
        run: mypy app
      - name: Run tests
        run: pytest -v --tb=short
```

---

## 12. Observability, Logging, Metrics & Performance Tuning

### 12.1 Structured JSON Logging

```python
# backend/app/core/logging.py
import logging
import json
from datetime import datetime, timezone

class JSONFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        log_record = {
            "timestamp": datetime.now(timezone.utc).isoformat(),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
        }
        if record.exc_info:
            log_record["exception"] = self.formatException(record.exc_info)
        return json.dumps(log_record)

def setup_logging(level: int = logging.INFO) -> None:
    handler = logging.StreamHandler()
    handler.setFormatter(JSONFormatter())
    root = logging.getLogger()
    root.handlers.clear()
    root.addHandler(handler)
    root.setLevel(level)
```

### 12.2 Request ID & Latency Middleware

```python
import time
import uuid
import logging
from fastapi import Request

logger = logging.getLogger("http.access")

async def request_logging_middleware(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
    start = time.perf_counter()
    response = await call_next(request)
    duration_ms = (time.perf_counter() - start) * 1000
    response.headers["X-Request-ID"] = request_id
    logger.info(
        "%s %s -> %d (%.2f ms) [req_id=%s]",
        request.method,
        request.url.path,
        response.status_code,
        duration_ms,
        request_id,
    )
    return response
```

---

## 13. End-to-End Capstone Project: TaskFlow API & UI

Below is the complete service layer tying together SQLAlchemy 2.0, Redis caching, authorization, and clean pagination.

```python
# backend/app/services/task_service.py
from sqlalchemy import func, select
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.cache import cache_delete_pattern, cache_get, cache_set
from app.models.task import Task
from app.schemas.task import TaskCreate, TaskStatus, TaskUpdate

class TaskService:
    def __init__(self, db: AsyncSession) -> None:
        self.db = db

    async def create_task(self, owner_id: int, data: TaskCreate) -> Task:
        task = Task(
            title=data.title,
            description=data.description,
            priority=data.priority,
            owner_id=owner_id,
        )
        self.db.add(task)
        await self.db.commit()
        await self.db.refresh(task)
        await cache_delete_pattern(f"tasks:owner:{owner_id}:*")
        return task

    async def list_tasks(
        self,
        owner_id: int,
        page: int = 1,
        page_size: int = 20,
        status: TaskStatus | None = None,
    ) -> tuple[list[Task], int]:
        filters = [Task.owner_id == owner_id]
        if status is not None:
            filters.append(Task.status == status)

        count_stmt = select(func.count(Task.id)).where(*filters)
        total = (await self.db.execute(count_stmt)).scalar_one()

        stmt = (
            select(Task)
            .where(*filters)
            .order_by(Task.created_at.desc())
            .offset((page - 1) * page_size)
            .limit(page_size)
        )
        items = list((await self.db.execute(stmt)).scalars().all())
        return items, total

    async def get_task(self, task_id: int, owner_id: int) -> Task | None:
        cache_key = f"tasks:owner:{owner_id}:id:{task_id}"
        cached = await cache_get(cache_key)
        if cached:
            return Task(**cached)

        stmt = select(Task).where(Task.id == task_id, Task.owner_id == owner_id)
        task = (await self.db.execute(stmt)).scalar_one_or_none()
        if task:
            await cache_set(
                cache_key,
                {
                    "id": task.id,
                    "title": task.title,
                    "description": task.description,
                    "status": task.status.value,
                    "priority": task.priority.value,
                    "owner_id": task.owner_id,
                    "created_at": task.created_at.isoformat(),
                    "updated_at": task.updated_at.isoformat(),
                },
                ttl_seconds=120,
            )
        return task

    async def update_task(self, task_id: int, owner_id: int, data: TaskUpdate) -> Task | None:
        stmt = select(Task).where(Task.id == task_id, Task.owner_id == owner_id)
        task = (await self.db.execute(stmt)).scalar_one_or_none()
        if not task:
            return None

        update_data = data.model_dump(exclude_unset=True)
        for field, value in update_data.items():
            setattr(task, field, value)

        await self.db.commit()
        await self.db.refresh(task)
        await cache_delete_pattern(f"tasks:owner:{owner_id}:*")
        return task

    async def delete_task(self, task_id: int, owner_id: int) -> bool:
        stmt = select(Task).where(Task.id == task_id, Task.owner_id == owner_id)
        task = (await self.db.execute(stmt)).scalar_one_or_none()
        if not task:
            return False

        await self.db.delete(task)
        await self.db.commit()
        await cache_delete_pattern(f"tasks:owner:{owner_id}:*")
        return True
```

---

## 14. Real-World Engineering Problems & Complete Solutions

### Problem 1: Eliminating the N+1 Query Problem in SQLAlchemy 2.0

**Scenario:** Fetching 100 users and iterating over `user.tasks` executes 101 queries.

**Solution:** Use `selectinload` (for one-to-many) or `joinedload` (for many-to-one).

```python
from sqlalchemy import select
from sqlalchemy.orm import selectinload
from app.models.user import User

async def get_users_with_tasks(db):
    stmt = select(User).options(selectinload(User.tasks))
    result = await db.execute(stmt)
    return result.scalars().unique().all()  # Only 2 SQL queries total!
```

### Problem 2: Redis-Backed Sliding Window Rate Limiter

**Scenario:** Limit each client IP to 100 requests per 60 seconds.

**Solution:**

```python
import time
from fastapi import HTTPException, Request, status
import redis.asyncio as aioredis

async def rate_limit(request: Request, redis: aioredis.Redis, limit: int = 100, window: int = 60):
    client_ip = request.client.host if request.client else "unknown"
    key = f"rate_limit:{client_ip}"
    now = time.time()
    window_start = now - window

    async with redis.pipeline(transaction=True) as pipe:
        pipe.zremrangebyscore(key, 0, window_start)
        pipe.zadd(key, {str(now): now})
        pipe.zcard(key)
        pipe.expire(key, window)
        _, _, request_count, _ = await pipe.execute()

    if request_count > limit:
        raise HTTPException(
            status_code=status.HTTP_429_TOO_MANY_REQUESTS,
            detail="Rate limit exceeded. Please try again later.",
        )
```

### Problem 3: Cursor-Based Pagination for Large Tables

**Scenario:** `OFFSET 1000000` is slow in PostgreSQL because it scans and discards 1M rows.

**Solution:** Paginate by `(created_at, id)` cursor:

```python
from datetime import datetime
from sqlalchemy import and_, or_, select
from app.models.task import Task

async def list_tasks_cursor(
    db,
    owner_id: int,
    limit: int = 20,
    cursor_created_at: datetime | None = None,
    cursor_id: int | None = None,
):
    stmt = select(Task).where(Task.owner_id == owner_id)
    if cursor_created_at is not None and cursor_id is not None:
        stmt = stmt.where(
            or_(
                Task.created_at < cursor_created_at,
                and_(Task.created_at == cursor_created_at, Task.id < cursor_id),
            )
        )
    stmt = stmt.order_by(Task.created_at.desc(), Task.id.desc()).limit(limit)
    return list((await db.execute(stmt)).scalars().all())
```

### Problem 4: Safe Concurrent Balance/Inventory Update (Pessimistic Locking)

**Scenario:** Two concurrent requests try to deduct stock or credits simultaneously.

**Solution:** Use `SELECT ... FOR UPDATE` inside a transaction.

```python
from sqlalchemy import select

async def deduct_credits(db, wallet_id: int, amount: int):
    stmt = select(Wallet).where(Wallet.id == wallet_id).with_for_update()
    wallet = (await db.execute(stmt)).scalar_one()
    if wallet.balance < amount:
        raise ValueError("Insufficient funds")
    wallet.balance -= amount
    await db.commit()
    return wallet
```

---

## 15. Production Readiness Checklist & Reference Sheet

### 15.1 Pre-Launch Checklist
- [ ] `DEBUG=False` and secrets injected via environment variables / secret manager.
- [ ] Database migrations run cleanly (`alembic upgrade head`).
- [ ] Indexes added for foreign keys and frequent `WHERE`/`ORDER BY` columns.
- [ ] Passwords hashed with Argon2 or Bcrypt; JWT secrets at least 256 bits.
- [ ] CORS `allow_origins` restricted to exact frontend domains (no `*` with credentials).
- [ ] Rate limiting enabled on authentication and expensive endpoints.
- [ ] Structured JSON logging configured with `X-Request-ID` tracing.
- [ ] Health checks (`/health`, `/ready`) wired into orchestrator/load balancer.
- [ ] Automated CI pipeline running `ruff`, `mypy`, and `pytest`.
- [ ] Non-root user configured in production Dockerfiles.
- [ ] Automated database backups and restore drill verified.

---
*End of Guide — Python Full Stack Technical Guide*