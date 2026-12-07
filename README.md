# TodoApp

A task management application built with Angular,
TypeScript, SCSS and Docker.

## Local development

```bash
cd frontend
npm ci
npm start
```

Open http://localhost:4200.

## Tests

```bash
cd frontend
npm test -- --watch=false
```

## Production build

```bash
cd frontend
npm run build -- --configuration production
```

## Docker (from repository root)

```bash
sudo docker compose up --build -d
sudo docker compose ps
```

Open http://localhost:8080.
