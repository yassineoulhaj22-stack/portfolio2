# Stellarscope v39 — Functional backend foundation

This package preserves the v38 WCAG HTML interface and adds a Node/SQLite API for core functionality. It is a development foundation, not a production-certified deployment.

## Run locally
1. Install Node.js 20+
2. `npm install`
3. Copy `.env.example` to `.env`; set `SESSION_SECRET` to a random 32+ character value.
4. `npm start`
5. Open `http://localhost:3000`

## Secure owner setup
Before creating the first owner, set the server environment `OWNER_EMAIL` if you wish to restrict setup to a specific email (currently the first-admin endpoint is one-time and validates email syntax; restrict network access during setup). POST `/api/setup/owner` with JSON `{ "name":"Owner", "email":"...", "password":"12+ characters"}`. Then sign in at `/api/auth/login`. No password is embedded in client code.

## API implemented
- `POST /api/auth/register`, `/login`, `/logout`, `GET /me`, `PATCH /profile`
- public `GET /api/sessions`, `/api/sessions/:id`
- authenticated `POST /api/bookings`, `GET /api/bookings/mine`, `POST /api/bookings/:id/cancel`
- `POST /api/contact`
- admin overview, users, bookings/status, session CRUD/cancel, contact inbox/read/archive, notifications, analytics, settings
- admin weather check endpoint uses OpenWeatherMap key from server environment
- payment routes explicitly disabled until a real provider and webhook verification are configured (no fake payment)

## Accessibility
The included public HTML is the existing v38 with its accessibility updates. The new API alone does not guarantee WCAG 2.2 AA. Forms, booking flow, admin screens, contrast, screen reader behavior and keyboard operation must be tested and integrated in a subsequent pass.

## Important deployment/security work still required
- Restrict first-owner setup endpoint to a controlled setup environment or remove it after account creation.
- Production HTTPS, reverse proxy, secure cookies, CSRF defense for cookie-authenticated state-changing routes, stronger validation, email verification, password reset, audit/backup policies, tests, and deployment configuration.
- Frontend forms are not yet wired to all API endpoints; backend APIs are ready for integration.
- Payment integration needs provider credentials, real checkout adapter, and verified signature webhook.

## Version 40 — Authentification et contact connectés

- Les formulaires d'inscription et connexion utilisent maintenant `/api/auth/register` et `/api/auth/login`.
- Les comptes sont stockés dans SQLite, avec hash bcrypt côté serveur et cookie de session HttpOnly.
- La création de compte exige un email valide (les comptes par téléphone seul ne sont pas encore supportés).
- Le profil synchronise nom, ville et date de naissance avec `/api/profile`.
- Le formulaire de contact enregistre le message côté serveur (`/api/contact`) et prépare aussi un email `mailto`.
- Le bouton de déconnexion invalide la session serveur.

Cette étape ne connecte pas encore le parcours de réservation legacy aux sessions DB. Les réservations restent à intégrer à l'étape suivante; ne pas considérer la réservation côté client comme transactionnelle ni prête pour production.
