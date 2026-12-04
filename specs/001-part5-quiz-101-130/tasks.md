# Tasks: TOEIC 650 (2026) NO.2 — Part 5 Mobile Quiz (`001-part5-quiz-101-130`)

## Phase 1: Setup & SDD Baseline
- [x] **T001**: Initialize Spec Kit project (`toeic-650-part5-no2`) and author `constitution.md`, `spec.md`, `plan.md`, and `tasks.md`.

## Phase 2: Core Quiz Implementation (US1, US2, US3)
- [x] **T002** [US1]: Author complete dataset for Questions 101–130 (stem + 4 choices A–D) and salted answer hash verifier.
- [x] **T003** [US1, US2]: Build mobile-first HTML/CSS layout (`index.html`) with sticky progress header, large touch-target choices, bottom-sheet question navigator, `overscroll-behavior-y: contain`, and instant `localStorage` save/restore on reload.
- [x] **T004** [US3]: Implement submission flow, `X / 30` score summary, per-question `Đúng`/`Sai` feedback **without** revealing correct answers, result filters (`Tất cả` / `Câu sai` / `Câu đúng`), and `Làm lại câu sai` / `Làm lại từ đầu` confirmation dialogs.

## Phase 3: Verification & GitHub Pages Deployment (US4)
- [x] **T005**: Verify all 30 questions, answer hashes, `localStorage` reload survival, mobile viewport rendering, and blind-key grading behavior.
- [x] **T006** [US4]: Create public GitHub repository, push static site with `.nojekyll`, enable GitHub Pages, and verify live deployment URL.
- [x] **T007** [US3, US4]: Add per-question `Kiểm tra đáp án` / `Chọn lại` feature with `localStorage` persistence (still hiding correct answers on wrong choices), verify locally, and push update to GitHub Pages.
