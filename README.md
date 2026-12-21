# 🎮 Job Quest Tracker

An 8-bit retro-styled, single-file web application for tracking job applications. Just paste a job posting URL, press **Enter**, and it automatically logs the entry with the exact local date and time—saving you from manually entering timestamps in a spreadsheet.

> **Live Demo:** `[[shosephiroth.github.io/Job-Quest-Tracker/](https://shosephiroth.github.io/Job-Quest-Tracker/)]`

---

## ✨ Features

* **Quick-Log URL Bar:** Paste any job URL and press `Enter` to instantly record it with an automatic timestamp.
* **Auto Company Detection:** Automatically extracts a company hint from the URL (including common ATS boards like Lever, Greenhouse, Ashby, Workday, etc.).
* **Interactive Spreadsheet:** View all applications in a sortable, searchable table with status filtering (`Applied`, `Interviewing`, `Offer`, `Rejected`, `Ghosted`).
* **Inline & Modal Editing:** Click any **Timestamp**, **URL**, **Company / Role**, or **Notes** cell to edit it right in the table, or click **Edit** for the full row editor.
* **Import & Export (`.CSV` & `.JSON`):**
  * Export your spreadsheet to `.CSV` (Excel/Google Sheets compatible) or full `.JSON` (includes audit log).
  * Import previous `.CSV` or `.JSON` files with a preview modal to either **Merge** with existing entries or **Replace All**.
* **Action Audit Log & Undo:** Tracks additions, edits, deletions, imports, and exports, with a one-click **Undo** button for recent changes.
* **Local Storage Persistence:** All data is saved automatically in your browser—no backend or database required.
* **Dark & Light Retro Themes:** Toggle between the default dark arcade theme and the light cartridge theme.

---

## 🚀 Getting Started

### Option 1: Use Online

Visit the live site: `[Add your live website link here]`

### Option 2: Run Locally

Because the entire app is built inside a single `index.html` file with no dependencies or build steps:

1. Clone or download this repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   ```
2. Open `index.html` directly in any modern web browser.

---

## 📖 How to Use

### 1. Log a Job Application

1. Paste the job posting URL into the **Quick Log Application** input bar.
2. *(Optional)* Click **+ Optional Fields** to manually add a Company/Role, Status, or Notes.
3. Press **Enter** or click **+ LOG APPLICATION**. The current local timestamp is recorded automatically.

### 2. Edit an Entry

* **Inline:** Click directly on any **Timestamp**, **URL** (pencil icon), **Company / Role**, or **Notes** cell. Press `Enter` or click outside to save; press `Esc` to cancel.
* **Status:** Use the color-coded dropdown in the **Status** column to update your progress.
* **Full Editor:** Click the **Edit** button in the **Actions** column to update all fields in a modal.

### 3. Search, Filter & Sort

* Use the search box to filter by URL, company, role, notes, status, or timestamp.
* Use the **Status** dropdown to view specific stages.
* Click any sortable column header (`#`, `Timestamp`, `Job URL`, `Company / Role`, `Status`) to toggle ascending/descending order.

### 4. Import & Export Data

* **Export `.CSV`:** Downloads a spreadsheet-ready file of all your entries.
* **Export `.JSON`:** Downloads a complete backup including your entries and Action Audit Log.
* **Import CSV/JSON:** Select a `.csv` or `.json` file to preview how many valid entries were found, then choose **Merge Entries** or **Replace All**.

### 5. Undo & Audit Log

* Click **UNDO** in the header to revert the last data change.
* Click the **ACTION AUDIT LOG** bar at the bottom to expand or collapse your recent activity history.

---

## 🔒 Privacy

All application data is stored locally in your browser via `localStorage`. Nothing is sent to an external server. To back up your data or move it to another device, use the **Export .CSV** or **Export .JSON** buttons.

---

## 🛠️ Built With

* HTML5
* CSS3 (Custom Properties & Responsive Grid/Flexbox)
* Vanilla JavaScript (ES6+)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
