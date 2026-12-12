# iLovePDF Pro

A browser-based PDF workspace built with React, TypeScript and Vite. The current tool registry contains 22 workflows spanning document organization, optimization, conversion, editing and security.

## Tool collection

| Area | Included tools |
| --- | --- |
| Organize | Merge, split, arrange and rotate PDF pages |
| Optimize | Compress and repair PDFs |
| Convert | JPG to PDF, text to PDF, PDF to JPG, PDF to text and OCR |
| Edit | Edit, sign, watermark, number, add text and crop pages |
| Security | Redact, protect, unlock, edit metadata and compare PDFs |

## Stack

React 19, TypeScript, Vite, pdf-lib, jsPDF, PDF.js and JSZip.

## Run locally

~~~bash
git clone https://github.com/Vvixek-Personal/ILovePDFPRO.git
cd ILovePDFPRO
npm install
npm run dev
~~~

Other checks: `npm run lint`, `npm test`, `npm run build`.

The repository includes optional Gemini and hosted-app configuration through `.env.example`. Never commit live credentials. Many PDF operations are browser-side, but account and hosted integration paths may communicate with configured services; review the feature implementation before using confidential documents.

No LICENSE file is currently present.

## Creator

**Vivek Singh · Glow Labs**

GitHub: [@Vvixek-Personal](https://github.com/Vvixek-Personal)

© 2026 Vivek Singh · Glow Labs.
