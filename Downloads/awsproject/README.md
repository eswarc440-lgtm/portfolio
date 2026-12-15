# AI Infrastructure Resilience & Digital Twin Control Room

A full-stack project exploring infrastructure monitoring, digital-twin visualisation and AI/ML-assisted risk analysis.

This directory is a project copy nested inside the portfolio workspace. Review the source, environment files and deployment configuration before treating any listed integration as operational.

## Project areas

| Area | Purpose |
|---|---|
| Frontend | Web dashboard and visualisation |
| Backend | API services |
| AI engine | Model and training experiments |
| Digital twin | Infrastructure simulation modules |
| Database | Data and geospatial persistence |
| Deployment | Container and cloud deployment configuration |

## Technology references

The project files reference React, Vite, Tailwind CSS, FastAPI, Python, XGBoost, PyTorch, scikit-learn, PostgreSQL/PostGIS, Firebase and Docker. Verify actual usage in the source and dependency files.

## Run locally

Review package.json, backend dependency files and .env.example first. Install dependencies and start frontend/backend services using the scripts documented in those files. Do not assume a single root command starts every service.

## Deployment configuration

Inspect buildspec.yml, appspec.yml, deployment/ and docs/ before deployment.

## Data and model integrity

Document dataset source, licence, collection date, train/test split and evaluation metrics. Synthetic or demonstration data must be labelled. Model outputs are decision support, not certified engineering assessments.

## Security

Never commit API keys, Firebase service credentials, passwords or production tokens. Use environment variables and a secrets manager.
