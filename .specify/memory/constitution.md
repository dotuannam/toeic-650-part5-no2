# TOEIC 650 (2026) Part 5 Quiz - Project Constitution

## Core Principles

### I. Mobile-First Readability & Touch Ergonomics
The application must prioritize smartphone usability (`320px`–`480px` viewports first, scaling cleanly to tablet and desktop) using **Roboto** typography, high-contrast surfaces, minimum `16px` question text (preventing iOS auto-zoom), and `48px+` touch targets for all 4 choices `(A)`, `(B)`, `(C)`, `(D)`.

### II. Zero-Loss Local Persistence
Every user interaction (selecting an option, submitting the test, retrying wrong questions, or resetting) must be persisted synchronously to `localStorage`. Accidental browser reloads, swipe-to-refresh gestures, or tab closures must never lose student answers.

### III. Blind-Key Grading Integrity
Upon submission, the interface must clearly display total correct answers (`X / 30`) and per-question correctness (`Đúng` / `Sai`), while **strictly withholding the correct answer** for any incorrect or unanswered item—both in the rendered UI and via salted answer hashing in client-side code.

### IV. Zero-Dependency Static Portability
The quiz is delivered as a single self-contained static HTML application (`index.html`) deployable directly to GitHub Pages with instant load times and offline resilience after initial load.

## Governance
- All specifications, plans, and tasks must uphold these principles.
- Version: 1.0.0 | Ratified: 2026-12-04
