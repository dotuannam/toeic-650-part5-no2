# Implementation Plan: TOEIC 650 (2026) NO.2 — Part 5 Mobile Quiz (`001-part5-quiz-101-130`)

## Technical Context
- **Stack**: Vanilla HTML5, CSS3 (Mobile-first custom properties + flex/grid, Roboto Google Font with system fallback), Vanilla ES6 JavaScript.
- **Storage**: Browser `localStorage` (`toeic650_2026_no2_p5_v1`) with JSON serialization and `try/catch` storage fallback.
- **Hosting**: GitHub Pages (`main` branch root `/`).

## Constitution Check
- **Mobile-First Readability & Touch Ergonomics**: PASS — `16px+` body copy, `52px` min-height option cards, sticky top progress bar, bottom-sheet style question navigator (`101`–`130`), `overscroll-behavior-y: contain`.
- **Zero-Loss Local Persistence**: PASS — Synchronous `localStorage.setItem` on every option tap, submit, retry-wrong, and reset action; automatic hydration on `DOMContentLoaded`.
- **Blind-Key Grading Integrity**: PASS — UI renders `Đúng` / `Sai` + `X / 30` total score only; unanswered or wrong items never expose the right choice; verification uses per-question salted FNV-1a hash (works on both `file://` and `https://`).
- **Zero-Dependency Static Portability**: PASS — Single `index.html` + `.nojekyll` ready for instant GitHub Pages serving.

## Architecture & File Structure
- `toeic-650-part5-no2/index.html`: Self-contained mobile-first quiz application containing:
  1. **Header & Directions Card**: Sticky progress bar (`Đã chọn X/30`), auto-save pill, Question Navigator button, and collapsible Part 5 Directions.
  2. **Question List (`#quiz-list`)**: 30 semantic cards (`Q101`–`Q130`) with clear `(A)`–`(D)` option rows, radio/letter pill, and post-submit `Đúng`/`Sai` status pills.
  3. **Result Summary Card (`#result-panel`)**: Total correct (`X / 30`), breakdown stats (`Đúng`, `Sai`, `Chưa làm`), filter tabs (`Tất cả`, `Câu sai`, `Câu đúng`), `Làm lại câu sai` button, and `Làm lại từ đầu` button.
  4. **Sticky Bottom Action Bar & Modals**: Quick `Bảng câu hỏi` + `Nộp bài` bar on mobile, Question Grid bottom sheet, and confirmation modal for incomplete submission / full reset.
- `toeic-650-part5-no2/.nojekyll`: Bypass Jekyll processing on GitHub Pages.
- `toeic-650-part5-no2/.gitignore`: Exclude `.agents/` and local scratch artifacts from public repo if needed while keeping SDD specs clean.
