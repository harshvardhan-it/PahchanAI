# PahchanAI

PahchanAI is a face-recognition and identity-matching platform for CCTV/live matching and missing-person re-identification. It combines a React frontend, an Express/MongoDB backend, Python FaceNet/FAISS services, and a Central Intelligence System (CIS) for distributed embedding circulation and alerts.

> **Biometric data caution:** face images and embeddings are sensitive biometric data. Use them only with informed consent, a lawful basis, and appropriate security/retention controls. This repository is a prototype/learning project; do not use it for production identity verification without a privacy/security review.

**Live frontend:** https://pahchan-ai.vercel.app

> The live frontend is deployed; the Python AI/CIS services are included as local/embedding services unless separately deployed. This is a prototype, not a production identity-verification system.

---

## What it does

- Detect faces in images/video and generate FaceNet embeddings.
- Search for similar faces with FAISS / MongoDB vector lookups.
- Manage suspects, alerts, and match review in a React/Express app.
- Coordinate distributed camera nodes with the CIS: publish embeddings over Redis Pub/Sub, receive match events, and persist alerts.
- Provide an optional CCTV live-matching loop with email alerts (module-specific).

## Architecture

```text
React Frontend (Vite)
        |
        v
Express Backend (Mongoose, JWT, Cloudinary)
        |
        +--> ai-service / FaceIdentifier (FastAPI, FaceNet, FAISS, MongoDB Atlas)
        |
        +--> cis (FastAPI, Redis Pub/Sub, PostgreSQL) --> edge nodes / node_simulator
```

The `cis` service is the distributed coordination layer: it accepts embeddings, publishes them over Redis, subscribes to match responses, and records alerts. The `FaceIdentifier`/`ai-service` modules are the face detection/embedding/matching services. See [cis/README.md](cis/README.md) and [FaceIdentifier/README.md](FaceIdentifier/README.md) for their detailed setups.

## Repository Structure

```text
PahchanAI/
├── Frontend/          React 19 + Vite + Tailwind CSS
├── Backend/           Express 5 + Mongoose + JWT + Cloudinary
├── ai-service/        FastAPI FaceNet/FAISS face recognition
├── FaceIdentifier/    CCTV face recognition + email alerts
├── cis/               FastAPI CIS: Redis Pub/Sub, PostgreSQL, alerts/circulation
├── package.json       Root manifest
└── README.md
```

- `Frontend/` — the React UI (routing, uploads, suspect/alert views).
- `Backend/` — the Express API: users, suspects, alerts, embedding routes, JWT auth, Cloudinary uploads.
- `ai-service/` — FastAPI face recognition: register a person, generate embeddings, list/delete persons, live CCTV matching.
- `FaceIdentifier/` — a related CCTV face-recognition service with MongoDB Atlas and email alerts.
- `cis/` — the Central Intelligence System: distributed embedding circulation, match handling, alerts, and a node simulator.

## Running locally

Each module has its own dependencies and `.env`/`.env.example` files. Start with the module READMEs for the exact variables.

### Frontend
```bash
cd Frontend
npm install
npm run dev
```
Build: `npm run build`.

### Backend
```bash
cd Backend
npm install
npm run start        # or: npm run server (nodemon)
```
Set the environment variables used by `Backend/Server.js` (MongoDB URI, JWT secret, Cloudinary credentials, etc.) in a local `.env`.

### AI service
```bash
cd ai-service
python -m venv .venv
.\.venv\Scripts\activate      # Windows
# source .venv/bin/activate   # macOS/Linux
pip install -r requirements.txt
uvicorn api:app --reload
```
The `FaceIdentifier` module has a similar setup; see [FaceIdentifier/README.md](FaceIdentifier/README.md).

### CIS
```bash
cd cis
python -m venv .venv
.\.venv\Scripts\activate      # Windows
# source .venv/bin/activate   # macOS/Linux
pip install -r requirements.txt
cp .env.example .env
python run.py
```
The CIS requires Redis and PostgreSQL; see [cis/README.md](cis/README.md) for the full quick start, node simulator, and API reference.

## Features

- **Face detection + embeddings:** FaceNet embeddings for registration and matching.
- **Similarity search:** FAISS / MongoDB vector lookups for candidate faces.
- **Suspect/alert workflow:** create/manage suspects, alerts, and match review.
- **Auth/uploads:** JWT-protected API routes and Cloudinary-backed uploads.
- **CIS circulation:** publish embeddings to Redis, subscribe to match events, persist alerts.
- **Live CCTV matching:** optional live camera loop with email notifications (module-specific).
- **Node simulator:** `cis/simulator.py` for local distributed-node testing.

## Status & Limitations

- This is a prototype/learning monorepo; the live frontend is deployed, but the AI/CIS services are not all necessarily running in production.
- The modules have different embedding dimensions and storage choices (FAISS in-memory/MongoDB, PostgreSQL, MongoDB Atlas); see the module READMEs.
- Face data is sensitive biometric data; follow privacy, consent, retention, and legal requirements.
- The repository includes sample/temporary files (`FaceIdentifier/temp_frame.jpg`, etc.); do not treat them as production data.
- No top-level LICENSE file is present. The `Backend/package.json` declares ISC; add a license before commercial use.

## Documentation

- [CIS README](cis/README.md)
- [FaceIdentifier README](FaceIdentifier/README.md)

## Author

**Harshvardhan Dubey** — [GitHub](https://github.com/harshvardhan-it) · [LinkedIn](https://www.linkedin.com/in/harshdubey-it/)