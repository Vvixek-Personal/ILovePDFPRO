<div align="center">

# PDF Tools

### A responsive browser-based workspace for PDF document workflows.

<sub>WEB APPLICATION · A project by **Vivek Singh / Glow Labs**</sub>

<br/><br/>

<img src="https://img.shields.io/badge/REACT-19-61DAFB?style=for-the-badge" alt="REACT 19" />
<img src="https://img.shields.io/badge/TYPESCRIPT-WEB-3178C6?style=for-the-badge" alt="TYPESCRIPT WEB" />
<img src="https://img.shields.io/badge/VITE-BUILD-646CFF?style=for-the-badge" alt="VITE BUILD" />
<img src="https://img.shields.io/badge/PDF-TOOLKIT-E34F26?style=for-the-badge" alt="PDF TOOLKIT" />

<br/><br/>

<a href="https://github.com/Vvixek-Personal/ILovePDFPRO"><img src="https://img.shields.io/badge/EXPLORE%20SOURCE-24292F?style=for-the-badge&logo=github&logoColor=white" alt="EXPLORE SOURCE" /></a>
&nbsp;
<a href="https://github.com/Vvixek-Personal/ILovePDFPRO#getting-started"><img src="https://img.shields.io/badge/GET%20STARTED-2563EB?style=for-the-badge&logo=rocket&logoColor=white" alt="GET STARTED" /></a>
&nbsp;
<a href="https://github.com/Vvixek-Personal/ILovePDFPRO/issues"><img src="https://img.shields.io/badge/ISSUES%20%26%20FEEDBACK-7C3AED?style=for-the-badge&logo=github&logoColor=white" alt="ISSUES & FEEDBACK" /></a>
&nbsp;
<a href="https://github.com/Vvixek-Personal"><img src="https://img.shields.io/badge/CONNECT%20WITH%20ME-0F766E?style=for-the-badge&logo=github&logoColor=white" alt="CONNECT WITH ME" /></a>

<br/><br/>

<sub>Created and maintained by **Vivek Singh · Glow Labs**</sub>

</div>

---

A responsive web-based PDF workspace for common document workflows, with dedicated tool pages, processing history, a vault area, pricing information, and privacy information.

**PDF Tools** is built as a React application with a mobile-friendly interface and a modular tool workflow.

## Highlights

- **PDF tool workspace** with dynamic tool routes.
- **Document workflow** with shared workflow state and toast feedback.
- **Processing history** page.
- **Vault** page for document-related workspace features.
- **Google authentication flow** integrated into the application.
- **Responsive interface** with desktop navigation and mobile bottom navigation.
- **Multi-language support** through a language provider.
- **Motion-enhanced navigation** using Framer Motion.

Available tools and their exact processing behavior are defined by the current tool configuration and implementation. Review the relevant tool page before relying on a particular conversion or security guarantee.

## Tech stack

| Area | Technology |
| --- | --- |
| UI | React 19 |
| Language | TypeScript |
| Build tool | Vite |
| Routing | React Router |
| Animation | Framer Motion / Motion |
| Styling | Tailwind CSS 4 |
| PDF processing | PDF.js, pdf-lib, jsPDF |
| Archive handling | JSZip |
| Authentication / backend integrations | Supabase and Google auth flow |
| AI integration dependency | Google GenAI SDK |

## Getting started

### Requirements

- Node.js 22 or newer recommended
- npm

### Install dependencies

```bash
npm install
```

### Configure environment

Copy `.env.example` to `.env` and provide the values required by the integrations you intend to use.

```env
GEMINI_API_KEY=your_gemini_api_key
APP_URL=http://localhost:3000
```

Keep API keys, OAuth secrets, service credentials, and signing material private. Never commit real secrets or production credentials. The example values in `.env.example` are placeholders.

### Run the development server

```bash
npm run dev
```

The Vite development server is configured for port `3000`.

### Build for production

```bash
npm run build
```

### Preview the production build

```bash
npm run preview
```

### Run checks

```bash
npm run lint
npm test
```

## Application routes

| Route | Purpose |
| --- | --- |
| `/` | Home and tool discovery |
| `/:toolId` | Individual PDF tool workflow |
| `/history` | Processing history |
| `/vault` | Vault workspace |
| `/pricing` | Pricing information |
| `/privacy` | Privacy information |

Unknown routes redirect to the home page.

## Project structure

```text
.
├── public/             # Static assets
├── scripts/            # Build and test utilities
├── src/
│   ├── components/     # Shared layout and UI components
│   ├── config/         # Application configuration
│   ├── contexts/       # Auth, workflow, language and toast state
│   ├── lib/            # Shared integrations and utilities
│   ├── pages/          # Home, tools, history, vault and information pages
│   ├── types/          # TypeScript types
│   ├── App.tsx         # Application routes and providers
│   └── main.tsx        # React entry point
├── index.html
├── package.json
└── vite.config.ts
```

## Security and privacy

- Do not commit `.env` files or real credentials.
- Treat uploaded documents as potentially sensitive.
- Review the in-app Privacy page and the implementation of each tool before processing confidential documents.
- Do not assume that every operation is client-side or that files are never transmitted; behavior depends on the specific tool and configured integrations.

## Contributing

Issues and focused pull requests are welcome. Include clear reproduction steps for bugs and avoid attaching private documents, access tokens, or other sensitive information.

## License

No license file is currently present. Unless a license is added, the repository contents are not automatically granted permission for reuse, redistribution, or modification.

---

---

## ✦ Connect with me

<div align="center">

<a href="https://github.com/Vvixek-Personal">
  <img src="https://avatars.githubusercontent.com/u/291766505?v=4" alt="Vivek Singh — GitHub profile avatar" width="112" />
</a>

### Vivek Singh

**Glow Labs** · Independent software projects and product experiments

<a href="https://github.com/Vvixek-Personal">
  <img src="https://img.shields.io/badge/GITHUB-@Vvixek-Personal-181717?style=for-the-badge&logo=github&logoColor=white" alt="Visit Vivek Singh on GitHub" />
</a>
&nbsp;
<a href="https://github.com/Vvixek-Personal?tab=repositories">
  <img src="https://img.shields.io/badge/ALL%20PROJECTS-EXPLORE-4C6EF5?style=for-the-badge&logo=github&logoColor=white" alt="Explore all public repositories" />
</a>

<br/><br/>

[GitHub Profile](https://github.com/Vvixek-Personal) · [All Repositories](https://github.com/Vvixek-Personal?tab=repositories) · [ILovePDFPRO Source Code](https://github.com/Vvixek-Personal/ILovePDFPRO)

<br/>

<sub>Built and maintained by **Vivek Singh · Glow Labs**</sub>

</div>

© 2026 Vivek Singh · Glow Labs.