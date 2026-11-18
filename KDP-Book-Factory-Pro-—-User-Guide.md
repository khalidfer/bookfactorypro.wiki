# Welcome to the KDP Book Factory Pro Wiki!

This documentation serves as the official user guide for **KDP Book Factory Pro**—an all-in-one Windows desktop suite designed for Amazon KDP publishers.

---

## 🚀 1. Installation & Activation

1. **Download**: Visit the [Latest Releases](https://github.com/khalidfer/bookfactorypro/releases/latest) page and download `KDPBookFactoryPro_Setup.exe`.
2. **Install**: Run the installer and follow the on-screen setup prompts.
3. **Activate Your Copy**:
   - Launch **KDP Book Factory Pro**.
   - On the activation screen, click **Show** to reveal your unique **Hardware ID (HWID)**, then click **Copy** (or enter your name/email and click **Send HWID Request**).
   - Send your HWID to the developer to receive your personal License Key.
   - Paste the License Key into Step 2 and click **Activate**.

---

## 🔑 2. Configuring Your API Keys & Publishing Defaults

To protect your privacy and personal quotas, **KDP Book Factory Pro** uses a **BYOK (Bring Your Own Key)** architecture. All settings are stored locally on your machine (`%APPDATA%\KDPBookFactoryPro\settings.json`).

1. Open the top menu and navigate to **`Tools -> Preferences...`** (`Ctrl+,`).
2. **API Keys Tab**:
   - **Gemini API Key**: Paste your free key from [Google AI Studio](https://aistudio.google.com/apikey) to enable AI Listing & Metadata tools.
   - **Pixabay API Key**: Paste your free key from [Pixabay API Docs](https://pixabay.com/api/docs/) to search and import royalty-free illustrations.
3. **Publishing Defaults Tab**:
   - Enter your **Default Author Name** and **Default Publisher / Imprint** to auto-populate copyright and title pages.
4. Click **Save Preferences**.

---

## 🛠️ 3. Core Workspace & Tools

- **Project & Trim Setup**: Configure standard Amazon KDP trim sizes (e.g., `8.5" × 11"`), bleed settings, paper types (White, Cream, Color), and safe margin/gutter guides.
- **Generators**:
  - **Mixed Variety Puzzle Studio**: Combine Word Search, Sudoku, Mazes, Math Worksheets, Cryptograms, Nonograms, and Word Scrambles with automatic solution keys.
  - **Coloring & Art Studios**: Generate high-contrast Mandala designs and bulk coloring book interiors.
  - **Batch & CSV Automation**: Populate planners, journals, and quote books automatically from CSV data.
- **KDP Tools**:
  - **Image Upscaler (300 DPI)**: Enhance low-resolution artwork (`2x` / `4x`) with crisp line-art cleanup and mandatory `300 DPI` print metadata.
  - **Cover Studio**: Build full-wrap paperback and hardcover covers with automatic spine calculation.
  - **Preflight Audit (`F5`)**: Verify minimum page counts (24+ pages), margin safety, and print readiness before exporting to PDF.

---

## 🔄 4. Updates & Support

- **Check for Updates**: Go to **`Help -> Check for Updates...`** to download and install new releases directly inside the app.
- **Report a Bug or Suggest a Feature**: Go to **`Help -> Report Bug / Suggest Feature...`** to submit feedback or attach a window screenshot directly to the development team.