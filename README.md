# Sehat Saathi (सेहत साथी): SIH 2025 starter

**Starter repository for Team BugBusters' Smart India Hackathon 2025 telemedicine project (Problem Statement 25018).**

## About

The problem statement for this project is *Telemedicine Access for Rural Healthcare in Nabha*. The proposed solution is a bilingual, offline-first app for ASHA-assisted patient intake, symptom triage, low-bandwidth consultations, QR e-prescriptions and pharmacy stock guidance.

This repository holds the initial **Create React App scaffold** for that idea. It has no application code yet. The working prototype, with the triage flow, multilingual UI and patient queue, lives in [sehat-saathi-app](https://github.com/Bulbulsingh11/sehat-saathi-app).

## Planned features

These come from the original proposal. None of them are implemented in this repository.

- Offline-first patient intake by ASHA workers
- Multilingual UI (Hindi, Punjabi, English)
- Symptom-based triage
- Low-bandwidth video/audio consultations
- QR-based e-prescriptions and pharmacy stock guidance

## Tech stack

- **In this repo:** React 19 via Create React App (`react-scripts` 5)
- **Proposed:** Node.js + Express backend, PostgreSQL with SQLite for offline storage, Redis, and Python for the AI/ML parts

## Getting started

```bash
git clone https://github.com/Bulbulsingh11/sehat-saathi-sih2025.git
cd sehat-saathi-sih2025/frontend
npm install
npm start          # http://localhost:3000
```

`npm test` and `npm run build` are also available. No environment variables are needed.

## Project structure

```
frontend/
├── public/        # CRA static assets
├── src/           # Default CRA App component
└── package.json
```

## License

No license file has been added yet. This is a team hackathon project, and the license will be chosen with the members of Team BugBusters.

## Team & author

- Team BugBusters (Smart India Hackathon 2025)
- **Bulbul Singh**: [github.com/Bulbulsingh11](https://github.com/Bulbulsingh11)
