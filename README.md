# Amity University Noida × StepinStudent — Java 17

A responsive admissions enquiry landing page inspired by the supplied Amity Noida admissions screenshots and the official admissions website.

## Stack
- React 18 + Vite + Tailwind CSS + Framer Motion + Lucide React
- Java 17 + Spring Boot 3.3 + Spring Data JPA + MySQL + SMTP
- Lead capture, unique lead ID, email notification, admin lead list endpoint

## Brand / permissions
This is a StepinStudent-operated enquiry microsite, not Amity University's official website. The Amity logo crop in `frontend/public/assets/` is taken from the screenshot supplied by the user. Official campus and student images are referenced from Amity's public website at runtime. Obtain written permission before publishing Amity marks, logo or photography, and keep the operator disclosure visible. Do not represent StepinStudent as an authorized Amity partner unless that is true and documented.

## Run frontend
```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```
Frontend runs at http://localhost:5173

## Run backend
1. Install JDK 17 and Maven 3.9+.
2. Create database `amity_noida_leads`.
3. Copy `backend/.env.example` values into your environment.
4. Run:
```bash
cd backend
mvn spring-boot:run
```
Backend runs at http://localhost:8080

## Email configuration
Set `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, and `LEAD_NOTIFICATION_EMAIL`. Use an SMTP app password where required. Never commit credentials.

## API
- `POST /api/leads` — validates and stores a lead; sends email notification if SMTP is configured.
- `GET /api/admin/leads` — requires `X-Admin-Key`.

The admin-key header is a starter safeguard, not production-grade authentication. Add proper authentication, rate limiting, CAPTCHA, audit logging, consent retention and privacy/legal review before deployment.

## OTP
The screenshot shows an OTP action. This starter deliberately does not fake OTP verification. The UI marks OTP as an integration point; connect an approved SMS/OTP provider before enabling verified-phone workflows.

## Build
```bash
cd frontend && npm run build
cd backend && mvn test
```
