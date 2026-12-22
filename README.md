<div align="center">

# 👾 Code Learning Platform

**Platformă web de învățare a programării, cu autograder, sandbox Docker și teste generate cu AI.**

Profesorul creează cursuri, teme și teste legate de concepte. Studentul scrie cod Python în
browser, îl trimite, primește verdictul pe fiecare test în câteva secunde și află **pe ce
concepte greșește** și **ce pagini din curs să recitească**.

[![CI](https://github.com/Cataflon/Code-Learning-Platform/actions/workflows/ci.yml/badge.svg)](https://github.com/Cataflon/Code-Learning-Platform/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-sandbox-2496ED?logo=docker&logoColor=white)

<img src="docs/machete/03-student-assignment.png" alt="Pagina unei teme: editorul de cod și verdictul pe fiecare test" width="850">

</div>

---

## Cuprins

- [Funcționalități](#funcționalități)
- [Capturi de ecran](#capturi-de-ecran)
- [Tehnologii](#tehnologii)
- [Arhitectură](#arhitectură)
- [Pornire rapidă](#pornire-rapidă)
- [Teste generate cu AI (opțional)](#teste-generate-cu-ai-opțional)
- [Configurare](#configurare)
- [Teste și CI](#teste-și-ci)
- [Structura proiectului](#structura-proiectului)
- [Securitate](#securitate)
- [Limite cunoscute](#limite-cunoscute)
- [Documentație](#documentație)
- [Licență](#licență)

## Funcționalități

### 🎓 Student
- se înscrie la un curs cu un **cod de înscriere** primit de la profesor;
- scrie codul direct în browser, în editorul **Monaco** (același ca în VS Code);
- trimite soluția și vede testele colorându-se pe măsură ce rulează, cu scor, timp și conceptul
  verificat de fiecare test (testele ascunse nu își arată datele);
- vede istoricul încercărilor și câte i-au mai rămas;
- are un **dashboard** cu temele ordonate după termen, scoruri și activitate;
- primește raportul **„Where you go wrong”**: fiecare concept are un procent și un nivel
  (*review*, *in progress*, *mastered*);
- citește materialele cursului în secțiunea **Learn** (PDF/PPTX direct în pagină);
- după un test picat primește un popup cu **materialul și pagina exactă** de recitit.

### 👩‍🏫 Profesor
- creează cursuri (contul de profesor cere un **cod de invitație**) și regenerează codul de înscriere;
- creează teme cu teste, ponderi, teste ascunse, indicii și etichete de concept;
- încarcă materiale PDF/PPTX și le leagă de teme și de teste, la nivel de pagină;
- vede trimiterile clasei, rata de trecere pe test, distribuția scorurilor și raportul pe
  concepte al clasei;
- poate **genera testele unei teme cu AI**; testele rămân ciorne până le aprobă.

### 🛠️ Admin tehnic
- vede toate conturile, schimbă roluri, dezactivează conturi și dă parole temporare;
- generează codurile de invitație pentru profesori.

## Capturi de ecran

| Dashboard student | Raport pe concepte |
| --- | --- |
| ![Dashboard student](docs/machete/02-student-dashboard.png) | ![Raport pe concepte](docs/machete/05-student-concept-report.png) |
| **Recomandări după un test picat** | **Learn: materialele cursului** |
| ![Popup cu materiale](docs/machete/04-student-assignment-materials-popup.png) | ![Learn](docs/machete/06-student-learn.png) |
| **Editorul de teme (profesor)** | **Trimiterile clasei (profesor)** |
| ![Editor de teme](docs/machete/12-teacher-assignment-editor.png) | ![Trimiteri](docs/machete/14-teacher-submissions.png) |

<details>
<summary>Mai multe capturi</summary>

| | |
| --- | --- |
| ![Login](docs/machete/01-login.png) | ![Cursurile din Learn](docs/machete/07-student-learn-course.png) |
| ![Cititorul de materiale](docs/machete/08-student-material-viewer.png) | ![Profil](docs/machete/09-profile.png) |
| ![Cursul (profesor)](docs/machete/10-teacher-course.png) | ![Materiale (profesor)](docs/machete/11-teacher-materials.png) |
| ![Legarea materialelor de teste](docs/machete/13-teacher-link-materials-to-tests.png) | |

</details>

## Tehnologii

| Zonă | Tehnologii |
| --- | --- |
| **Backend** | Python 3.12, FastAPI, SQLAlchemy 2, Alembic, Pydantic, JWT (PyJWT), Argon2 |
| **Bază de date** | PostgreSQL 16 |
| **Execuția codului** | Docker SDK: un container de unică folosință pe fiecare test |
| **Frontend** | React 19, Vite, React Router, TanStack Query, Tailwind CSS, Monaco Editor, react-pdf, Recharts |
| **Materiale** | pypdf, LibreOffice (conversia PPTX → PDF) |
| **AI (opțional)** | Gemini (implicit), NVIDIA API catalog sau Claude, printr-o interfață comună `LLMClient` |
| **Calitate** | pytest, Vitest + Testing Library, Ruff, ESLint, GitHub Actions |

## Arhitectură

```text
browser (React + Vite, tema 8-bit)
   │  /api/v1  (JSON, JWT)
FastAPI ── servicii ── SQLAlchemy ── PostgreSQL
   │
   ├─ Runner ── DockerRunner: un container de unică folosință pe test
   │             (fără rețea, rădăcină read-only, limite de timp, memorie, CPU și procese)
   ├─ FileStore + LibreOffice: materialele PDF/PPTX din uploads/
   └─ LLMClient: Gemini / NVIDIA / Claude, doar pentru generarea testelor (opțional)
```

**Cum se evaluează o trimitere:** API-ul salvează trimiterea și răspunde imediat cu `202`.
Un job din fundal rulează fiecare test într-un container nou, compară ieșirea cu cea așteptată și
calculează scorul ponderat. Între timp, pagina face polling și colorează testele pe măsură ce se
termină (`queued → running → done / error`).

Punctele de extindere (`Runner`, `LLMClient`, `FileStore`) sunt interfețe, deci implementările se
pot înlocui: de exemplu, testele folosesc un `FakeLLMClient` și nu ating niciodată rețeaua.

Diagramele UML (use case, componente, clase, ER, secvențe și stări) sunt în
[docs/uml/](docs/uml/README.md).

## Pornire rapidă

### Varianta 1: demo într-o singură comandă

Ai nevoie doar de **Docker Desktop**. Totul rulează în containere, cu datele demo încărcate:

```bash
docker compose --profile demo up --build     # prima dată durează câteva minute
```

Aplicația pornește pe **http://localhost:8080**.

> [!WARNING]
> În profilul `demo`, backend-ul pornește containerele sandbox prin socket-ul Docker al gazdei
> (`/var/run/docker.sock`). Accesul la acest socket echivalează cu drepturi de administrator pe
> calculator. Folosește profilul **doar pe calculatorul tău**, niciodată pe un server accesibil
> altora. În modul de dezvoltare, backend-ul rulează pe gazdă și problema nu apare.

### Varianta 2: mediu de dezvoltare

Ai nevoie de **Docker Desktop**, **Python 3.12+** și **Node 22**. Baza de date rulează în Docker,
iar backend-ul și frontend-ul pe calculatorul tău.

```bash
# 1. PostgreSQL pe localhost:5433 și imaginea în care rulează codul studenților
docker compose up -d db
docker build -t autograder-python sandbox

# 2. Backend
cd backend
cp ../.env.example .env                       # apoi schimbă JWT_SECRET
python -m venv .venv
source .venv/bin/activate                     # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
alembic upgrade head                          # tabelele
python -m scripts.seed && python -m scripts.seed_demo   # datele demo
uvicorn app.main:app --reload                 # API: http://localhost:8000/docs
```

În alt terminal:

```bash
# 3. Frontend
cd frontend
npm install
npm run dev                                   # http://localhost:5173
```

### Conturi demo

Toate au parola `parola123`:

| Rol | Email |
| --- | --- |
| Profesor | `maria.ionescu@utcluj.ro` |
| Student | `andrei.pop@student.utcluj.ro`, `ana.recursion@student.utcluj.ro` și încă 8 în cursul demo |
| Admin | `admin@utcluj.ro` |

Pe o bază de date nouă, primul admin se creează din terminal:

```bash
cd backend
python -m app.cli create-admin admin@exemplu.ro "Nume Admin"   # cere parola
```

## Teste generate cu AI (opțional)

Profesorul scrie titlul și enunțul temei și apasă **„Generate tests with AI”**:

1. modelul scrie o soluție de referință și intrările testelor;
2. separat și în paralel, scrie o **a doua soluție independentă**;
3. ieșirile așteptate **nu vin de la model**: soluția rulează în sandbox pe fiecare intrare;
4. soluția trebuie să treacă exemplul din enunț, iar testele la care cele două soluții dau
   rezultate diferite sunt marcate *„solutions disagree”*;
5. testele generate rămân ciorne până când profesorul le aprobă.

Dacă profesorul își lipește propria soluție, modelul propune doar intrările.

Funcția apare doar dacă `backend/.env` conține o cheie. Implicit se folosește Gemini, cu o cheie
gratuită de pe [aistudio.google.com](https://aistudio.google.com) („Get API key”):

```bash
AI_PROVIDER=gemini
GEMINI_API_KEY=...              # nu se pune niciodată în git
```

Modelul implicit e `gemini-3.5-flash`; când furnizorul e aglomerat (503), se trece automat pe
`gemini-3.5-flash-lite` și `gemini-3.1-flash-lite`. Alternative: `AI_PROVIDER=nvidia` cu
`NVIDIA_API_KEY` sau `AI_PROVIDER=anthropic` cu `ANTHROPIC_API_KEY` (Claude).

## Configurare

Toate setările vin din variabile de mediu sau din `backend/.env`; niciun secret nu stă în cod.
Lista completă, cu explicații, este în [.env.example](.env.example).

| Variabilă | Rol |
| --- | --- |
| `DATABASE_URL` | conexiunea la PostgreSQL |
| `JWT_SECRET` | cheia de semnare a token-urilor (un șir lung și aleator) |
| `CORS_ORIGINS` | originile din care poate fi apelat API-ul |
| `RUNNER` | `docker` (sandbox) sau `subprocess` (doar pentru prototip, cu `ENV=dev`) |
| `SANDBOX_*`, `MAX_CONCURRENT_RUNS` | imaginea și limitele sandbox-ului |
| `RATE_LIMIT_*`, `MIN_SUBMISSION_INTERVAL_S` | limitele de cereri (login, trimiteri, încărcări) |
| `UPLOAD_DIR`, `MAX_UPLOAD_MB`, `SOFFICE_PATH` | materialele de curs și LibreOffice |
| `AI_PROVIDER`, `*_API_KEY`, `AI_MAX_JOBS_PER_HOUR` | generarea testelor cu AI |

Fiecare răspuns are antetul `X-Request-ID`, care apare și în fiecare linie de log a cererii.

**Materiale PPTX.** Pentru previzualizare e nevoie de
[LibreOffice](https://www.libreoffice.org/download/). Pe Windows se găsește singur în
`C:\Program Files\LibreOffice`; altfel se setează `SOFFICE_PATH`. Imaginea Docker a backend-ului
îl conține deja. Fără LibreOffice, PDF-urile merg normal, iar un PPTX e refuzat cu un mesaj clar.

## Teste și CI

```bash
# Backend: lint, formatare și teste (fără Docker: pytest -m "not docker")
cd backend && ruff check . && ruff format --check . && pytest

# Frontend: lint, teste și build
cd frontend && npm run lint && npm test && npm run build
```

[GitHub Actions](.github/workflows/ci.yml) rulează aceleași comenzi la fiecare push, cu
PostgreSQL ca serviciu, plus **testele adversariale ale sandbox-ului** (bucle infinite, fork bomb,
rețea, scriere pe disc, consum de memorie) și verificarea profilului `demo`.

`docs/api.md` se regenerează cu `python -m scripts.export_openapi`, iar diagrama ER cu
`python -m scripts.export_er`; un test cade dacă oricare dintre ele a rămas în urmă față de cod.

## Structura proiectului

```text
.
├── backend/
│   ├── app/
│   │   ├── api/v1/        # rutele REST (auth, cursuri, teme, trimiteri, materiale, AI, admin…)
│   │   ├── services/      # logica de business (scoring, rapoarte, recomandări…)
│   │   ├── models/        # modelele SQLAlchemy
│   │   ├── schemas/       # schemele Pydantic
│   │   ├── runner/        # DockerRunner / SubprocessRunner și compararea ieșirilor
│   │   ├── ai/            # LLMClient, prompturi, scheme pentru răspunsurile modelului
│   │   ├── storage/       # FileStore și conversia PPTX
│   │   └── core/          # configurare, securitate, logging, rate limiting
│   ├── alembic/           # migrațiile bazei de date
│   ├── scripts/           # seed, date demo, export OpenAPI și ER
│   └── tests/             # unit, servicii, API și testele sandbox-ului
├── frontend/
│   └── src/
│       ├── pages/         # paginile student, teacher/ și admin/
│       ├── components/    # componente reutilizabile (tema 8-bit)
│       ├── api/           # apelurile către backend
│       └── auth/          # contextul de autentificare și rutele protejate
├── sandbox/               # imaginea Docker în care rulează codul studenților
├── docs/                  # cerințe, decizii, API, securitate, UML, machete
└── docker-compose.yml     # baza de date + profilul demo
```

## Securitate

Codul studenților rulează într-un container de unică folosință pe fiecare test, cu:

- **fără rețea** și **rădăcină read-only** (doar un `/tmp` mic, în memorie);
- limite de **timp**, **memorie** (fără swap), **CPU** și **număr de procese**;
- utilizator neprivilegiat, **fără capabilități Linux** și cu `no-new-privileges`.

Parolele sunt hash-uite cu **Argon2**, autentificarea folosește **JWT**, iar login-ul, trimiterile
și încărcările au limite de cereri. Lista completă de verificări este în
[docs/securitate.md](docs/securitate.md).

## Limite cunoscute

- Se acceptă doar Python 3.12, cu biblioteca standard.
- Un singur proces de backend: trimiterile din fundal, semaforul sandbox-ului și limitele de
  cereri stau în memorie.
- Pe varianta gratuită, generarea cu AI depinde de cât de aglomerat e furnizorul.

## Documentație

| Document | Conținut |
| --- | --- |
| [docs/cerinte.md](docs/cerinte.md) | cerințele, ca user stories cu criterii de acceptare |
| [docs/decizii.md](docs/decizii.md) | deciziile de arhitectură și motivele lor |
| [docs/api.md](docs/api.md) | contractul API, generat din OpenAPI |
| [docs/securitate.md](docs/securitate.md) | lista de verificări de securitate |
| [docs/uml/](docs/uml/README.md) | diagramele UML |
| [docs/plan-de-dezvoltare.md](docs/plan-de-dezvoltare.md) | planul de dezvoltare pe pași |
| [docs/design-8bit/](docs/design-8bit/README.md) | sistemul vizual 8-bit și prototipul |

## Licență

Copyright (c) 2026 Frentiu Catalin. **All rights reserved.**

Proiect realizat în cadrul disciplinei Inginerie Software, Universitatea Tehnică din Cluj-Napoca
(UTCN). Codul este public doar pentru consultare; detalii în [LICENSE](LICENSE).
