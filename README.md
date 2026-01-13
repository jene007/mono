# Monolith App

Simple Flask monolith exposing `/users`, `/products`, and `/orders` endpoints plus Docker packaging and CI build pipeline.

## Prerequisites
- Python 3.9+
- Docker Desktop (for container workflow)

## Local Development
```bash
pip install flask
python app.py
```

## Docker Workflow
```bash
docker build -t monolith-app .
docker run -p 5000:5000 monolith-app
```

Visit:
- http://localhost:5000/users
- http://localhost:5000/products
- http://localhost:5000/orders

## Continuous Integration
GitHub Actions workflow `.github/workflows/ci.yml` builds the Docker image on every push:
```yaml
name: Monolith CI/CD
on: [push]
```

## Next Steps
- Add automated tests for each endpoint.
- Extend workflow with push to registry and deployment steps as needed.
