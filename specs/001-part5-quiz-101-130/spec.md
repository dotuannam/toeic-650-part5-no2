# Feature Specification: TOEIC 650 (2026) NO.2 — Part 5 Interactive Mobile Quiz (Questions 101–130)

**Feature Directory**: `specs/001-part5-quiz-101-130`
**Created**: 2026-12-04
**Status**: Approved

## User Scenarios & Requirements

### US1 (P1): Complete Questions 101–130 on Mobile with Clear Options & Selected State
- Display all 30 Incomplete Sentences questions (**101 to 130**) from **TOEIC 650 (2026) — NO.2 Part 5**.
- Each question card clearly presents:
  - Question number (`101`–`130`) and completion status indicator.
  - Full sentence with a visually distinct blank (`_______`).
  - All 4 answer choices `(A)`, `(B)`, `(C)`, `(D)` as full-width, large-touch-target buttons (`min-height: 50px`) with a clear selected highlight showing which choice the student picked.
- Sticky mobile header displays live completion progress (`Đã chọn X/30 câu`) and opens a quick-jump question grid (`101`–`130`) so students can jump directly to unanswered or specific items.

### US2 (P1): Automatic Local Storage Persistence Against Accidental Browser Reloads
- Immediately save every selected choice `(A)`–`(D)` and submission status into `localStorage` (`toeic650_2026_no2_p5_state`).
- Apply `overscroll-behavior-y: contain` to reduce accidental mobile swipe-to-reload gestures.
- When the page reloads or reopens, automatically restore all previously selected answers and grading state, notifying the user with a non-intrusive status badge (`Đã khôi phục câu trả lời đã lưu`).

### US3 (P1): Per-Question Check & Post-Submission Grading Without Revealing Correct Answers
- **Per-Question Check (`Kiểm tra câu này`)**:
  - Every question card (`101`–`130`) includes an inline **Kiểm tra đáp án** button once an option `(A)`–`(D)` is selected.
  - Tapping **Kiểm tra đáp án** grades that specific question immediately (`✓ Đúng` in green or `✕ Sai` in red on the user's selected choice) **without revealing the correct answer**, persists the checked state to `localStorage`, updates the Question Navigator grid cell (`✓` / `✕`), and provides a **Chọn lại** button if the answer is wrong.
- **Full Test Submission (`Hoàn tất & Chấm điểm`)**:
  - Display a clear summary banner with **total correct count** (`X / 30 câu đúng`), wrong count, unanswered count, and accuracy percentage.
  - Mark every question card clearly as **Đúng** or **Sai** / **Chưa trả lời** while **never displaying or highlighting the true correct answer**.
  - Encode answer verification with a salted hash in JavaScript so correct answers are not readable in plain text either.
  - Provide filter pills (`Tất cả`, `Câu sai`, `Câu đúng`) and retry controls (`Làm lại các câu sai` or `Làm lại từ đầu` behind a confirmation modal).

### US4 (P1): Deploy as a Live GitHub Pages Site
- Initialize Git repository, push to a dedicated public GitHub repository, enable GitHub Pages, and verify HTTP 200 live accessibility.
