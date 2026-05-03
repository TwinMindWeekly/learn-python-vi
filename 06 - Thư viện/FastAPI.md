---
tags:
  - python
  - library
  - fastapi
  - web
created: 2026-05-03
---

# 🚀 FastAPI

[[MOC - Học Python|← Trang chủ]]

> [!info] FastAPI là gì?
> Framework web Python **siêu nhanh**, hỗ trợ async, auto-validate qua type hints, auto sinh OpenAPI/Swagger docs.

---

## 📥 Cài đặt

```bash
pip install fastapi uvicorn[standard]
```

---

## 🎬 Hello World

```python
# main.py
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def root():
    return {"message": "Hello, FastAPI"}

@app.get("/items/{id}")
def get_item(id: int):
    return {"id": id}
```

```bash
uvicorn main:app --reload
```

→ Mở `http://localhost:8000` → API chạy
→ `http://localhost:8000/docs` → Swagger UI

---

## 🎯 Path & Query parameters

```python
@app.get("/users/{user_id}")
def get_user(user_id: int):                  # path param + auto convert
    return {"user_id": user_id}

@app.get("/items")
def list_items(skip: int = 0, limit: int = 10):  # query param
    return {"skip": skip, "limit": limit}

# Optional
from typing import Optional

@app.get("/search")
def search(q: Optional[str] = None):
    return {"q": q}
```

URL: `/items?skip=0&limit=20`

---

## 📥 Request body với Pydantic

```python
from pydantic import BaseModel, EmailStr, Field

class UserCreate(BaseModel):
    name: str = Field(min_length=2, max_length=50)
    email: EmailStr
    age: int = Field(ge=0, le=150)

@app.post("/users")
def create_user(user: UserCreate):
    return {"created": user}
```

→ Tự validate. Nếu sai → 422 với chi tiết lỗi.

---

## 📤 Response Model

```python
class UserOut(BaseModel):
    id: int
    name: str
    email: EmailStr

@app.post("/users", response_model=UserOut)
def create_user(user: UserCreate) -> UserOut:
    db_user = {"id": 1, **user.model_dump()}
    return db_user      # password (nếu có) sẽ bị loại
```

---

## 🔢 Status Code & Headers

```python
from fastapi import status

@app.post("/users", status_code=status.HTTP_201_CREATED)
def create_user(...): ...

# Custom response
from fastapi.responses import JSONResponse

@app.get("/custom")
def custom():
    return JSONResponse(
        content={"msg": "ok"},
        status_code=200,
        headers={"X-Custom": "value"},
    )
```

---

## ⚠️ HTTPException

```python
from fastapi import HTTPException

@app.get("/users/{uid}")
def get_user(uid: int):
    user = db.find(uid)
    if not user:
        raise HTTPException(
            status_code=404,
            detail=f"User {uid} không tồn tại",
        )
    return user
```

---

## 💉 Dependency Injection

```python
from fastapi import Depends

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

@app.get("/users")
def list_users(db = Depends(get_db)):
    return db.query(User).all()
```

### Auth dependency

```python
from fastapi.security import OAuth2PasswordBearer

oauth2 = OAuth2PasswordBearer(tokenUrl="/login")

def get_current_user(token: str = Depends(oauth2)):
    user = decode_token(token)
    if not user:
        raise HTTPException(401)
    return user

@app.get("/me")
def me(user = Depends(get_current_user)):
    return user
```

---

## ⚡ Async endpoint

```python
@app.get("/items")
async def list_items():
    items = await fetch_from_db()       # async query
    return items
```

→ Chi tiết: [[Async và Await]]

---

## 🗂️ Cấu trúc dự án

```
my_app/
├── app/
│   ├── __init__.py
│   ├── main.py            # FastAPI app
│   ├── config.py
│   ├── database.py
│   ├── models/
│   │   └── user.py
│   ├── schemas/
│   │   └── user.py
│   ├── routers/
│   │   ├── users.py
│   │   └── items.py
│   ├── services/
│   └── deps.py            # dependencies
├── tests/
├── requirements.txt
└── .env
```

### Router

```python
# routers/users.py
from fastapi import APIRouter

router = APIRouter(prefix="/users", tags=["users"])

@router.get("/")
def list_users(): ...

@router.post("/")
def create_user(user: UserCreate): ...
```

```python
# main.py
from app.routers import users, items

app.include_router(users.router)
app.include_router(items.router)
```

---

## 🗄️ Database (SQLAlchemy)

```bash
pip install sqlalchemy
```

```python
# database.py
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, declarative_base

engine = create_engine("sqlite:///./app.db")
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

# models/user.py
from sqlalchemy import Column, Integer, String

class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True)
    name = Column(String)
    email = Column(String, unique=True)
```

---

## 🌍 CORS

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## 🧪 Testing

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_root():
    r = client.get("/")
    assert r.status_code == 200
    assert r.json() == {"message": "Hello, FastAPI"}

def test_create_user():
    r = client.post("/users", json={"name": "Nhân", "email": "a@b.com", "age": 25})
    assert r.status_code == 201
```

---

## 📂 Static files & Templates

```python
from fastapi.staticfiles import StaticFiles
from fastapi.templating import Jinja2Templates
from fastapi import Request

app.mount("/static", StaticFiles(directory="static"), name="static")
templates = Jinja2Templates(directory="templates")

@app.get("/page")
def page(request: Request):
    return templates.TemplateResponse("page.html", {"request": request})
```

---

## 🔥 Background tasks

```python
from fastapi import BackgroundTasks

def send_email(to: str, msg: str):
    # logic gửi email
    pass

@app.post("/notify")
def notify(to: str, bg: BackgroundTasks):
    bg.add_task(send_email, to, "Hello")
    return {"status": "queued"}
```

---

## 🚀 Deploy

```bash
# Production server
pip install gunicorn

gunicorn app.main:app -w 4 -k uvicorn.workers.UvicornWorker
```

```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 💪 Bài tập

1. CRUD API quản lý todo list.
2. Auth JWT đầy đủ login/register/protected route.
3. Upload ảnh + lưu metadata.
4. Pagination + filter cho list endpoint.
5. WebSocket chat đơn giản.

---

## 🔗 Liên kết

- [[Async và Await]]
- [[Type Hints]]
- [[Dataclass]]
- [[Django cơ bản]]

#python #fastapi #web
