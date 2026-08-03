# AI FABRIS — AI-Powered Fabric Inspection & Quality Assessment

> An intelligent mobile application for automated fabric defect detection using Computer Vision and Deep Learning.

[![Flutter](https://img.shields.io/badge/Mobile-Flutter-02569B?logo=flutter)](https://flutter.dev)
[![Node.js](https://img.shields.io/badge/Backend-Node.js-339933?logo=node.js)](https://nodejs.org)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql)](https://postgresql.org)
[![YOLOv8](https://img.shields.io/badge/AI-YOLOv8-FF6F00)](https://ultralytics.com)
[![Python](https://img.shields.io/badge/ML-Python-3776AB?logo=python)](https://python.org)

---

## Project Structure

```
handloom/
├── mobile/          # Flutter + Dart mobile application
├── backend/         # Node.js + TypeScript + Express REST API
├── ai-model/        # Python + YOLOv8 model training pipeline
├── documentation/   # Architecture docs, API contracts, diagrams
├── sample-data/     # Sample fabric images, labels, report templates
└── README.md        # This file
```

---

## Quick Start

### Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| Flutter SDK | ≥ 3.22.0 | Mobile app |
| Dart | ≥ 3.4.0 | Mobile app |
| Node.js | ≥ 20.x | Backend API |
| npm | ≥ 10.x | Backend deps |
| PostgreSQL | ≥ 15.x | Cloud database |
| Docker & Docker Compose | Latest | Local Postgres (optional) |
| Python | ≥ 3.10 | AI model training |
| pip | Latest | Python deps |

---

## 1 — Backend (Node.js + Express)

```bash
cd backend

# Install dependencies
npm install

# Set up environment
cp .env.example .env
# Edit .env with your database credentials

# Start PostgreSQL (optional — via Docker)
docker-compose up -d postgres

# Push Prisma schema to database
npx prisma db push

# Generate Prisma client
npx prisma generate

# Start development server
npm run dev
# Server starts at http://localhost:3000

# Health check
curl http://localhost:3000/health
```

---

## 2 — Mobile App (Flutter)

```bash
cd mobile

# Install Flutter dependencies
flutter pub get

# Generate Drift database code
dart run build_runner build --delete-conflicting-outputs

# Set up environment
cp .env.example .env
# Edit .env — set API_BASE_URL to your backend URL

# Run on connected device or emulator
flutter run

# For Android specifically
flutter run -d android

# For iOS specifically (requires macOS + Xcode)
flutter run -d ios
```

---

## 3 — AI Model Training (Python + YOLOv8)

```bash
cd ai-model

# Create virtual environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (macOS/Linux)
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Set up environment
cp .env.example .env

# Prepare dataset structure
python scripts/prepare_dataset.py

# Train model (after adding data)
python scripts/train.py

# Evaluate trained model
python scripts/evaluate.py

# Export to TFLite for mobile
python scripts/export_tflite.py
```

---

## 4 — Start All Services (Docker Compose)

From the **root** directory:

```bash
docker-compose up -d
```

This starts:
- PostgreSQL on port `5432`

---

## Environment Files

Each module has a `.env.example` file. Copy it to `.env` and fill in your values.

| Module | File |
|--------|------|
| Backend | `backend/.env` |
| Mobile | `mobile/.env` |
| AI Model | `ai-model/.env` |

> ⚠️ **Never commit `.env` files.** They are gitignored by default.

---

## Architecture

See [`documentation/architecture/system_overview.md`](documentation/architecture/system_overview.md) for the full system architecture.

See [`documentation/architecture/data_flow.md`](documentation/architecture/data_flow.md) for the complete application workflow.

See [`documentation/architecture/api_contracts.md`](documentation/architecture/api_contracts.md) for API endpoint contracts.

---

## Defect Classes Detected

| Class | Description |
|-------|-------------|
| `hole` | Physical holes or tears in fabric |
| `stain` | Colour stains or contamination |
| `broken_stitch` | Broken or skipped stitches |
| `needle_mark` | Needle puncture marks |
| `horizontal_defect` | Weft-direction thread defects |
| `vertical_defect` | Warp-direction thread defects |
| `line_defect` | Line patterns caused by machine faults |
| `pinched_fabric` | Compressed or folded fabric areas |

---

## Quality Grading

| Grade | AI Score | Status |
|-------|----------|--------|
| A | 85 – 100 | ✅ Pass |
| B | 60 – 84 | ✅ Pass |
| C | < 60 | ❌ Fail |

---

## License

This project is proprietary and confidential. All rights reserved.
