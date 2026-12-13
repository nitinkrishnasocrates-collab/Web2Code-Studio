# Web2Code-Studio
Web2Code Studio transforms website URLs into structured, downloadable source code. It inspects websites, extracts HTML, CSS, JavaScript, images, videos, and SVGs, and organizes everything into folders within a ZIP file. It also provides live code inspection, file previews, and an interactive workspace for developers.
# Web2Code Studio

### From Website URL to Extracted Source Code — Inspect, Analyze, Reconstruct & Export.

Web2Code Studio is a web-based website inspection and source-code extraction platform. It allows developers to enter a website URL, inspect its pages and resources, analyze its technologies, extract website files, and download an organized ZIP archive.

The platform combines browser automation, static code analysis, asset extraction, real-time inspection, and an interactive code editor into one workspace.

---

## Table of Contents

1. [Overview](#-overview)
2. [Key Features](#-key-features)
3. [How It Works](#-how-it-works)
4. [Live Code Inspector](#-live-code-inspector)
5. [Website Intelligence Reports](#-website-intelligence-reports)
6. [Source Project Inspection](#-source-project-inspection)
7. [Technology Stack](#-technology-stack)
8. [Project Architecture](#-project-architecture)
9. [Installation](#-installation)
10. [Running the Application](#-running-the-application)
11. [Website Extraction Process](#-website-extraction-process)
12. [Export Structure](#-export-structure)
13. [API Documentation](#-api-documentation)
14. [Testing](#-testing)
15. [Configuration](#-configuration)
16. [Deployment](#-deployment)
17. [Security and Responsible Usage](#-security-and-responsible-usage)
18. [Known Limitations](#-known-limitations)
19. [Troubleshooting](#-troubleshooting)
20. [Future Development](#-future-development)

---

## 1. Overview

Web2Code Studio provides a centralized environment for understanding and extracting the structure of websites.

Instead of manually inspecting individual pages, downloading assets, examining source files, and organizing resources, developers can use one interface to perform these operations.

### The platform provides:

- Website URL inspection.
- Multi-page website crawling.
- HTML, CSS and JavaScript extraction.
- Image, video, SVG, font and document extraction.
- Website technology detection.
- CSS and JavaScript analysis.
- SEO and accessibility analysis.
- Real-time file extraction monitoring.
- Interactive code viewing through Monaco Editor.
- Asset previews.
- Website reconstruction previews.
- Downloadable ZIP exports.
- Existing source-project ZIP inspection.

### Intended Users

- Frontend developers.
- Web developers.
- Software engineers.
- UI/UX researchers.
- Web application learners.
- Website architecture researchers.
- Developers analyzing website implementations.

---

## 2. Key Features

### 2.1 Website URL Inspection

Enter a publicly accessible website URL to initiate an inspection.

The backend uses Playwright and Chromium to inspect the website, discover linked pages, collect resources, and extract available content.

### 2.2 Multi-Page Crawling

The crawler supports:

- Same-site page discovery.
- Configurable maximum page count.
- Configurable link depth.
- Sitemap discovery.
- robots.txt inspection.
- Broken-page reporting.
- Crawl cancellation.
- Per-page HTML extraction.

Current limits exposed by the API:

| Configuration | Maximum |
|---|---:|
| Pages | 20,000 |
| Link depth | 1,000 |
| Concurrent website inspections | 2 |
| API inspection requests | 6 per minute |

### 2.3 Source Code Extraction

The platform collects and organizes:

- HTML documents.
- CSS stylesheets.
- JavaScript files.
- Inline scripts.
- JSON files.
- SVG files.
- Images.
- Videos.
- Fonts.
- Other supported resources.

### 2.4 Asset Extraction

The asset catalog identifies and collects available media resources.

It includes:

- Images and responsive image variants.
- Favicons.
- Logos.
- Background images.
- Open Graph images.
- Video posters.
- Fonts.
- Audio.
- Documents.

Asset information includes dimensions, file sizes, SHA-256 hashes, roles, and duplicate groups where available.

### 2.5 Downloadable ZIP Export

After extraction, the application builds an organized ZIP archive.

The export includes extracted website content, metadata, analysis reports, and supporting resources.

The generated archive is validated before the download is made available.

### 2.6 Interactive Code Editor

The application uses Monaco Editor to display extracted source files.

Developers can inspect the content of individual files without manually opening the exported archive.

### 2.7 Website Reconstruction Preview

The application provides original and reconstructed website previews after extraction.

Developers can compare the original response with the rendered DOM representation.

### 2.8 Live Extraction Monitoring

The right-side live inspector tracks discovered files and their extraction stages while an inspection is running.

---

## 3. How It Works

The general workflow is:

1. Enter a website URL.
2. Configure page count and crawling depth.
3. Start the inspection.
4. Launch browser-based website analysis.
5. Discover pages and resources.
6. Extract website files and assets.
7. Analyze technologies and code structure.
8. Monitor extraction through the live inspector.
9. Generate metadata and intelligence reports.
10. Build and validate the ZIP archive.
11. Download the extracted website.

### Workflow Architecture

```mermaid
flowchart TD
    A[Enter Website URL] --> B[Validate URL]
    B --> C[Launch Playwright Browser]
    C --> D[Discover Pages and Resources]
    D --> E[Extract HTML CSS JavaScript]
    E --> F[Collect Images Videos SVG Fonts]
    F --> G[Analyze Website Structure]
    G --> H[Generate Intelligence Reports]
    H --> I[Update Live Inspector]
    I --> J[Build ZIP Archive]
    J --> K[Validate Export]
    K --> L[Download ZIP]
```

---

## 4. Live Code Inspector

The V5 implementation includes a real-time right-side inspection dock.

It displays files as they are discovered and processed.

### 4.1 File Tree

The inspector organizes files into categories:

- HTML
- CSS
- JavaScript
- Images
- Videos
- SVG
- Fonts
- JSON
- Other

The file tree supports virtualization to maintain responsiveness when many files are present.

### 4.2 Extraction Status

Each file has an extraction status.

| Status | Description |
|---|---|
| Discovered | File identified |
| Fetching | Resource being retrieved |
| Extracting | Content being extracted |
| Processing | File being analyzed |
| Completed | Processing completed |
| Failed | Processing failed |
| Skipped | Resource skipped |

### 4.3 File Filtering

The inspector supports:

- File-name filtering.
- URL filtering.
- Active-file filtering.
- Problem-file filtering.

### 4.4 Monaco Editor

Text-based files are displayed using Monaco Editor.

Features include:

- Syntax highlighting.
- Multiple file tabs.
- Separate editor models.
- Preserved editor view state when switching files.
- Large-file loading.
- File content inspection.

Large text files can be streamed in 256 KB chunks.

### 4.5 Asset Preview

Different resource types have dedicated previews.

| Resource | Preview |
|---|---|
| Images | Image preview |
| Videos | Video preview |
| SVG | Rendered preview and source |
| Fonts | Font information and live sample |
| HTML | Source code |
| CSS | Stylesheet source |
| JavaScript | Script source |
| JSON | Structured text |

### 4.6 Source Identification

Each file displays information about its origin and extraction path.

The inspector distinguishes:

- Original source.
- Reconstructed rendered DOM.
- Source-map recovery.
- Generated content.

### 4.7 Original vs Reconstructed Comparison

For pages, the comparison feature allows inspection of:

- Original HTML response.
- Reconstructed rendered DOM.

This helps developers understand differences between the original document and the browser-rendered structure.

### 4.8 Server-Sent Events

The application uses Server-Sent Events (SSE) for live extraction updates.

Endpoint:

```text
/api/jobs/:id/events
```

The event system supports:

- Incremental file discovery.
- Extraction status updates.
- Progress events.
- Event identifiers.
- Reconnection through Last-Event-ID.
- Event replay.
- Snapshot recovery.
- Duplicate-event filtering.

The event history is capped at 200,000 events per job.

---

## 5. Website Intelligence Reports

Web2Code Studio includes an intelligence analysis system that generates structured reports after website extraction.

The reports are available through the Intelligence Reports interface and the exported metadata directory.

### 5.1 Technology Detection

File:

```text
metadata/intel/technologies.json
```

The detector includes 62 technology fingerprints covering categories such as:

- JavaScript frameworks.
- CSS frameworks.
- Content management systems.
- Analytics.
- CDNs.
- Hosting platforms.
- Web servers.

Each detection includes supporting evidence and a confidence score.

Possible detections are distinguished from stronger evidence-based detections.

Public analytics identifiers are listed separately.

### 5.2 Asset Analysis

File:

```text
metadata/intel/assets.json
```

The asset catalog records:

- Resource type.
- Dimensions.
- File size.
- SHA-256 hash.
- Asset role.
- Duplicate groups.
- Resource information.

A separate asset ZIP can be downloaded through:

```text
GET /api/jobs/:id/assets.zip
```

### 5.3 CSS Analysis

File:

```text
metadata/intel/css.json
```

The CSS analyzer uses PostCSS.

It examines:

- Color palettes.
- CSS variables.
- Font families.
- Font sizes.
- Font weights.
- Spacing.
- Border radii.
- Shadows.
- Gradients.
- Flexbox usage.
- CSS Grid usage.
- Keyframes.
- Transitions.
- Responsive breakpoints.
- Font-face declarations.

### 5.4 JavaScript Analysis

File:

```text
metadata/intel/javascript.json
```

The JavaScript analyzer uses Acorn AST parsing.

It examines:

- Script loading order.
- Inline scripts.
- JavaScript libraries.
- Fetch requests.
- XMLHttpRequest.
- Axios.
- jQuery requests.
- WebSocket endpoints.
- HTTP methods.
- Event listeners.
- Imports.
- Source-map references.

Inline scripts are also exported to:

```text
extracted/inline-scripts/
```

The analysis does not execute extracted JavaScript.

### 5.5 HTML Analysis

File:

```text
metadata/intel/html.json
```

The HTML analyzer examines:

- Heading structure.
- Semantic elements.
- Navigation.
- Forms.
- Form fields.
- Tables.
- Lists.
- Structured data.
- Label information.
- CSRF-like form fields.

### 5.6 SEO Analysis

File:

```text
metadata/intel/seo.json
```

SEO analysis includes:

- Page scores.
- Page titles.
- Meta descriptions.
- Canonical URLs.
- Open Graph metadata.
- Twitter metadata.
- Image alternative text.
- Duplicate information.
- Broken links.
- Redirects.
- External domains.
- Security-header audit.

---

## 6. Source Project Inspection

Web2Code Studio also provides a source-project inspection feature.

Users can upload an existing ZIP project through the start screen.

The backend inspects the uploaded project and generates a report.

### Inspection Capabilities

- Project route discovery.
- Frontend API-call discovery.
- Data model discovery.
- JavaScript syntax checks.
- JSON syntax checks.
- Missing npm dependency detection.
- Likely security-problem detection.

### Important Safety Behavior

The uploaded project is analyzed rather than executed.

The inspection process uses pattern-based analysis to identify potential issues.

Matching results are leads for further investigation, not proof of vulnerabilities.

### Upload Restrictions

The source ZIP upload endpoint accepts a maximum request size of 50 MB.

The source inspection operation is limited to one active inspection at a time.

---

## 7. Technology Stack

The following technologies are used in the current implementation.

### Frontend

| Technology | Purpose |
|---|---|
| React 18 | User interface |
| Vite 6 | Development and build tooling |
| Monaco Editor | Source-code editor |
| Lucide React | Interface icons |
| Tailwind CSS 4 | Styling integration |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express 4 | Backend API |
| Playwright | Browser automation |
| Chromium | Website inspection |
| JSZip | ZIP archive generation |
| Cheerio | HTML parsing |
| Acorn | JavaScript parsing |
| Acorn Walk | AST traversal |
| PostCSS | CSS analysis |
| js-beautify | Source formatting support |
| image-size | Image dimensions |
| ipaddr.js | IP address validation |
| express-rate-limit | API request limiting |

### Communication

- HTTP REST APIs.
- Server-Sent Events.
- JSON responses.
- Incremental file-content delivery.

---

## 8. Project Architecture

```text
Web2Code-Studio/
│
├── frontend/
│   ├── public/
│   │   └── favicon.svg
│   │
│   ├── src/
│   │   ├── App.jsx
│   │   ├── LiveInspector.jsx
│   │   ├── IntelPanel.jsx
│   │   ├── SourcePanel.jsx
│   │   ├── index.css
│   │   ├── main.jsx
│   │   │
│   │   └── live/
│   │       ├── liveState.js
│   │       └── useLiveJob.js
│   │
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   └── test-live-state.mjs
│
├── backend/
│   ├── src/
│   │   ├── server.js
│   │   │
│   │   └── services/
│   │       ├── browserInspector.js
│   │       ├── codeAnalyzer.js
│   │       ├── securityService.js
│   │       ├── sourceInspector.js
│   │       ├── preview.js
│   │       │
│   │       ├── intel/
│   │       │   ├── index.js
│   │       │   ├── util.js
│   │       │   ├── techDetector.js
│   │       │   ├── htmlExtractor.js
│   │       │   ├── assetCatalog.js
│   │       │   ├── jsInspector.js
│   │       │   ├── cssAnalyzer.js
│   │       │   └── seoAnalyzer.js
│   │       │
│   │       └── live/
│   │           ├── liveBus.js
│   │           ├── http.js
│   │           ├── classify.js
│   │           └── zipExport.js
│   │
│   ├── package.json
│   ├── package-lock.json
│   ├── test.mjs
│   ├── test-intel.mjs
│   └── test-live.mjs
│
├── Dockerfile
├── .dockerignore
├── start.bat
├── package.json
├── README.md
├── TEST_RESULTS.txt
└── KNOWN_LIMITATIONS.md
```

### Architecture Responsibilities

**Frontend**

Handles the user interface, URL submission, extraction workspace, live inspector, code editor, intelligence reports, and source-project inspection.

**Backend**

Handles website inspection, browser automation, extraction, source analysis, resource organization, previews, live events, and ZIP exports.

**Services**

Separate inspection and analysis operations into reusable modules.

**Live Services**

Manage file classification, extraction events, incremental content delivery, and ZIP packaging.

---

## 9. Installation

### Prerequisites

Install the following:

- Node.js 20 or newer.
- npm.
- Chromium through Playwright.
- Git (optional, for cloning the repository).

Node.js download:

https://nodejs.org/

Verify installation:

```bash
node --version
npm --version
```

### Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd Web2Code-Studio
```

Replace `YOUR_REPOSITORY_URL` with your actual repository URL.

### Install Dependencies

From the project root:

```bash
npm --prefix backend install
npm --prefix frontend install
```

Build the frontend:

```bash
npm --prefix frontend run build
```

Install Chromium:

```bash
npm --prefix backend exec playwright install chromium
```

---

## 10. Running the Application

### Method 1: Windows Quick Start

The project includes:

```text
start.bat
```

Double-click the file or execute:

```powershell
.\start.bat
```

The script:

1. Checks for Node.js.
2. Installs backend dependencies when necessary.
3. Installs frontend dependencies when necessary.
4. Builds the frontend.
5. Installs the Playwright Chromium browser.
6. Opens the application in the browser.
7. Starts the backend server.

Default application URL:

```text
http://localhost:4000
```

### Method 2: Developer Mode

Open two terminal windows.

Terminal 1 — Backend:

```bash
npm --prefix backend start
```

Terminal 2 — Frontend:

```bash
npm --prefix frontend run dev
```

Open:

```text
http://localhost:5173
```

The frontend development server communicates with the backend through the Vite configuration.

### Production Build

```bash
npm --prefix frontend run build
npm --prefix backend start
```

The Express backend serves the built frontend from:

```text
frontend/dist/
```

---

## 11. Website Extraction Process

### Step 1: Enter a URL

Provide a publicly accessible website URL.

The backend validates the URL before starting browser inspection.

### Step 2: Configure Crawling

The inspection API accepts:

- Maximum page count.
- Maximum link depth.
- Static snapshot option.

### Step 3: Discover Pages

The crawler discovers same-site links and checks available sitemap information.

It also reads robots.txt and skips paths identified as disallowed.

### Step 4: Inspect Website Content

Playwright and Chromium inspect the pages.

The system collects the original page response and rendered DOM information.

### Step 5: Extract Resources

Available resources are collected and organized into the export.

### Step 6: Analyze the Website

The intelligence services generate technology, asset, CSS, JavaScript, HTML, and SEO reports.

### Step 7: Monitor Live Extraction

The right-side inspector displays discovered files and their processing states.

### Step 8: Generate ZIP

The backend builds the archive and performs validation checks.

### Step 9: Download

Download the extracted website archive.

### Static Snapshot Mode

Static snapshot mode is available for websites where JavaScript-driven routing causes problems with offline use.

It removes scripts from the relevant exported page content.

### Important Crawling Notes

- The crawler follows same-site links.
- Sitemap discovery is supported.
- robots.txt restrictions are checked.
- Login-protected pages are not automatically crawled.
- Large crawls can require substantial RAM.
- Website automation may be blocked by the target website.

---

## 12. Export Structure

The export contains several categories of files.

The current implementation uses the following main directory conventions:

```text
extracted-website/
│
├── original/
│   └── Original page responses
│
├── reconstructed/
│   └── Reconstructed rendered DOM pages
│
├── readable/
│   └── Readable extracted resources
│
├── sources/
│   └── Source-related files
│
├── metadata/
│   ├── manifest.json
│   ├── routes.json
│   ├── resource-report.json
│   ├── code-analysis.json
│   ├── code-analysis.md
│   ├── pages.csv
│   ├── sitemap.xml
│   ├── reports
│   └── intel/
│       ├── technologies.json
│       ├── assets.json
│       ├── css.json
│       ├── javascript.json
│       ├── html.json
│       └── seo.json
│
└── extracted/
    ├── inline-scripts/
    └── inline-svg/
```

The exact contents depend on the inspected website and the resources successfully retrieved.

The archive also includes the files needed by the current export and preview implementation.

### Export Validation

The ZIP generation service checks the archive after packaging.

The validation information is made available through the live inspector.

If files are edited in the existing workspace, the cached archive is invalidated and rebuilt when requested.

### Running an Exported Website

Run:

```text
run.bat
```

inside the extracted export folder when the export provides that launcher.

Opening `index.html` directly is not supported for the exported website preview workflow.

---

## 13. API Documentation

The backend exposes REST API endpoints under `/api`.

### 13.1 Start Website Inspection

**Endpoint**

```http
POST /api/inspect
```

**Content-Type**

```text
application/json
```

**Request**

```json
{
  "url": "https://example.com",
  "max": 100,
  "depth": 50,
  "staticSnapshot": false
}
```

**Parameters**

| Parameter | Description |
|---|---|
| url | Website URL |
| max | Maximum number of pages |
| depth | Maximum crawling depth |
| staticSnapshot | Enable static snapshot mode |

**Successful response**

```json
{
  "id": "generated-job-id"
}
```

The returned ID is used by subsequent job endpoints.

### 13.2 Cancel Inspection

```http
POST /api/jobs/:id/cancel
```

Requests cancellation of the selected inspection job.

Successful response:

```text
204 No Content
```

### 13.3 Get Inspection Status

```http
GET /api/jobs/:id/status
```

Returns job status, progress information, and available file metadata.

Text content may be included inline for smaller files.

### 13.4 Retrieve Text File

```http
GET /api/jobs/:id/text/*
```

Returns the text content of an extracted file.

Example:

```text
/api/jobs/JOB_ID/text/original/index.html
```

### 13.5 Edit an Extracted File

```http
PUT /api/jobs/:id/file
```

**Request**

```json
{
  "path": "original/index.html",
  "text": "<html><body>Updated content</body></html>"
}
```

The request body supports up to 15 MB.

Editing invalidates the cached ZIP so the next download can rebuild it.

### 13.6 Retrieve Extracted File

```http
GET /api/jobs/:id/files/*
```

Returns the requested extracted file.

### 13.7 Live Event Stream

```http
GET /api/jobs/:id/events
```

Provides the Server-Sent Events stream for the inspection.

### 13.8 Retrieve Live File Content

```http
GET /api/jobs/:id/live/:fid
```

Returns incremental live file content.

### 13.9 Retrieve Raw Live File Content

```http
GET /api/jobs/:id/live/:fid/raw
```

Provides the raw file-content retrieval endpoint.

### 13.10 Retrieve Live Snapshot

```http
GET /api/jobs/:id/snapshot
```

Returns the current live inspection snapshot and ZIP information.

### 13.11 Retrieve Screenshot

```http
GET /api/jobs/:id/screenshot
```

Returns the captured JPEG screenshot when available.

### 13.12 Download Assets ZIP

```http
GET /api/jobs/:id/assets.zip
```

Downloads the catalogued assets in a separate ZIP archive.

### 13.13 Download Complete Website ZIP

```http
GET /api/jobs/:id/zip
```

Downloads the full extracted website archive.

An optional `prefix` query parameter can be used to request a prefixed subset of the exported files.

### 13.14 Inspect an Uploaded Source Project

```http
POST /api/source
```

**Content-Type**

```text
application/zip
```

Upload a ZIP file as the raw request body.

Maximum upload size: 50 MB.

**Successful response**

```json
{
  "id": "generated-source-id",
  "report": {}
}
```

The report contains the source-project inspection results.

### 13.15 Download Inspected Source Project

```http
GET /api/source/:id/zip
```

Downloads the inspected project ZIP.

Source inspection exports expire when their in-memory entries are removed.

---

## 14. Testing

The project includes backend and frontend tests.

### Backend Tests

Run:

```bash
npm --prefix backend test
```

This executes:

```text
test-live.mjs
test.mjs
test-intel.mjs
```

The suites cover:

- Live inspection state and events.
- Website crawling.
- Extraction behavior.
- Intelligence analysis.

The browser-dependent tests require Chromium to be installed.

If Playwright cannot locate the browser, configure `CHROMIUM_PATH`.

### Frontend Tests

Run:

```bash
npm --prefix frontend test
```

This executes:

```text
test-live-state.mjs
```

It checks the live inspector state logic.

---

## 15. Configuration

The backend supports the following environment variables.

| Variable | Purpose |
|---|---|
| PORT | Backend listening port |
| CHROMIUM_PATH | Custom Chromium executable location |
| W2C_MAX_BYTES | Maximum extraction byte budget |
| W2C_MAX_MINUTES | Maximum inspection time budget |
| NODE_ENV | Runtime environment |

### Default Port

```text
4000
```

### Custom Chromium Location

Example PowerShell:

```powershell
$env:CHROMIUM_PATH = "C:\path\to\chrome.exe"
```

### Extraction Resource Budgets

The default byte and time budgets scale with the configured page limit.

They can be overridden using:

```text
W2C_MAX_BYTES
W2C_MAX_MINUTES
```

Large crawls should be performed on systems with sufficient memory and storage resources.

---

## 16. Deployment

Web2Code Studio includes a Dockerfile for container-based deployment.

### Dockerfile

The current Docker build:

1. Uses Node.js 20 Bookworm Slim.
2. Installs backend dependencies.
3. Installs frontend dependencies.
4. Builds the frontend.
5. Installs Playwright Chromium and its Linux dependencies.
6. Starts the Express backend.

### Build Docker Image

```bash
docker build -t web2code-studio .
```

### Run Container

```bash
docker run -p 4000:4000 web2code-studio
```

The application uses the port supplied by the hosting environment when `PORT` is configured.

### Supported Deployment Approach

The included Dockerfile can be used with Docker-compatible hosting services such as:

- Render.
- Railway.
- Fly.io.
- Other Docker-compatible infrastructure.

Deployment requirements should be checked against the selected hosting provider.

---

## 17. Security and Responsible Usage

Web2Code Studio includes URL validation, request limiting, and precautions for inspecting uploaded projects.

### Existing Security Measures

- Public URL validation before browser inspection.
- IP-address validation through the security service.
- Rate limiting on inspection and source-upload endpoints.
- Sandboxed preview response policies.
- Content-type and nosniff protections on extracted file responses.
- Uploaded source projects are inspected rather than executed.
- Export filtering excludes sensitive files such as environment files, keys, and database files.

### Responsible Usage

Use the application only on websites and projects that you are authorized to inspect.

Respect:

- Website ownership.
- Copyright.
- Terms of service.
- robots.txt restrictions.
- Privacy requirements.
- Applicable laws.

Extracted code and assets should not be republished or commercially reused without the appropriate rights and permissions.

### Analysis Disclaimer

Security and code analysis results are pattern-based.

A detected pattern does not automatically establish that a vulnerability exists. Results should be reviewed and verified by a qualified developer.

---

## 18. Known Limitations

The current V5 implementation has some technical limitations.

- Extraction results depend on website accessibility and automation compatibility.
- Login-protected content is not automatically crawled.
- The live inspector is read-only; editing is handled through the existing code view.
- The centre preview during an active crawl is a screenshot rather than a continuously streamed browser frame.
- WebSockets are not implemented; SSE is used for one-way progress updates.
- File fetch progress is not reported as a byte-level percentage.
- Large crawls can consume substantial RAM because job results are held in memory.
- Job and source data are stored in in-memory Maps and are not persistent across server restarts.
- Global search across all file contents is not implemented; editor-level find is available.
- HLS/DASH manifest handling is not implemented.
- Tablet and mobile-specific inspection passes are not implemented.
- Inline SVG references are not rewritten throughout the HTML.
- The export does not use the alternative `Web2Code_Export/css`, `js`, and `assets/images` directory layout.
- Event history is capped at 200,000 events per job.
- Websites that block automated browsing may produce incomplete extraction results.

For additional details, see:

```text
KNOWN_LIMITATIONS.md
```

---

## 19. Troubleshooting

### Problem: Host system is missing dependencies

On Linux, use the included Dockerfile or install the required browser dependencies:

```bash
npx playwright install --with-deps chromium
```

### Problem: Chromium executable does not exist

Run:

```bash
npm --prefix backend exec playwright install chromium
```

### Problem: Website resources are not retrieved

Possible reasons:

- Website blocks automation.
- Resource requires authentication.
- Resource is unavailable.
- Resource exceeds the configured retrieval limit.
- Network restrictions prevent access.

Check:

```text
metadata/resource-report.json
```

inside the export.

### Problem: Exported website does not open

Use the provided `run.bat` inside the extracted folder.

Opening `index.html` directly is not supported by the current preview workflow.

### Problem: Large website inspection is slow

Try reducing:

- Maximum page count.
- Crawling depth.

Large inspections require additional memory and processing time.

### Problem: Frontend does not load

Rebuild the frontend:

```bash
npm --prefix frontend install
npm --prefix frontend run build
```

Then restart the backend.

### Problem: Port 4000 is already in use

Set another port before starting the backend:

```powershell
$env:PORT = "4001"
npm --prefix backend start
```

Open:

```text
http://localhost:4001
```

---

## 20. Future Development

Potential future development directions include:

- User authentication and account management.
- Persistent inspection history.
- Cloud-based extraction storage.
- Advanced website comparison.
- More detailed responsive layout analysis.
- Improved asset organization.
- Global source-code search.
- More advanced reconstruction capabilities.
- Additional framework and library fingerprints.
- Improved export customization.
- Collaborative inspection workspaces.
- Advanced website architecture visualization.

These are future development possibilities, not claims about currently implemented functionality.

---

## Project Status

**Project:** Web2Code Studio  
**Current implementation:** V5 — Live Inspection and Extraction Workspace  
**Frontend:** React + Vite  
**Backend:** Node.js + Express  
**Browser automation:** Playwright + Chromium  
**Code editor:** Monaco Editor  
**Export format:** ZIP

---

## Contributing

Contributions, bug reports, and feature suggestions are welcome.

When contributing:

1. Understand the existing project architecture.
2. Preserve the existing extraction workflow.
3. Keep frontend and backend responsibilities separated.
4. Test changes before submitting.
5. Document new API endpoints and features.
6. Update the known limitations when relevant.

---

## License

No license has been specified in the current project files.

Please add an appropriate license before distributing the project as open-source software.

---

**Web2Code Studio — Inspect. Extract. Analyze. Reconstruct. Export.**
