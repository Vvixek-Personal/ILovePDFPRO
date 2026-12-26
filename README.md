<!-- GLOW-LABS-README-HERO:START -->
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=220&section=header&color=0%3AE5322D%2C100%3A641E16&text=iLovePDF%20Pro&fontSize=54&fontColor=FFFFFF&fontAlignY=36&desc=PDF%20tools%2C%20one%20focused%20workspace&descAlignY=60&animation=fadeIn" alt="iLovePDF Pro banner" />
</p>
<p align="center">
  <a href="https://github.com/Vvixek-Personal/ILovePDFPRO"><img src="https://img.shields.io/github/stars/Vvixek-Personal/ILovePDFPRO?style=for-the-badge&logo=github&label=stars" alt="GitHub stars" /></a>
  <img src="https://img.shields.io/github/commit-activity/t/Vvixek-Personal/ILovePDFPRO?style=for-the-badge&logo=git&label=commit%20activity" alt="Commit activity" />
  <img src="https://img.shields.io/github/forks/Vvixek-Personal/ILovePDFPRO?style=for-the-badge&logo=github&label=forks" alt="Forks" />
  <img src="https://img.shields.io/github/issues/Vvixek-Personal/ILovePDFPRO?style=for-the-badge&logo=github&label=issues" alt="Open issues" />
  <img src="https://img.shields.io/github/last-commit/Vvixek-Personal/ILovePDFPRO/main?style=for-the-badge&logo=github&label=last%20commit" alt="Last commit" />
  <img src="https://img.shields.io/github/contributors/Vvixek-Personal/ILovePDFPRO?style=for-the-badge&logo=github&label=contributors" alt="Contributors" />
  <img src="https://img.shields.io/github/repo-size/Vvixek-Personal/ILovePDFPRO?style=for-the-badge&label=repository%20size" alt="Repository size" />
  <img src="https://img.shields.io/github/languages/top/Vvixek-Personal/ILovePDFPRO?style=for-the-badge&label=primary%20language" alt="Primary language" />
</p>
<p align="center">
  <a href="https://github.com/Vvixek-Personal/ILovePDFPRO"><img src="https://img.shields.io/badge/EXPLORE-REPOSITORY-161B22?style=for-the-badge&logo=github&logoColor=white" alt="Explore repository" /></a>
  <a href="https://github.com/Vvixek-Personal/ILovePDFPRO/issues"><img src="https://img.shields.io/badge/REPORT-AN_ISSUE-E5322D?style=for-the-badge" alt="Report an issue" /></a>
  <a href="https://github.com/Vvixek-Personal/ILovePDFPRO/releases"><img src="https://img.shields.io/badge/VIEW-RELEASES-238636?style=for-the-badge&logo=github&logoColor=white" alt="View releases" /></a>
</p>
<p align="center"><strong>Vivek Singh · Glow Labs</strong> &nbsp; <img src="https://img.shields.io/badge/DOCS-26%20DEC%202026-64748B?style=flat-square" alt="Documentation refreshed 26 December 2026" /></p>
<!-- GLOW-LABS-README-HERO:END -->

<div align="center">

# iLovePDF Pro

### A browser-based workspace for everyday PDF tasks.

Organize pages, convert documents, edit PDFs and prepare files for download from one responsive interface.

<br/>

<img src="https://img.shields.io/badge/REACT-19-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React 19" />
<img src="https://img.shields.io/badge/TYPESCRIPT-7-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/VITE-8-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
<img src="https://img.shields.io/badge/PDF-WORKSPACE-E5322D?style=for-the-badge" alt="PDF workspace" />

<br/><br/>

<a href="https://github.com/Vvixek-Personal/ILovePDFPRO"><img src="https://img.shields.io/badge/VIEW-REPOSITORY-161B22?style=for-the-badge&logo=github&logoColor=white" alt="View repository" /></a>
<a href="https://github.com/Vvixek-Personal/ILovePDFPRO/issues"><img src="https://img.shields.io/badge/REPORT-AN_ISSUE-E5322D?style=for-the-badge" alt="Report an issue" /></a>

<br/><br/>

**Created by Vivek Singh · Glow Labs**

</div>

---

## Overview

iLovePDF Pro is a React and TypeScript web application that brings a collection of PDF workflows into one responsive interface. The project is organized around individual tools, reusable upload and preview components, and a shared PDF-processing layer.

The tool registry currently contains **22 PDF tool entries** across document organization, optimization, conversion, editing and security.

## Tool collection

| Category | Tools |
| --- | --- |
| Organize | Merge PDF, Split PDF, Organize PDF, Rotate PDF |
| Optimize | Compress PDF, Repair PDF |
| Convert | JPG to PDF, Text to PDF, PDF to JPG, PDF to Text, OCR PDF |
| Edit and sign | Edit PDF, Sign PDF, Watermark PDF, Page Numbers, Add Text, Crop PDF |
| Security and inspect | Redact PDF, Protect PDF, Unlock PDF, Metadata Editor, Compare PDF |

The tool interfaces include drag-and-drop file selection, previews and result screens where supported. The exact capabilities and output behavior depend on the selected tool and the source document.

## Built with

- **React 19** and **TypeScript** for the application interface.
- **Vite** for local development and production bundling.
- **pdf-lib** and **jsPDF** for PDF creation and document manipulation.
- **PDF.js** for rendering and text extraction.
- **JSZip** for ZIP-based outputs.
- **Supabase client** and Google sign-in integration code for account-related flows.
- **Framer Motion / Motion** and **Lucide** for interface motion and icons.

## Run locally

### Requirements

- A recent Node.js release supported by the installed Vite version.
- npm.

### Install

~~~bash
git clone https://github.com/Vvixek-Personal/ILovePDFPRO.git
cd ILovePDFPRO
npm install
npm run dev
~~~

Vite starts on port **3000** as configured in package.json.

### Useful commands

| Command | Purpose |
| --- | --- |
| <code>npm run dev</code> | Start local development |
| <code>npm run build</code> | Create the production bundle |
| <code>npm run preview</code> | Preview the production bundle |
| <code>npm run lint</code> | Run the TypeScript check |
| <code>npm test</code> | Run the repository smoke test |

## Configuration

The repository includes an <code>.env.example</code> template. Copy it to a local environment file and provide values only for integrations you intend to use.

| Variable | Purpose |
| --- | --- |
| <code>GEMINI_API_KEY</code> | Credential for Gemini-backed integration paths |
| <code>APP_URL</code> | Public application URL used by hosted/runtime callbacks |

Do not commit real API keys, OAuth secrets or service credentials. Some account features also depend on correctly configured Supabase and Google OAuth settings in the deployment environment.

## Project structure

~~~text
src/
├── components/
│   ├── common/       # Upload, preview, privacy and result components
│   ├── layout/       # Header, footer, navigation and dialogs
│   └── tools/        # Individual PDF tool interfaces
├── config/           # Tool registry and categories
├── contexts/         # Auth, language, toast and workflow state
├── lib/              # PDF engine, renderer and service clients
├── pages/            # Home, tool, history, vault and policy pages
└── types/            # Shared TypeScript models
scripts/              # Smoke test and URL loader helpers
~~~

## Privacy and document quality

Many document operations are implemented as browser-side workflows, but the application also contains account, job-history and hosted integration paths. Do not assume every feature is fully offline or that no metadata is sent to a configured service. Review the relevant tool implementation before processing confidential documents.

The OCR screen currently includes PDF text extraction and a placeholder fallback path for files without extractable text. Do not rely on that fallback as genuine optical character recognition for scanned pages. Inspect OCR, redaction, repair and compression results before using them for legal, financial or archival work.

Keep original copies of important files and verify output documents after every transformation.

## Development status

The tool catalogue describes the current project surface, not a guarantee that every feature handles every document edge case. Tool implementations and integrations may change as development continues.

## License

No LICENSE file is currently present. All rights remain with the respective copyright holder unless a license is added.

## Maintainer & project links

> **Documentation refreshed:** 26 December 2026. This README was checked against the current `main` branch; use the linked Releases page to confirm which packaged builds are published.

Maintained by **Vivek Singh** · **Glow Labs**.

- **Repository:** [ILovePDFPRO](https://github.com/Vvixek-Personal/ILovePDFPRO)
- **Issues and feedback:** [Open an issue](https://github.com/Vvixek-Personal/ILovePDFPRO/issues)
- **Releases:** [View all releases](https://github.com/Vvixek-Personal/ILovePDFPRO/releases)
- **GitHub profile:** [@Vvixek-Personal](https://github.com/Vvixek-Personal)

© 2026 Vivek Singh · Glow Labs.

## Connect with me

- **GitHub:** [@Vvixek-Personal](https://github.com/Vvixek-Personal)
- **Studio:** Glow Labs

