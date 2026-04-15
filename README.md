

<!-- TOC --><a name="burns-depression-checklist-csv-append-tool"></a>
# Burns Depression Checklist CSV Append Tool

A simple web tool to run the Burns Depression Checklist, import/export CSVs, and append timestamped results client-side. 

Built as a companion tool for [Burns Depression Checklist Graph](https://github.com/abibassma/burns-depression-checklist-graph)

<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

* [🔗 Link to Website](#-link-to-website)
* [🚨 Content Warning (CW)](#-content-warning-cw)
* [Features](#features)
* [⚠️ Disclaimer / Privacy](#-disclaimer-privacy)
* [ℹ️ JavaScript Required](#-javascript-required)
* [Scoring](#scoring)
* [⚖️ MIT License](#-mit-license)
* [Credits](#credits)

<!-- TOC end -->

<!-- TOC --><a name="-link-to-website"></a>
# [🔗 Link to Website]([https://en.wikipedia.org/wiki/List_of_suicide_crisis_lines](https://abibassma.github.io/burns-depression-checklist-csv-append-tool/))
[🔗 Link to Website]([https://en.wikipedia.org/wiki/List_of_suicide_crisis_lines](https://abibassma.github.io/burns-depression-checklist-csv-append-tool/))


<!-- TOC --><a name="-content-warning-cw"></a>
## 🚨 Content Warning (CW)

This project contains references to **depression** and **suicidal ideation**. If you may be affected by this content, please take care; seek support if needed.

**If you feel like you may harm yourself, *please*, please call a crisis hotline.**
[List of Suicide Crisis Lines (Wikipedia)](https://en.wikipedia.org/wiki/List_of_suicide_crisis_lines)

<!-- TOC --><a name="features"></a>
## Features

- **Full BDC Implementation**: All 25 questions organized by category (Thoughts & Feelings, Activities & Relationships, Physical Symptoms, Suicidal Urges).
- **Client-Side Only**: No server, no tracking, no data sent anywhere. Your data stays on your machine.
- **CSV Import/Export**: Load existing data, append new responses, download updated files.
- **Auto-Timestamping**: Each entry is automatically timestamped in DD/MM/YYYY HH:MM:SS format.
- **Score Computation**: Automatically calculates BDC Score (sum of all items) and Suicidal ideation Score (sum of items 23–25).

<!-- TOC --><a name="-disclaimer-privacy"></a>
## ⚠️ Disclaimer / Privacy
  <p>
    This tool is for educational purposes, personal tracking, and visualization only; it is <strong>not</strong> a clinical diagnostic tool.
    Please consult a mental health professional rather than a random internet person like me
  </p>
  <p>
    All user data (CSV files) remain local to your machine unless you choose to upload or commit them.
    <strong>Do not commit personal data (CSV) to public repositories.</strong>
  </p>
  <p>
    <em>If you share outputs, remove or redact identifying details first (such as timestamps).</em>
  </p>
  <p>
    This project does not send your data anywhere; any external integrations (for example, Google Sheets export) are optional.
    Review those services' privacy policies before use.
  </p>

<!-- TOC --><a name="-javascript-required"></a>
## ℹ️ JavaScript Required
This tool requires JavaScript to be enabled. File import, CSV export, and score calculations will not work without it.

<!-- TOC --><a name="scoring"></a>
## Scoring

- **BDC Score**: Sum of all 25 items (range: 0–100).
- **Score**: Sum of items 23–25 (suicidal ideation questions; range: 0–12).

Please read more here: [Burns Depression Checklist Graph](https://github.com/abibassma/burns-depression-checklist-graph)

<!-- TOC --><a name="-mit-license"></a>
### ⚖️ MIT License

    Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

    The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.


<!-- TOC --><a name="credits"></a>
## Credits

Built with [Simple CSS](https://simplecss.org/)

Powered by 🫖 Hosted on <a href="https://docs.github.com/en/pages"> GitHub Pages</a>

