# Backend Architecture Summary — AI-Powered Mock Interview System

> *For use in research paper documentation*

---

## 1. System Overview

The backend of the AI-powered mock interview system follows a **distributed microservice architecture** composed of five independently deployable services. The system facilitates real-time, voice-driven AI interviews with adaptive difficulty, behavioral analysis, and comprehensive evaluation — all operating with sub-200ms first-word latency through persistent WebSocket and gRPC connections.

---

## 2. Technology Stack

| Layer | Technology | Version / Details |
|-------|-----------|-------------------|
| **Language (Backend Services)** | Java | JDK 21 |
| **Language (Audio & Analysis)** | Python | 3.11+ |
| **Backend Framework** | Spring Boot | 4.0.6 |
| **Frontend Framework** | Next.js (React) | 16.2.4 (Turbopack) |
| **Database** | PostgreSQL | Relational DB for users, reports, sessions |
| **ORM** | Spring Data JPA / Hibernate | Auto DDL with `spring-boot-starter-data-jpa` |
| **LLM Model** | GPT-OSS 120B | Open-source 120B parameter model |
| **LLM Inference Platform** | Groq | Cloud inference via OpenAI-compatible API (`api.groq.com/openai`) |
| **LLM Integration** | Spring AI | OpenAI ChatClient adapter pointed at Groq endpoint |
| **Speech-to-Text (STT)** | Deepgram | Persistent WebSocket (`wss://api.deepgram.com/v2/listen`), real-time streaming |
| **Text-to-Speech (TTS)** | Deepgram | Persistent WebSocket (`wss://api.deepgram.com/v1/speak`), real-time synthesis |
| **Inter-Service Communication** | gRPC | Bidirectional streaming, Protocol Buffers (gRPC 1.77.1, Spring gRPC 1.0.3) |
| **REST Framework (Python)** | FastAPI | Async ASGI with Uvicorn |
| **WebSocket Protocol** | Native WebSocket | For audio streaming (browser ↔ audio-bridge) and video analysis |
| **Behavioral Analysis** | Google MediaPipe | Face Landmarker, Pose Landmarker, Hand Landmarker (FP16 models) |
| **Authentication** | JWT (JSON Web Tokens) | JJWT 0.13.0 with Spring Security |
| **Password Hashing** | BCrypt | Via Spring Security's `BCryptPasswordEncoder` |
| **PDF Generation** | OpenPDF | LibrePDF 2.0.3 (server-side report rendering) |
| **Build Tool** | Apache Maven | Multi-module project |
| **Serialization** | Jackson (JSON), Protocol Buffers (gRPC) | — |

---

## 3. Microservice Architecture

The system is decomposed into five services, each with a single responsibility:

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT BROWSER                           │
│   Next.js Frontend (React 19, Turbopack)  — Port 3000          │
└──────────┬──────────────┬──────────────────┬────────────────────┘
           │ WebSocket     │ WebSocket         │ REST (JWT)
           │ (Audio PCM)   │ (Video Frames)    │
           ▼               ▼                   ▼
┌──────────────────┐ ┌──────────────────┐ ┌──────────────────────┐
│ backend-audio-   │ │ analysis-bridge  │ │  user-service        │
│ python           │ │ (Python/FastAPI) │ │  (Spring Boot 4.0.6) │
│ (FastAPI) :8000  │ │ :8001            │ │  :8082               │
│                  │ │                  │ │                      │
│ • Deepgram STT   │ │ • MediaPipe Face │ │ • JWT Authentication │
│   (persistent    │ │ • MediaPipe Pose │ │ • User CRUD          │
│    WebSocket)    │ │ • MediaPipe Hand │ │ • Report Persistence │
│ • Deepgram TTS   │ │ • Blink/Gaze     │ │ • Dashboard Stats    │
│   (persistent    │ │   Detection      │ │ • PDF Generation     │
│    WebSocket)    │ │ • Coaching Tips  │ │                      │
│ • Session Timer  │ │                  │ │ PostgreSQL Database  │
└────────┬─────────┘ └────────┬─────────┘ └──────────────────────┘
         │ gRPC (bidi)         │ REST POST
         │ :9090               │
         ▼                     ▼
┌─────────────────────────────────────────────┐
│         backend-llm-module                  │
│         (Spring Boot 4.0.6)                 │
│         HTTP :8080  |  gRPC :9090           │
│                                             │
│  • Interview gRPC Service (bidi streaming)  │
│  • Guidance gRPC Service (bidi streaming)   │
│  • GroqClientService (Spring AI ChatClient) │
│  • ATS Resume Checker                       │
│  • Body Language Data Ingestion             │
│  • Session Management (in-memory)           │
│                                             │
│  LLM: GPT-OSS 120B via Groq Inference      │
└─────────────────────────────────────────────┘
```

### 3.1 user-service (Java/Spring Boot — Port 8082)

**Responsibility:** User lifecycle management, authentication, data persistence, and report storage.

- **Authentication:** Stateless JWT-based auth with BCrypt password hashing. Issues access tokens on login; all protected endpoints validate the Bearer token via a Spring Security filter chain.
- **Database:** PostgreSQL with Spring Data JPA. Entities include `User`, `InterviewReport`, and `PasswordResetToken` with auto-DDL schema generation.
- **Report Persistence:** Stores structured evaluation reports received from the LLM module, including overall scores, strengths, weaknesses, question-level analysis, and 7-day study plans.
- **PDF Generation:** Server-side PDF rendering using OpenPDF (LibrePDF), producing downloadable interview evaluation reports.
- **Key Endpoints:**
  - `POST /api/auth/register` — User registration
  - `POST /api/auth/login` — JWT token issuance
  - `GET /api/users/me` — Authenticated user profile
  - `POST /api/reports` — Save evaluation report
  - `GET /api/reports` — Retrieve user's report history
  - `GET /api/reports/{id}/pdf` — Download PDF report

### 3.2 backend-llm-module (Java/Spring Boot — Port 8080/9090)

**Responsibility:** LLM-powered interview orchestration, real-time question generation, answer evaluation, and ATS resume analysis.

- **LLM Integration:** Uses Spring AI's `ChatClient` with the OpenAI adapter, configured to route requests to the Groq inference platform (`api.groq.com/openai`). The model used is **GPT-OSS 120B** — a 120-billion parameter open-source model — with temperature 0.5 and max token output of 300 per response.
- **gRPC Streaming:** Exposes bidirectional streaming RPCs via Protocol Buffers (gRPC 1.77.1, Spring gRPC 1.0.3):
  - `InterviewService.ChatStream` — Real-time conversational interview loop
  - `InterviewService.GetEvaluation` — Final comprehensive evaluation generation
  - `GuidanceService.GuidanceStream` — AI tutoring/guidance mode
- **Session Management:** Maintains in-memory interview sessions (`ConcurrentHashMap`) with conversation history, body language data, and synchronization primitives (`CountDownLatch`) for cross-service data aggregation.
- **Body Language Ingestion:** REST endpoint receives behavioral analysis summaries from the analysis-bridge and injects them into the LLM evaluation prompt for evidence-based assessments.
- **ATS Service:** Resume analysis endpoint that accepts PDF text + job parameters and returns an ATS compatibility score with improvement suggestions.
- **Evaluation Pipeline:** Constructs structured prompts incorporating the full interview transcript, behavioral metrics, and scoring rubrics. The LLM outputs a deterministic JSON schema containing weighted scores across technical accuracy, communication, and problem-solving dimensions.

### 3.3 backend-audio-python (Python/FastAPI — Port 8000)

**Responsibility:** Real-time audio pipeline — bridging browser microphone input to STT and LLM responses back to TTS.

- **Persistent Connections:** Maintains long-lived WebSocket connections to Deepgram's STT and TTS APIs via a singleton `DeepgramManager`. Unlike per-request architectures, connections are established at application startup and reused across sessions, eliminating handshake latency.
- **STT Pipeline:** Receives 16kHz linear PCM audio from the browser via WebSocket (`/ws/audio-bridge`), forwards to Deepgram STT in real-time, and relays transcription results to the LLM module over gRPC.
- **TTS Pipeline:** Receives AI-generated text from the gRPC response stream, sends to Deepgram TTS for synthesis, and streams the resulting audio bytes back to the browser. Uses a generation-tracking mechanism to prevent stale audio from previous sessions from bleeding into new ones.
- **AudioWorklet Integration:** The browser uses an `AudioWorklet` processor with a 300ms grace period buffer to ensure smooth, glitch-free playback of synthesized speech.
- **Timer Service:** WebSocket endpoint (`/ws/timer`) providing synchronized countdown for interview duration management.

### 3.4 analysis-bridge (Python/FastAPI — Port 8001)

**Responsibility:** Real-time behavioral analysis of the candidate via webcam video during interviews.

- **Video Pipeline:** Receives JPEG frames from the browser over WebSocket (`/ws/analysis`), decodes them using OpenCV, and processes through multiple MediaPipe models in parallel.
- **MediaPipe Models Used:**
  - **Face Landmarker** (FP16) — 478-point facial mesh for blink detection, gaze tracking, and head pose estimation (pitch, yaw, roll).
  - **Pose Landmarker Lite** (FP16) — Upper-body posture analysis (shoulder alignment, slouch detection).
  - **Hand Landmarker** (FP16) — Hand gesture and fidgeting detection.
- **Metrics Computed:**
  - Blink rate (blinks per minute)
  - Eye contact percentage (gaze direction analysis)
  - Posture score (shoulder symmetry, forward lean)
  - Hand activity level (gesture frequency, fidgeting intensity)
  - Head pose stability (yaw/pitch variance)
- **Output:** At session end, sends a structured body-language summary to the LLM module via REST (`POST /api/session/{id}/body-language`), which is incorporated into the final evaluation prompt.

### 3.5 ai-interviewer (Next.js Frontend — Port 3000)

**Responsibility:** Client-side user interface for the entire interview lifecycle.

- **Framework:** Next.js 16.2.4 with Turbopack, React 19, App Router.
- **Audio Capture:** `AudioWorklet`-based microphone capture at 16kHz, streamed over WebSocket to the audio bridge.
- **Video Capture:** `getUserMedia` webcam feed, with JPEG frames sent to the analysis bridge over WebSocket.
- **Code Editor:** Monaco Editor integration for live code submission during technical interviews.
- **Key Pages:** Landing, Login/Register (OTP verification), Dashboard (activity heatmap, stats), Interview Setup (domain/mode selection), Live Interview (voice + webcam + code), Evaluation Report (scores, study plan, PDF download), Profile Management, ATS Resume Checker.

---

## 4. Inter-Service Communication

| Path | Protocol | Purpose |
|------|----------|---------|
| Browser → audio-bridge | WebSocket (binary PCM) | Real-time microphone audio streaming |
| Browser → analysis-bridge | WebSocket (JPEG frames) | Real-time webcam video streaming |
| Browser → user-service | REST/HTTP (JSON) | Auth, reports, dashboard data |
| audio-bridge → llm-module | gRPC (bidirectional streaming) | Transcribed speech → LLM → AI response text |
| analysis-bridge → llm-module | REST/HTTP (JSON) | Body-language summary at session end |
| llm-module → Groq API | HTTPS (OpenAI-compatible) | LLM inference (GPT-OSS 120B) |
| audio-bridge → Deepgram STT | WebSocket (persistent) | Real-time speech-to-text |
| audio-bridge → Deepgram TTS | WebSocket (persistent) | Real-time text-to-speech synthesis |

---

## 5. Database Schema (PostgreSQL)

The system uses **PostgreSQL** as the primary relational database, accessed via Spring Data JPA with Hibernate ORM. Key entities:

- **User** — `id`, `fullName`, `email`, `password` (BCrypt hashed), `createdAt`
- **InterviewReport** — `id`, `userId` (FK), `overallScore`, `hireRecommendation`, `questionAnalysis` (JSON), `strengths` (JSON), `areasForImprovement` (JSON), `studyPlan` (JSON), `domain`, `subtopic`, `difficulty`, `timeMinutes`, `candidateName`, `createdAt`
- **PasswordResetToken** — `id`, `userId` (FK), `token`, `expiresAt`

Schema is auto-generated via `spring.jpa.hibernate.ddl-auto=update`.

---

## 6. LLM Configuration

| Parameter | Value |
|-----------|-------|
| **Model** | `openai/gpt-oss-120b` (GPT-OSS 120B) |
| **Inference Platform** | Groq Cloud (`api.groq.com/openai`) |
| **API Compatibility** | OpenAI-compatible REST API |
| **Temperature** | 0.5 |
| **Max Output Tokens** | 300 (per response during interview), extended for evaluation |
| **Integration** | Spring AI `ChatClient` with OpenAI adapter |

The GPT-OSS 120B model is a 120-billion parameter open-source large language model, served via Groq's inference infrastructure which utilizes custom LPU (Language Processing Unit) hardware for ultra-low latency inference. The system leverages Groq's OpenAI-compatible API, allowing seamless integration through Spring AI's existing OpenAI client by simply pointing the base URL to `api.groq.com/openai`.

---

## 7. Key Architectural Decisions

1. **Persistent WebSocket Connections (Deepgram):** Rather than opening a new STT/TTS connection per interview, the system maintains always-on WebSocket connections via a singleton `DeepgramManager`. This eliminates 200–500ms handshake overhead per session and ensures sub-200ms first-word latency.

2. **gRPC Bidirectional Streaming:** Interview conversations use gRPC bidi streaming instead of REST polling. This enables true real-time, full-duplex communication between the audio bridge and LLM module without HTTP overhead per message.

3. **Generation Tracking:** Each interview session is assigned a monotonically increasing generation counter. When sessions end or are aborted, the counter increments, causing any in-flight audio from Deepgram belonging to the previous generation to be silently discarded — preventing audio spillover.

4. **Microservice Decomposition:** Services are separated by concern (auth/persistence, LLM, audio, video analysis) enabling independent scaling. The audio and analysis bridges are Python-based to leverage the Python ML ecosystem (MediaPipe, Deepgram SDK), while core business logic runs on Spring Boot for type safety and enterprise-grade reliability.

5. **PostgreSQL for Persistence:** Chosen for relational integrity (user → reports, foreign keys), ACID compliance, JSON column support (for flexible report/question analysis storage), and mature Spring Data JPA integration.

6. **Groq for Inference:** The Groq platform was selected for its LPU-based hardware acceleration, which delivers significantly lower inference latency compared to GPU-based alternatives — critical for real-time conversational AI interviews where response delay directly impacts user experience.

---

## 8. Port Configuration

| Service | HTTP Port | gRPC Port | WebSocket Endpoints |
|---------|-----------|-----------|-------------------|
| ai-interviewer (Frontend) | 3000 | — | — |
| backend-audio-python | 8000 | — | `/ws/audio-bridge`, `/ws/guidance-bridge`, `/ws/timer` |
| analysis-bridge | 8001 | — | `/ws/analysis` |
| backend-llm-module | 8080 | 9090 | — |
| user-service | 8082 | — | — |
| PostgreSQL | 5432 | — | — |
