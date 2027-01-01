<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=190&section=header&color=0%3A450A0A%2C55%3AB91C1C%2C100%3AEF4444&text=iLovePDF%20Pro&fontSize=52&fontColor=FFFFFF&fontAlignY=38&desc=A%20practical%20workspace%20for%20everyday%20PDF%20tasks.&descAlignY=60&animation=fadeIn" alt="iLovePDF Pro banner">
</p>
<p align="center"><a href="https://github.com/Vvixek-Personal/ILovePDFPRO"><img src="https://img.shields.io/github/stars/Vvixek-Personal/ILovePDFPRO?style=flat-square&logo=github&label=stars" alt="GitHub stars"></a>
  <img src="https://img.shields.io/github/commit-activity/m/Vvixek-Personal/ILovePDFPRO?style=flat-square&logo=git&label=commit%20activity" alt="Monthly commit activity">
  <img src="https://img.shields.io/github/last-commit/Vvixek-Personal/ILovePDFPRO?style=flat-square&logo=github&label=last%20updated" alt="Last commit">
  <a href="https://github.com/Vvixek-Personal/ILovePDFPRO">Repository</a> · <a href="https://github.com/Vvixek-Personal/ILovePDFPRO/issues">Issues and feedback</a>
</p>

<div align="center">

# iLovePDF Pro

### A practical workspace for everyday PDF tasks.

**Vivek Singh · Glow Labs**

</div>

---

## Overview

iLovePDF Pro is a browser-based PDF toolkit built with React and TypeScript. It brings common document operations into one interface, with shared upload, preview, processing and download workflows.

The current tool registry contains 21 configured tools. Support and output quality depend on the operation and the structure of the source document.

## Tool directory

| Category | Available tools |
|---|---|
| **Organise** | Merge PDF · Split PDF · Organise PDF · Rotate PDF |
| **Optimise** | Compress PDF · Repair PDF |
| **Convert to PDF** | JPG to PDF · Text to PDF |
| **Convert from PDF** | PDF to JPG · PDF to Text · OCR PDF |
| **Edit and annotate** | Edit PDF · Sign PDF · Watermark PDF · Page Numbers · Add Text · Crop PDF |
| **Security and inspect** | Redact PDF · Protect PDF · Unlock PDF · Metadata Editor · Compare PDF |

OCR and redaction have important limitations. Always inspect their output and do not treat them as substitutes for specialist, validated document-processing tools.

## Technology

| Area | Stack |
|---|---|
| Application | React 19 · TypeScript |
| Development and build | Vite 8 |
| Styling | Tailwind CSS 4 |
| PDF creation and editing | pdf-lib · jsPDF |
| PDF rendering and extraction | PDF.js |
| Batch archives | JSZip |
| Authentication / hosted services | Supabase client · Google sign-in integration |
| Motion and icons | Motion · Lucide React |

## Run locally

### Requirements

- Node.js compatible with the versions in <code>package.json</code>.
- npm.

~~~bash
git clone https://github.com/Vvixek-Personal/ILovePDFPRO.git
cd ILovePDFPRO
npm install
npm run dev
~~~

The Vite development server is configured for port 3000.

### Available scripts

| Command | Purpose |
|---|---|
| <code>npm run dev</code> | Start the local server |
| <code>npm run build</code> | Create the production bundle |
| <code>npm run preview</code> | Preview the production build |
| <code>npm run lint</code> | Run the TypeScript check |
| <code>npm test</code> | Run the repository smoke test |

## Configuration

Start from the included <code>.env.example</code> and configure only the integrations needed for your environment. Some account-related features depend on correctly configured Supabase and Google OAuth settings. Gemini-backed paths require a server-side credential.

Never expose API keys, OAuth secrets or service-role credentials in browser code or committed environment files.

## Document safety

PDFs may contain financial, legal, personal or business information. Review the implementation and test output before processing important documents. Do not assume every tool runs entirely offline: the project includes account and hosted-service integrations as well as browser-side document operations.

## Project status

The repository includes the web interface, PDF utilities, tool registry and a smoke-test script. Tool behavior can change as the project evolves; the current source is the reference for implementation details.

---

## Connect with me

- **Developer:** Vivek Singh
- **Studio:** Glow Labs
- **GitHub:** [@Vvixek-Personal](https://github.com/Vvixek-Personal)
- **Project:** [ILovePDFPRO](https://github.com/Vvixek-Personal/ILovePDFPRO)

_No LICENSE file is currently included in this repository._

