# ⚠️ CAUTION: HIGHLY EXPERIMENTAL, POTENTIALLY BROKEN & USELESS TEST PROJECT ⚠️

> [!WARNING]
> **THIS IS A HIGHLY EXPERIMENTAL AND POTENTIALLY BROKEN TEST PROJECT.**
> It is created solely for experimental, proof-of-concept, and sandbox testing purposes. It may not work as expected, could be entirely useless for your specific production workflow, and comes with absolutely no warranty or guarantee of reliability. Use at your own risk!

---

# PDF Form JavaScript Injector & Dropdown Populator

## Features

1. **Direct Dropdown Population (Universal):** Hardcodes dropdown options directly into the PDF field object. This ensures the dropdown options are visible and functional across all PDF readers, including web browsers (Chrome, Safari, Edge) and mobile devices.
2. **Document-level JavaScript Injection (Adobe Acrobat):** Injects dynamic JavaScript into the `/Root/Names/JavaScript` name tree (the **Document JavaScripts** panel in Adobe Acrobat). 
3. **Smart Overwriting:** 
   * Multiple dropdowns can be targeted one by one. The scripts are added alongside each other (e.g., `dropdown_script_LanguageDropdown`, `dropdown_script_CountryDropdown`).
   * If the tool is re-run with the same target field name, it will cleanly overwrite and replace the old script block inside the PDF structure, ensuring no duplicate scripts or variable collisions.
4. **100% Client-Side & Private:** No files are uploaded to any server. All processing is done locally in the web browser using [pdf-lib](https://github.com/Hopding/pdf-lib).

---

## How to Test Locally

You do not need to install any heavy packages or build scripts. Since this is a pure, serverless client-side application, you can run a simple web server using your system's built-in tools.

Open your terminal, navigate to this directory, and start a local web server:

```bash
# Python 3
python3 -m http.server 8000
```

Then, open your web browser and navigate to:
[http://localhost:8000](http://localhost:8000)

---

## How to Deploy to GitHub Pages

This app is ideal for free hosting on GitHub Pages:

1. Go to your repository settings on GitHub.
2. In the left sidebar, click on **Pages**.
3. Under **Build and deployment**, set the Source to **Deploy from a branch**.
4. Set the branch to `main` and folder to `/ (root)`.
5. Click **Save**.

Your app will be live at `https://<your-username>.github.io/pdf-form-js-injector/` in about a minute!
