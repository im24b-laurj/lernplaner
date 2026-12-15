# Lernplaner

Web-App für Fächer, Prüfungen und Aufgaben. Projekt im Modul FFIT, Einzelarbeit.

Die Tasks stehen in den [Issues](https://github.com/im24b-laurj/lernplaner/issues).

## Aufbau

- `backend/`: Spring Boot (Java 17)
- `frontend/`: React mit TypeScript und Vite

## Starten

Backend:

```bash
cd backend
./gradlew bootRun
```

Frontend:

```bash
cd frontend
npm install
npm run dev
```

## Linting und Formatierung

- Backend: `./gradlew spotlessApply` (Formatierung) und `./gradlew pmdMain` (Linter)
- Frontend: `npm run format` (Prettier) und `npm run lint` (ESLint)
