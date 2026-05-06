# AI Spreadsheet Workflow Journal

This repository contains a static teaching website that documents an AI-assisted spreadsheet workflow:

- filling missing values in `SalesData` with formulas
- simplifying formulas based on user feedback
- creating insight-focused Excel chart worksheets
- explaining the final formulas, charts, and teaching takeaways

The GitHub Pages-ready website is in the `docs/` folder.

## Local Preview

From the repository root:

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

Then open:

```text
http://127.0.0.1:8765/docs/index.html
```

## GitHub Pages

In GitHub repository settings, publish GitHub Pages from:

- Branch: `main`
- Folder: `/docs`

