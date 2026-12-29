<!-- GLOW-LABS-README:START -->
<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=rect&height=210&color=0%3A450A0A%2C55%3AB91C1C%2C100%3AEF4444&text=iLovePDF%20Pro&fontSize=56&fontColor=FFFFFF&fontAlignY=42&desc=PDF%20workflows%2C%20without%20the%20busywork&descAlignY=68&animation=fadeIn" alt="iLovePDF Pro — PDF workflows without the busywork" />

  <h3>Everyday PDF tools in one browser-based workspace.</h3>
  <p>Organise pages, convert files, annotate documents, and prepare PDFs for download.</p>

  <p>
    <a href="https://github.com/Vvixek-Personal/ILovePDFPRO"><img src="https://img.shields.io/github/stars/Vvixek-Personal/ILovePDFPRO?style=flat-square&logo=github&label=stars" alt="Stars"></a>
    <img src="https://img.shields.io/github/commit-activity/t/Vvixek-Personal/ILovePDFPRO?style=flat-square&logo=git&label=commits" alt="Commit activity">
    <img src="https://img.shields.io/github/last-commit/Vvixek-Personal/ILovePDFPRO?style=flat-square&logo=github&label=updated" alt="Last commit">
    <img src="https://img.shields.io/badge/TOOLS-21-E5322D?style=flat-square" alt="21 configured tools">
  </p>
  <p>
    <a href="https://github.com/Vvixek-Personal/ILovePDFPRO">Repository</a> ·
    <a href="https://github.com/Vvixek-Personal/ILovePDFPRO/issues">Issues</a>
  </p>
  <sub><strong>Vivek Singh · Glow Labs</strong></sub>
</div>
<!-- GLOW-LABS-README:END -->

---

## Overview

iLovePDF Pro is a React and TypeScript application for common PDF tasks. The interface is organised around a tool catalogue, reusable upload and preview components, and shared PDF-processing utilities.

The current tool registry contains **21 configured tools**. Tool support and output fidelity vary by operation and by the structure of the input document.

## Tool directory

| Workflow | Tools |
|---|---|
| **Organise** | Merge PDF · Split PDF · Organise PDF · Rotate PDF |
| **Optimise** | Compress PDF · Repair PDF |
| **Convert to PDF** | JPG to PDF · Text to PDF |
| **Convert from PDF** | PDF to JPG · PDF to Text · OCR PDF* |
| **Edit and annotate** | Edit PDF · Sign PDF · Watermark PDF · Page Numbers · Add Text · Crop PDF |
| **Security and inspect** | Redact PDF* · Protect PDF · Unlock PDF · Metadata Editor · Compare PDF |

<sub>*OCR and redaction have important limitations described in the document-safety section below. Do not treat these as substitutes for dedicated, validated tools.</sub>

## Built with

| Area | Technology |
|---|---|
| Application | React 19, TypeScript |
| Development and bundling | Vite 8 |
| PDF creation and editing | pdf-lib, jsPDF |
| PDF rendering and extraction | PDF.js |
| Batch output | JSZip |
| Account / hosted integrations | Supabase client, Google sign-in integration |
| Motion and interface | Motion / Framer Motion, Lucide |
| Styling | Tailwind CSS 4 |

## Start developing

### Requirements

- Node.js version compatible with the Vite version in package.json
- npm

### Install and run

~~~bash
git clone https://github.com/Vvixek-Personal/ILovePDFPRO.git
cd ILovePDFPRO
npm install
npm run dev
~~~

The Vite development server is configured to listen on port **3000**.

### Available scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the local development server |
| `npm run build` | Create the production bundle |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run the TypeScript check |
| `npm test` | Run the repository smoke test |

## Configuration

An `.env.example` file is provided. Copy it to a local environment file and fill in only the integrations you intend to use.

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Credential for Gemini-backed integration paths |
| `APP_URL` | Public app URL used by hosted/runtime callbacks |

Some account-related flows also depend on correctly configured Supabase and Google OAuth settings in the deployment environment. Never commit API keys, OAuth secrets, or service credentials.

## How the project is organised

~~~text
src/
├── components/
│   ├── common/       # Upload, preview, privacy and result UI
│   ├── layout/       # Header, footer, navigation and dialogs
│   └── tools/        # Individual PDF tool screens
├── config/           # Tool registry and categories
├── contexts/         # Auth, language, toast and workflow state
├── lib/              # PDF engine, renderer and service clients
├── pages/            # Home, tool, history, vault and policy pages
└── types/            # Shared TypeScript models
scripts/              # Smoke test and URL loader helpers
~~~

## Document safety and known limitations

PDFs can contain sensitive personal, legal, financial, or business information. Review the implementation and test outputs before using a tool on important documents.

- **Processing location:** many document operations run in the browser, but the project also contains account and hosted integration paths. Do not assume every feature is fully offline.
- **OCR:** an OCR tool entry exists, but the current scanned-document recognition path is not a dependable production OCR pipeline. Do not rely on it to accurately read scanned pages.
- **Redaction:** the current redaction implementation draws black rectangles over page content. It does not securely remove the underlying original text or objects. Do not use it to redact confidential information.
- **Repair:** the repair routine can rebuild a readable container in some failure cases; that is not a guarantee that lost source content can be recovered.
- **Unlocking:** the current encrypted-PDF path renders pages into a new document. This can affect selectable text, links, forms, metadata, and other document structure.
- **Compression and conversion:** inspect output quality, page order, fonts, and embedded images after processing.

Keep an untouched copy of the original file. For secure redaction, archival conversion, or regulated workflows, use a specialist tool with independently verified output.

## Development status

The tool catalogue describes the current application surface, not a promise that every PDF variant or edge case is supported. Contributions that improve reliability, accessibility, document compatibility, and test coverage are welcome.

## License

No LICENSE file is currently present in the repository. All rights remain with the respective copyright holder unless a license is added.

---

<div align="center">
  <strong>Created by Vivek Singh · Glow Labs</strong><br>
  <a href="https://github.com/Vvixek-Personal">GitHub profile</a> ·
  <a href="https://github.com/Vvixek-Personal/ILovePDFPRO">Project repository</a> ·
  <a href="https://github.com/Vvixek-Personal/ILovePDFPRO/issues">Feedback and issues</a>
  <br><sub>README reviewed against the main branch · 26 December 2026</sub>
</div>

---

## Additional project notes


## Detailed workflow guidance

### Typical document workflow

1. Choose a tool from the catalogue based on the intended operation.
2. Select the source PDF or supported image/text input.
3. Review the selected file and the operation's available options.
4. Run the operation and wait for processing to finish.
5. Inspect the resulting document before downloading or sharing it.

### Output validation

For conversion and page-management features, check page count, page order, rotation, image quality, text selection, hyperlinks, fonts and metadata where relevant. For multi-file operations, test mixed page sizes and unusually large inputs. Keep the original document unchanged until the output has been verified.

### Privacy-minded development

Avoid logging document contents, filenames containing personal information, or extracted text. Keep test PDFs synthetic or public-domain. Treat browser-side processing as a design characteristic of individual tools, not a blanket guarantee that every workflow is offline; consult each integration path before making privacy claims.

### Contribution focus

When adding a tool, keep its catalogue metadata, screen, processing implementation and validation behavior aligned. Include clear unsupported-input feedback and test both successful processing and failure cases.
