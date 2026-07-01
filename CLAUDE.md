# Alvitsenna — Project Handoff Brief

**Purpose of this document:** paste this into a new Claude conversation (or Claude Code) so it has full context to continue this project without re-explaining everything. Written in English intentionally to save tokens on Uzbek diacritics in a long-running dev session.

---

## 1. What this project is

**Alvitsenna** — a Django web MVP built for "Umummilliy AI Hackathon 2026" (Jizzax region), healthcare track. A "Digital Twin" platform for chronic disease risk (diabetes, blood pressure, cardiovascular). Users enter health metrics (glucose, blood pressure, weight, sleep, steps), a rule-based (NOT machine learning) formula computes a 0–100 risk score, and the UI visualizes it via a hologram-style body avatar plus dashboard/analysis pages.

Team: 4–5 people, one medical professional + web/Flutter developers, competing on hackathon problem #12 (lack of individualized treatment plans), plus touching #6 (no AI standards) and #7 (medical errors hidden).

## 2. Stack (hard constraints — do not change)

- Django 6.x, Python 3.14 (venv uses 3.14 per user's machine), SQLite (never replace)
- Vanilla CSS + JS, Django Templates only — **no React/Vue/Flutter**
- No real ML model — risk scoring is a deterministic rule-based formula, intentionally, to save hackathon time
- All UI text in Uzbek
- `@login_required` on every page except login/register wizard steps

## 3. Design system

CSS custom properties (in `static/css/main.css`):
```
--bg-deep: #050A18
--bg-card: rgba(255,255,255,0.04)
--border-subtle: rgba(255,255,255,0.08)
--cyan: #00D4FF
--cyan-glow: rgba(0,212,255,0.35)
--danger: #FF3B5C
--danger-glow: rgba(255,59,92,0.3)
--safe: #00FF88
--warning: #FFB23B
--text-primary: #FFFFFF
--text-secondary: rgba(255,255,255,0.65)
--text-dim: rgba(255,255,255,0.4)
```
Aesthetic: "clinical futurism / surgical dark / sci-fi medical hologram." Never light mode, never cartoon/colorful, never Material Design defaults. Glassmorphism cards (16px radius), gradient primary buttons (cyan→purple), outline secondary buttons, bottom nav (4 icons: home/twin/analysis/profile, blur backdrop, cyan glow on active), max-width 480px mobile-first containers.

**Known open bug:** phone number `<input>` on registration step 1 renders with a white background (breaks dark theme) — likely browser autofill styling (`:-webkit-autofill`) not overridden. A fix was just prompted to Claude Code; verify it landed (check `main.css` for `input:-webkit-autofill` rule) before moving on.

## 4. Project structure (actual, as built)

```
aivetsenna2/
├── manage.py
├── db.sqlite3
├── venv/
├── config/
│   ├── settings.py       — TEMPLATES DIRS, STATICFILES_DIRS, LOGIN_URL/REDIRECT set
│   ├── urls.py            — includes accounts.urls at root, admin/ path
│   ├── wsgi.py, asgi.py
├── accounts/
│   ├── models.py          — Profile model (see §5)
│   ├── views.py           — all page views (see §6)
│   ├── urls.py             — named URL patterns
│   ├── admin.py            — Profile registered, list_display=[user, full_name, age, risk_score, blood_glucose]
│   ├── migrations/
│   └── management/         — (used for demo user creation)
├── templates/
│   ├── base.html            — {% load static %}, disclaimer footer, bottom nav
│   └── accounts/
│       ├── login.html
│       ├── register.html          — wizard step 1 of 4 (account creation)
│       ├── register_step2.html    — wizard step 2 (personal details)
│       ├── register_step3.html    — wizard step 3 (DEMO OTP, not real SMS/email)
│       ├── register_step4.html    — wizard step 4 (success screen)
│       ├── onboarding.html        — existing health-data intake (separate from registration wizard)
│       ├── dashboard.html         — risk score, stat grid, 30-day Chart.js forecast
│       ├── twin.html              — hologram avatar (real JPG images now, not SVG)
│       ├── analysis.html          — risk factor cards + AI-style recommendation card
│       ├── profile.html
│       └── partials/
│           └── _register_stepper.html  — reusable 4-step progress indicator
├── static/
│   ├── css/main.css        — full design system, see §3
│   └── img/
│       ├── logo.jpg          — real Alvitsenna logo (Ibn Sina-style profile head), 1024x1024, white bg
│       └── avatars/
│           ├── male_hologram.jpg    — real photo-quality hologram body image (960x1280), organ glow ~top:31% left:45-46%
│           └── female_hologram.jpg  — same style, same approx marker coordinates
```

## 5. Profile model (accounts/models.py) — fields as of now

OneToOne to `User`. Fields: `full_name`, `gender` (male/female), `age`, `height_cm`, `weight_kg`, `blood_glucose`, `bp_systolic`, `bp_diastolic`, `daily_steps`, `sleep_hours`, `takes_medication` (bool), `risk_score` (0-100, computed), `created_at`, `updated_at`.

Added during registration wizard work (steps 10-12): `phone_number`, `birth_date`, `region`, `district`, `address`, `profession`, `activity_type` (choices: student/employee/entrepreneur), `is_verified` (bool, set True after fake OTP step).

Methods: `bmi` (property), `calculate_risk_score()` — rule-based formula combining glucose/BP/steps/sleep/BMI/medication/age into a 0-100 score. Docstring explicitly notes this is NOT ML.

**Verify:** confirm all these fields actually exist via `python manage.py showmigrations accounts` — some were added across multiple Claude Code sessions and might need a final migration check.

## 6. Views/flow as designed

Auth + onboarding flow (all in `accounts/views.py` + `accounts/urls.py`):

1. `register_view` (`/register/`) — step 1: name, surname, email, phone, password+confirm, server-side password complexity check (8+ chars, upper+lower, digit+special). Creates User + Profile, logs in, → step 2.
2. `register_step2` (personal details: birth date, gender, optional region/district/address/profession/activity type) → step 3.
3. `register_step3` (DEMO OTP — accepts any 6-digit code or hardcoded "000000", NOT real SMS/email, marked with TODO comment) → step 4.
4. `register_step4` (success screen, "Ilovani boshlash" → `onboarding`, "Demo rejimida ko'rish" → `dashboard`).
5. `onboarding_view` — this is the **separate**, pre-existing health metrics intake (glucose, BP, steps, sleep, medication) — distinct from the registration wizard above. Has the empty-string-to-None int/float conversion fix applied.
6. `dashboard_view` — recalculates risk_score, builds 30-day forecast data for Chart.js.
7. `twin_view` — loads male/female hologram JPG based on `profile.gender`, pulse-dot marker overlay.
8. `analysis_view` — risk_factors list + rule-based Uzbek recommendation text.
9. `profile_view` — read-only display of all fields + logout.

Demo user exists: `demo` / `demo12345`, female profile, age 47, glucose 186, BP 130/85, steps 3200, sleep 5.8h, medication=True. A Django superuser (`admin`) was also created for `/admin/`.

## 7. What's DONE (build steps 1–12, chronological)

1. Foundation: settings.py, config/urls.py, folder structure
2. Profile model + admin registration
3. Views + urls (all pages, pre-wizard version)
4. CSS design system (main.css)
5. base.html + login/register(v1)/onboarding templates
6. dashboard/twin/analysis/profile templates (twin used a crude SVG placeholder initially)
7. Demo user + superuser creation, full flow smoke-tested
8. First attempt at inline SVG hologram avatar (superseded by step 9)
9. Replaced SVG avatar with real JPG images (male_hologram.jpg, female_hologram.jpg — both user-owned/created images, pulse-dot overlay positioned ~top:31% left:45-46%)
10. Registration wizard step 1 (account creation) — new 4-step stepper UI, real logo integrated, matches our cyan/dark palette (NOT the teal reference mockups the user showed for UX inspiration only — colors were intentionally kept as our own system)
11. Registration wizard step 2 (personal details) — extended Profile model with phone/birth_date/region/district/address/profession/activity_type
12. Registration wizard step 3 (demo OTP, `is_verified` field) + step 4 (success screen), full url wiring register→step2→step3→step4→onboarding

**In progress / just prompted, unverified:** CSS fix for the white-background phone input (autofill styling bug). Confirm this landed and re-test visually before treating step 12 as fully closed.

## 8. What's NOT done yet / open items

- [ ] Verify phone input autofill CSS fix actually applied and looks correct
- [ ] Full regression test of the entire new wizard flow end-to-end (register → step2 → step3 → step4 → onboarding → dashboard → twin → analysis → profile → logout) after all the recent changes — this hasn't been explicitly re-verified since step 12
- [ ] Google/Apple/Telegram buttons on register step 1 are **visual only** — clicking should show "Tez orada mavjud bo'ladi" message; confirm this is wired, not a dead link
- [ ] Terms/Privacy policy links on register step 1 are non-functional placeholders — decide if they need real pages or just stay inert for the demo
- [ ] Broader design polish pass requested by user ("hozircha AI qilgani bilinib turibdi, keyinroq professional qilamiz") — not yet started as a dedicated pass
- [ ] No tests written (unit tests for `calculate_risk_score()`, view access control, etc.) — likely fine to skip for hackathon MVP, but flag if judges care about code quality
- [ ] No README / demo script / pitch deck prepared yet — worth doing before the hackathon presentation
- [ ] STATIC_ROOT / production static file collection (`collectstatic`) not needed for local demo but would be needed if deploying anywhere
- [ ] SECRET_KEY is still the default `django-insecure-...` dev key — fine for hackathon demo, note if deploying publicly

## 9. Working conventions established in this project

- Claude Code (in VS Code) does the actual file writing/testing — it has full filesystem + terminal access to `~/aivetsenna2`. Prompts to it are given in **numbered STEP X OF N** format, scoped narrowly (one concern at a time) so it doesn't attempt too much per turn and errors stay easy to isolate.
- After every step: run `python manage.py check`, then manually verify in browser at `http://127.0.0.1:8000` (hard-refresh `Cmd+Shift+R` after template/CSS changes — Django's autoreload doesn't always catch new folders like `templates/accounts/partials/`).
- If `python manage.py runserver` says "port already in use," first check `http://127.0.0.1:8000` directly (a previous instance may already be running), otherwise `lsof -i :8000` + `kill -9 <PID>`, or just run on an alternate port (`runserver 8080`).
- macOS uses `python3`/`pip3` unless a venv is activated (`source venv/bin/activate`), then `python`/`pip` work.
- Images/logo used in this project are user-owned/created assets, not stock photos — they were uploaded directly into the Django static folder as JPGs, no image generation involved for the hologram body or logo.

## 10. Suggested next steps (in order)

1. Confirm the phone-input CSS bug is fixed (screenshot check)
2. Full regression walkthrough of the whole flow, fix anything broken
3. Wire up the Google/Apple/Telegram buttons to show a friendly "coming soon" message instead of doing nothing
4. Dedicated design polish pass (this was explicitly deferred by the user — "keyinroq professional qilamiz")
5. Prepare a short README + demo talking points for the hackathon judges
6. Optional: light test coverage on `calculate_risk_score()` if time allows

---

**Instructions for the next Claude session:** Read this whole document first. The user prefers short, scoped Claude Code prompts (one STEP at a time), wants token-efficient English prompts (not Uzbek) for Claude Code specifically, but converses with you in Uzbek. Don't re-ask about stack/design choices — they're fixed per above. Ask the user only what's genuinely still open (see §8).

## Session 3
- Added: /health/organs/ — organ status cards (Yurak/O'pka/Jigar/Buyrak + Qon shakari), safety banner
- Added: /health/simulation/ — prescription simulation demo, 3 scenario buttons, hardcoded result cards, disclaimer
- Added: /health/medications/ — 3 active medications (Metformin, Lisinopril, Aspirin) with status badges
- Added: /health/labs/ — CBC results with Normal/High/Low badges
- Changed: twin.html — "Organlar holati" and "Simulyatsiya" buttons added
- Changed: base.html — "+" nav button opens popup with links to Dorilar and Qon tahlili
- Changed: dashboard.html — "Dorilarim" and "Tahlillar" quick-action cards added
- All pages: mock data only, no new models
- Demo user: enriched with birth_date, region, district, profession, phone_number, is_verified=True

## Session 4
- Changed: dashboard.html — 3 new glass-card blocks added after risk score card
- Cards link to: medications (health_medications), labs (health_labs), organs (health_organs)
- Faol dorilar card: Metformin/Lisinopril/Aspirin rows with level-note badges
- Qon tahlili card: HGB (level-medium) + Glyukoza (level-high) rows
- Organlar holati card: 4 colored dot+label pairs (Yurak amber, O'pka/Jigar/Buyrak green)

## Session 6 - Step 8
- Added: Alert model (diabetes/models.py)
- Added: /alerts/ view and template
- Added: Auto-alert logic in checkin save
- Added: Bell icon in base.html nav
- Current URLs: /doctor/, /doctor/patient/<id>/,
  /doctor/patient/<id>/simulation/,
  /doctor/patient/<id>/timeline/,
  /checkin/, /patient/timeline/, /alerts/
- Demo logins: doctor1/Doctor123!, 
  aziz/Patient123!
