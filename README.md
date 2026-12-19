# Snap-Grade
A free, zero-cost, single-file bubble sheet grader (ZipGrade alternative) that runs 100% locally in your browser with printable A–E sheets, instant camera scanning, and CSV export.

# SnapGrade

A free, zero-cost, browser-based optical mark recognition (OMR) bubble sheet grader inspired by ZipGrade. **SnapGrade** runs completely inside your web browser—no servers, accounts, subscriptions, or app store installs required.

## Features
* **Flexible Answer Keys:** Create and manage multiple quizzes with **5, 10, 15, 20, 25, 30, 40, or 50** questions (choices **A–E**).
* **Printable Bubble Sheets:** Generates crisp, print-ready answer sheets with 4 corner alignment markers (1 column for 5–25 questions, 2 columns for 30–50 questions).
* **Instant Camera & Photo Scanning:** Works on iOS, Android, and desktop using either your phone's built-in camera or a live preview.
* **Perspective Correction & Corner Fallback:** Automatically detects the 4 corner markers and flattens angled photos, with draggable corner handles if you need to adjust manually.
* **Visual Verification & Manual Override:** Displays your score immediately with colored bubble overlays (**green** = correct, **red** = wrong, **amber** = blank/double-marked) and lets you tap any bubble to fix misreads before saving.
* **Private Local Storage & CSV Export:** All answer keys and scores stay on your device via `localStorage`. Export graded results to a `.csv` file for Google Sheets or Excel.

## How to Use
1. **Set Up an Answer Key:** Open the **Answer Key** tab, choose your question count, and tap the correct bubbles.
2. **Print Answer Sheets:** Open **Print Sheet** (easiest from a laptop/desktop) and print copies for your quiz.
3. **Scan & Grade:** Open the app on your phone (using the same question count and answer key), go to **Scan & Grade**, and take a clear, well-lit photo of a completed sheet.
4. **Review & Save:** Check the instant score and colored overlay, adjust any misread bubbles if needed, enter the student's name/ID, and save the result.
5. **Export Results:** Go to the **Results** tab and click **Export CSV** to download all saved scores.

## Tips for Best Scan Accuracy
* Print sheets on plain white paper at **100% scale** (no "fit to page" shrinking that cuts off the corner squares).
* Make sure all **4 black corner squares** are visible in the photo.
* Take photos in even lighting and avoid heavy shadows across the bubbles.
* Use the **sensitivity slider** if light pencil marks aren't being detected.

## Note on Multi-Device Use
Because SnapGrade runs 100% offline/locally with no cloud server, answer keys and saved scores are stored separately on each device's browser. You can print sheets from a laptop and grade them on your phone—just make sure to enter the same answer key on your phone first.

## Hosting Your Own Copy
You can host `index.html` for free using **GitHub Pages**, **Cloudflare Pages**, or **Netlify** to get a secure `https://` link (required by mobile browsers for camera access). Once opened on your phone:
* **iPhone (Safari):** Tap **Share → Add to Home Screen**
* **Android (Chrome):** Tap **Menu → Add to Home screen**
