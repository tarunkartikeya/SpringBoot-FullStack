# SpringBoot-FullStack

![Java](https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.6-6DB33F?logo=springboot&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.135-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-JPA-4169E1?logo=postgresql&logoColor=white)

SpringBoot-FullStack is the earliest ancestor repository in the MicroTaskHub (`mth`) lineage. It pairs a Spring Boot 4.0.6 authentication and dynamic menu skeleton (`backend/coreservices`), a React 19 login/shell UI (`frontend`), and a separate FastAPI Python gateway experiment (`backend/gateway`).

> **Relationship to other repos:** For the most feature-complete iteration in this lineage, see [MicroTaskHub-PostgreSQL](https://github.com/tarunkartikeya/MicroTaskHub-PostgreSQL).

---

## Key Features

- **Spring Boot Core Service (`backend/coreservices`, port `8000`):** `POST /authservice/signup`, `POST /authservice/signin` (returns 24h HS-signed JWT), `GET /authservice/uinfo` (validates `Token` header and returns user info + role-mapped menus), and `GET /authservice/test`.
- **FastAPI Gateway Experiment (`backend/gateway`, port `8000`):** Thin HTTPX proxy forwarding `/authservice/{signup,signin,uinfo}` to `http://localhost:8001/user/*` *(note port/path mismatch below)*.
- **React 19 Shell (`frontend`):** Login/signup form saving JWT to `localStorage.token` and a sidebar menu shell in `Home.jsx`.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Core Backend | Java 25, Spring Boot 4.0.6 (`war`), Spring WebMVC, Spring Data JPA, PostgreSQL, `jjwt` 0.13.0, `springdoc-openapi` 3.0.2 |
| Gateway | Python 3, FastAPI 0.135, Uvicorn 0.44, `httpx` 0.28, Pydantic 2.12 |
| Frontend | React 19.2, React Router DOM 7.14, Vite 8.0, ESLint 9.39 |

*Unused declared dependencies: `spring-boot-starter-mail` (Java) and `python-dotenv` (Python).*

---

## System Architecture

```mermaid
flowchart LR
    UI["React 19 Shell (:5173)"]
    SB["Spring Boot coreservices (:8000 /authservice/*)"]
    GW["FastAPI Gateway (:8000* -> expects :8001/user/*)"]
    DB[("PostgreSQL (sec913mth)")]

    UI -->|Token header| SB
    SB -->|Spring Data JPA| DB
    GW -.->|Miswired port & route prefix| SB
```

*\*Both `coreservices` and `backend/gateway` default to port `8000`.*

---

## Project Structure

```text
SpringBoot-FullStack/
├── backend/
│   ├── coreservices/          # Spring Boot 4.0.6 auth & menu service
│   └── gateway/               # FastAPI HTTPX proxy experiment
├── frontend/                  # React 19 + Vite 8 login/sidebar shell
└── README.md
```

---

## Prerequisites

- **JDK 25+**, **PostgreSQL** (`sec913mth`), **Node.js 18+** / `npm`, **Python 3** (if running gateway)

---

## Installation and Setup

```bash
git clone https://github.com/tarunkartikeya/SpringBoot-FullStack.git
cd SpringBoot-FullStack
```

1. Update PostgreSQL credentials locally in `backend/coreservices/src/main/resources/application.properties` and seed roles/menus from `backend/coreservices/Readme.txt`.
2. Start Spring Boot (`http://localhost:8000`):

```bash
cd backend/coreservices
.\mvnw.cmd spring-boot:run   # Windows (./mvnw on Linux/macOS)
```

3. Start React frontend (`http://localhost:5173`):

```bash
cd frontend
npm install
npm run dev
```

*(Note: `backend/gateway/run.py` also binds port `8000` and forwards to `localhost:8001/user/*`, which does not match this bundled backend. Not executed during this audit.)*

---

## Environment Variables

No environment variables are currently read by code.

---

## Testing and Validation

- Only the default empty `CoreservicesApplicationTests.contextLoads()` test exists. No runtime tests were executed during this audit.

---

## Known Security Issues and Limitations

1. **Gateway misconfiguration:** Port `8000` collides with Spring Boot, and upstream routes target `http://localhost:8001/user/*` (intended for the separate `SpringBoot-Backend` sibling, which itself lacks `/user/uinfo` and fails compilation).
2. **Placeholder workspace UI:** `frontend/src/components/Home.jsx` renders a literal `"Content"` placeholder; no task or role-management UI exists.
3. **Hardcoded secrets & plaintext passwords:** Hardcoded PostgreSQL credentials (`application.properties`), hardcoded JWT signing key (`JwtService.java`), plaintext password comparison (`UsersService.java`, `UsersRepository.java`), and wildcard CORS (`*`).
4. **Entity & hygiene issues:** `Rolesmapping` lacks `@IdClass`. Compiled artifacts (`backend/coreservices/bin/` and Python `__pycache__/*.pyc`) are committed to git.

---

## Future Improvements

- Align gateway port and upstream routes (or remove the unused gateway in favor of a Vite/Nginx reverse proxy).
- Add Spring Security, BCrypt hashing, environment-based secrets, and `@IdClass` on `Rolesmapping`.
- Remove tracked `bin/` and `__pycache__/` artifacts and add tests.

---

## Contributors

- **Bhavana Tarun Bala Anjani Kartikeya** (`tarunkartikeya` / `klu-2500030890`) — sole contributor in git history (1 commit).

---

## License

No `LICENSE` file is currently present in this repository. All rights reserved by the author until a license is added.
