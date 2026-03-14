# Smart-Attend — Student Attendance App
### SDLC Assignment | Course: SDLC & DevOps Fundamentals

---

## Project Overview

**Smart-Attend** is a mobile application built for universities that automatically marks student attendance using **Geo-fencing** — when a student's phone enters within 10 metres of the classroom GPS coordinates, attendance is marked. A mid-project requirement added **Biometric Face ID Verification** to prevent proxy attendance.

| Item | Detail |
|---|---|
| Project Name | Smart-Attend |
| Team Role | Junior Project Manager (Scrum Master) |
| Development Model | Agile — Scrum Framework |
| Sprint Duration | 2 weeks per sprint |
| Total Sprints | 2 (MVP + Biometric Update) |

---

## Repository Structure

```
SDLC-Assignment-Prachi/
│
├── README.md                        ← This file (CI/CD documentation)
├── SmartAttend_Full_Backlog.xlsx     ← Sprint 1 + Sprint 2 + Product Backlog
├── SDLC_Assignment_Analysis.pdf     ← Full written analysis (Waterfall + Scrum)

```

---

## What is CI/CD?

CI/CD stands for **Continuous Integration** and **Continuous Deployment**. It is a software engineering practice where every code change pushed to the repository automatically goes through a series of build, test, and deployment steps — with no manual intervention required.

- **CI (Continuous Integration)** — Automatically builds and tests code every time a developer pushes to GitHub. Catches bugs immediately, before they reach students.
- **CD (Continuous Deployment)** — Once all tests pass, automatically deploys the verified update to users (students and teachers) without anyone pressing a button.

---

## Why CI/CD is Used for Smart-Attend

Smart-Attend follows the **Scrum framework** — delivering a working piece of the app at the end of every 2-week sprint. Without CI/CD, each sprint update would require developers to:
1. Manually run all tests locally
2. Manually package the APK/IPA build
3. Manually upload to a test environment
4. Manually deploy to students

This would take hours per sprint, slow down feedback, and introduce human error. CI/CD automates all of it, making every sprint update safe, fast, and reliable.

---

### TRIGGER — What Starts the Pipeline

```
Developer writes code → git add . → git commit -m "Sprint 2: Add Face ID module"
→ git push origin main → GitHub Actions pipeline starts automatically
```

Every `git push` to the `main` branch fires the entire pipeline. This applies to:
- End-of-sprint merges (Sprint 1 MVP, Sprint 2 Biometric Update)
- Bug fix pushes between sprints
- Any feature branch merged into `main` via Pull Request

---

### STAGE 1 — Source Control Checkout

**What happens:** GitHub Actions spins up a fresh virtual machine (called a "runner") and checks out (downloads) the latest version of the Smart-Attend codebase from the repository.

**Why it matters:** Every pipeline run starts from a clean, identical environment. This means the code is always tested in the same conditions — no leftover files from previous runs, no "stale cache" problems.

**Smart-Attend context:** After Sprint 2, when the Face ID module is pushed, the runner checks out the complete codebase including both the Geo-fencing (Sprint 1) and Face ID (Sprint 2) code together for the first time.

---

### STAGE 2 — Install Dependencies

**What happens:** The pipeline installs all libraries and packages the app depends on. For Smart-Attend, this includes the Google Maps Geo-fencing API, Firebase Cloud Messaging (push notifications), and the biometric authentication SDK.

**Why it matters:** Every developer's laptop might have slightly different versions of packages installed. By installing fresh from `package.json` or `build.gradle` every time, the pipeline guarantees a consistent, reproducible build environment.

**Smart-Attend context:** After Sprint 2, `npm install` fetches the new Face ID library alongside all Sprint 1 dependencies (Maps API, Firebase). If any library version conflict exists, it is caught here immediately.

---

### STAGE 3 — Build / Compile

**What happens:** The source code is compiled into a binary the phone can actually run. For Android, this produces an `.apk` file. For iOS, it produces an `.ipa` file.

**Why it matters:** If there are any syntax errors, missing imports, or broken references in the new code, the build step catches them. A developer might forget to import the Face ID module — this step will fail and notify them within seconds.

**Smart-Attend context:** When the Face ID module is added in Sprint 2, this step compiles the entire app — Geo-fencing + Login + Face ID + Dashboard — into a single runnable APK, verifying all code compiles without errors.

---

### STAGE 4 — Automated Testing

**What happens:** The pipeline automatically runs all test files in the project. This is the most important stage of CI.

There are three types of tests run:

**Unit Tests** — test each individual function in isolation:
- Does the login function correctly validate a University ID format?
- Does the Geo-fence function correctly return `true` when coordinates are within 10m?
- Does the Face ID function correctly return `false` if the scan fails?

**Integration Tests** — test whether modules work together:
- Does Geo-fence trigger → then Face ID trigger → then attendance mark, in the correct sequence?
- If Face ID fails, does the OTP fallback trigger correctly?
- Does the teacher dashboard update in real-time after the attendance mark?

**Regression Tests** — verify Sprint 1 features still work after Sprint 2 changes:
- Does adding Face ID break the existing Geo-fence logic?
- Does the push notification still fire correctly after the biometric module is added?

**Smart-Attend context:** This is the stage that catches the "Big Bang" problem that would have destroyed the Waterfall project. Instead of discovering in Month 5 that Geo-fence + Face ID conflict, the integration test catches it on the first push after Face ID is written — in Week 3, Day 1 of Sprint 2.

---

### STAGE 5 — Code Quality and Security Scan

**What happens:** Two automated checks run on the codebase:

**Linting** — checks that all developers are writing code in the same consistent style. Catches things like: unused variables, missing semicolons, inconsistent indentation.

**Security Scan** — checks for common security vulnerabilities, especially important for Smart-Attend because it handles biometric data. Specifically checks:
- Is the Face ID data stored encrypted? (it must never be stored as plain text)
- Are University ID credentials handled with proper hashing?
- Is the Firebase token for push notifications secured correctly?
- Are there any hard-coded API keys accidentally committed to the repository?

**Smart-Attend context:** After Sprint 2, the security scan verifies that the Face ID biometric data is never stored on the server — it is only used for real-time verification on the device. This is both a security best practice and a legal requirement under data privacy laws.

---

### DECISION GATE — Do All Tests Pass?

After all 5 CI stages complete, GitHub Actions evaluates the result:

**If ANY stage fails (build error, test failure, security issue):**
- The pipeline stops immediately
- GitHub marks the commit with a red "X"
- The developer receives an email/notification: "Build failed — Stage 4 Integration Test: Face ID + Geo-fence conflict detected"
- The code is NOT deployed — students never see broken code
- The developer fixes the bug and pushes again, restarting the pipeline from Stage 1

**If ALL stages pass:**
- GitHub marks the commit with a green checkmark
- The pipeline moves automatically into the CD (Deployment) stages
- No human approval needed (for sprint updates — major releases may require manual approval)

---

### STAGE 6 — Package Release Artifact

**What happens:** The verified, tested build is packaged into a proper signed release file ready for distribution.

**Why signing matters:** App stores and enterprise distribution systems require the app to be digitally signed to verify it comes from a trusted source (the university) and has not been tampered with.

Note: signing keys are stored as GitHub Secrets — never committed to the code repository.

---

### STAGE 7 — Deploy to Staging Environment

**What happens:** The signed release build is deployed to a **staging environment** — a mirror of the real production app that only the development team and Scrum Master can access.

**What staging is:** Staging is an identical copy of the production environment with test accounts (fake student IDs, fake classroom GPS coordinates). It lets the team verify the app behaves correctly in a real-phone environment before it goes live.

**What is tested on staging:**
- Does the Geo-fence trigger correctly at the staging classroom coordinates?
- Does the Face ID screen appear at the right moment?
- Does the teacher dashboard update in real-time on a real phone?
- Do push notifications actually arrive on a test device?

**Smart-Attend context:** After Sprint 1, the Scrum Master and one teacher test the MVP on staging before it goes to all students. After Sprint 2, the Scrum Master specifically tests that Geo-fence and Face ID work together correctly on a real device at a real classroom location.

---

### STAGE 8 — Deploy to Production

**What happens:** After staging is verified, the pipeline automatically deploys the update to the production environment — the real app used by all students and teachers.

For Smart-Attend this means:
- The updated app binary is pushed to the university's enterprise app distribution system (or Play Store / App Store if published)
- Students' phones receive an automatic update notification
- The new features (e.g., Face ID in Sprint 2) become available immediately
- The server-side components (attendance database, notification service) are updated to match

**Smart-Attend context:** At the end of Sprint 2, once all 8 stages complete successfully, every student's app updates automatically within 15 minutes to include Face ID verification. No developer has to manually do anything — the pipeline handled it all from the moment of `git push`.

---

## How CI/CD Connects to Each Scrum Sprint

### Sprint 1 (Week 1–2) — MVP deployment

At the end of Sprint 1, the developer runs:
```bash
git add .
git commit -m "Sprint 1 complete: Login + Geo-fence + Notifications MVP"
git push origin main
```

The pipeline then:
1. Checks out Sprint 1 code
2. Installs dependencies (Maps API, Firebase)
3. Builds the MVP APK
4. Runs tests: login works, Geo-fence detects within 10m, notification fires
5. Security scan: University ID credentials are hashed
6. Packages signed APK
7. Deploys to staging → Scrum Master tests on real device
8. Deploys to production → **students can test the MVP the same day Sprint 1 ends**

The Dean can open the app, see the attendance being marked by Geo-fence, and provide feedback. That feedback goes directly into the Sprint 2 Product Backlog. This is the fast feedback loop that makes Scrum work.

---

### Sprint 2 (Week 3–4) — Face ID deployment

At the end of Sprint 2:
```bash
git add .
git commit -m "Sprint 2 complete: Face ID + Dashboard upgrade + Bug fixes"
git push origin main
```

The pipeline then:
1. Checks out Sprint 2 code (Geo-fence + Face ID combined)
2. Installs dependencies (+ biometric SDK)
3. Builds full app APK
4. **Critical integration test:** Geo-fence trigger → Face ID scan → attendance mark → notification sent. If Face ID breaks Geo-fence, pipeline fails HERE — not discovered in Month 5 like Waterfall
5. Security scan: verifies Face ID biometric data is never stored, only verified
6. Packages signed APK
7. Deploys to staging → team tests Face ID on real classroom coordinates
8. Deploys to production → **all students now have Face ID attendance — proxy attendance prevented**

---

## Why CI/CD Prevents the Waterfall Problems

| Waterfall Failure | How CI/CD Fixes It |
|---|---|
| Face ID + Geo-fence conflict discovered in Month 5 | Integration test in Stage 4 catches it on the first push in Week 3 |
| Manual release takes days of effort | Fully automated — deployed in under 10 minutes after `git push` |
| "It works on my machine" | Stage 1 always starts from a fresh, identical environment |
| Students wait 6 months for any feature | Students get Sprint 1 MVP after 2 weeks, Sprint 2 after 4 weeks |
| Security vulnerabilities only caught at the end | Stage 5 security scan runs on every single push automatically |

---

## Technologies Used

| Tool | Purpose |
|---|---|
| GitHub | Source code repository, version control |
| GitHub Actions | CI/CD pipeline automation engine |
| npm / Gradle | Dependency management and build tools |
| Jest / JUnit | Unit and integration test frameworks |
| ESLint | Code quality and style linting |
| GitHub CodeQL | Security vulnerability scanning |
| Firebase | Push notification service (Cloud Messaging) |
| Google Maps API | Geo-fencing / location detection |
| Device Biometric API | Face ID verification (iOS/Android native) |

---

## Team

| Role | Responsibility |
|---|---|
| Product Owner | Dean / University representative. Defines requirements. |
| Scrum Master | Junior PM. Manages pipeline, removes blockers. |
| Development Team | Builds features, writes tests, pushes code. |
