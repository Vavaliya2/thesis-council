# Thesis Council — persistent thesis research workspace

A private, single-owner thesis workspace with multiple thesis projects, a structured project brief, source library, evidence claims, research decisions, chapter drafts, and a staged ChatGPT / Claude / Gemini council.

## What the first version includes

- One private workspace that can hold multiple thesis projects.
- Thesis brief / project constitution: research problem, aim, question, objectives, scope, contribution, methodology, population and sample, university rules, supervisor feedback, ethics notes and deadline.
- Three permanent AI roles: Lead Thesis Supervisor (ChatGPT), Literature & Evidence Specialist (Claude), and Methodology & Critical Reviewer (Gemini).
- Staged council: independent positions, critical peer review, then rebuttal and final judgement. Each model starts the independent stage without seeing the other answers. You manually start each stage.
- Saved council discussions and provider outputs. You can pause the sequence between stages, cancel a current stage, and save a human direction for the next stage.
- Source discovery via Crossref and OpenAlex bibliographic indexes; manually added records; evidence claims with status and confidence; decision log with explicit human approval.
- A configurable five-chapter starting outline, writing area, basic chapter quality checklist and Markdown export.
- JSON workspace export / import for backup and migration.

## Important limitations of this MVP

- This is a personal workspace, not a multi-user SaaS product. It uses one workspace access key and Netlify team-login protection. It does not provide separate accounts, per-user permissions, or collaboration between human users.
- Netlify Blobs is the persistence layer, not a relational database. The workspace is stored as one JSON document with conditional writes. The first version is intended for one owner and a moderate amount of project data.
- The site-wide Blobs store is explicitly configured for `eu-central-1` (Frankfurt). However, the current Netlify Free plan's Functions use the site's default compute region (Ohio); moving Functions to Frankfurt requires a plan that supports regional Functions. Prompts are also sent to the OpenAI, Anthropic and Google APIs and are subject to those providers' own processing locations and terms. EU blob storage alone does not establish GDPR compliance. Do not upload identifiable participant records, sensitive personal data, or confidential raw research data in this MVP.
- Crossref / OpenAlex results are discovery metadata. Their presence does not prove that a source is peer reviewed, methodologically sound, or read in full. You must assess the actual publication and its contents.
- This version does not automatically browse full-text papers, verify every claim against a full-text corpus, or provide plagiarism detection. Government and institutional publications can be added manually in this version; automated discovery currently focuses on Crossref and OpenAlex metadata.
- Chapter export is Markdown. DOCX export, document uploads, data analysis, citation-style formatting and supervisor-comment extraction are planned later features.
- A complete council discussion uses 9 model API calls (3 providers × 3 stages). API usage is billed separately by each provider and is not included in ChatGPT / Claude / Gemini chat subscriptions.
- Provider model IDs are configurable; the defaults in `.env.example` may need changing to models enabled for your API accounts.

## Requirements

- Node.js 20 or newer
- A Netlify site
- Netlify CLI
- API keys for OpenAI, Anthropic and Google AI Studio / Gemini

## Configure environment variables

Set these in the Netlify site dashboard under **Project configuration → Environment variables**. Mark the access key and provider API keys as secrets and make them available to Functions / Runtime.

| Variable | Required | Purpose |
|---|---:|---|
| `WORKSPACE_ACCESS_KEY` | Yes | Random secret of at least 24 characters. Protects all workspace functions. |
| `BLOBS_REGION` | No | Defaults to `eu-central-1` (Frankfurt). Keep this consistent across all Functions. |
| `OPENAI_API_KEY` | Yes for ChatGPT | OpenAI API key. |
| `ANTHROPIC_API_KEY` | Yes for Claude | Anthropic API key. |
| `GEMINI_API_KEY` | Yes for Gemini | Google Gemini API key. |
| `OPENAI_MODEL` | No | Defaults to `gpt-6.2-sol`; override with a model available to your API account. |
| `ANTHROPIC_MODEL` | No | Defaults to `claude-sonnet-5`; override with a model available to your API account. |
| `GEMINI_MODEL` | No | Defaults to `gemini-4-argon`; override with a model available to your API account. |

Do not put provider keys in `public/`, frontend JavaScript, or any file committed to Git.

## Deploy to the active Netlify project

The active site is `ornate-donut-4e7840`. Do not deploy this workspace to the unrelated Thesis Support site or to the retired `ai-council-uqq2` project.

1. Extract the ZIP file.
2. Open a terminal in the extracted `ai-council-prototype-v2` folder.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Install Netlify CLI if needed:

   ```bash
   npm install -g netlify-cli
   ```

5. Link this folder to the new site:

   ```bash
   netlify link
   ```

   Select the project named `ornate-donut-4e7840` when prompted. Then run:
   ```

6. Add the environment variables in the Netlify dashboard, then deploy:

   ```bash
   netlify deploy --prod
   ```

The `netlify.toml` file sets `public/` as the publish directory and `netlify/functions/` as the Functions directory. Netlify CLI builds and deploys the static files and Functions with the site. Environment variables have already been configured on the active site; verify them in Netlify before deployment.

## Local development

Create a local `.env` file using `.env.example` as a reference and add the keys. Do not commit `.env`.

```bash
npm install
npx netlify dev
```

Netlify Blobs local development needs the Netlify CLI development context. If local Blobs are not available, test the static interface and Functions against a linked Netlify site.

## Data model overview

The persisted workspace contains projects. Each project contains a brief, chapters, sources, evidence claims, research decisions and council sessions. Council jobs and provider responses are stored separately in Netlify Blobs. A JSON export can be downloaded from **Settings & backup**.

## Suggested next development phase

1. Secure EU-region database and proper user authentication before storing sensitive participant data or enabling multiple users.
2. PDF / DOCX uploads, document extraction and source-to-claim traceability.
3. Full-text evidence review and reference validation.
4. DOCX export with university-specific formatting and citation management.
5. Empirical data analysis workspace and thesis health checks based on auditable criteria.

## Platform documentation

- [Netlify Blobs, conditional writes and region selection](https://docs.netlify.com/build/data-and-storage/netlify-blobs/)
- [Netlify Functions: regions and execution limits](https://docs.netlify.com/build/functions/configuration/)
- [Netlify Background Functions](https://docs.netlify.com/build/functions/background-functions/)
- [Netlify CLI deployment](https://docs.netlify.com/api-and-cli-guides/cli-guides/get-started-with-cli/)


## Performance work included in this revision

- Removed the render-blocking Google Fonts stylesheet and switched to native system font stacks so there are no third-party font requests. This may produce small platform-specific typography differences; self-hosted WOFF2 assets can be added later if exact cross-device typography is required.
- Returning users see a layout-matched loading shell while the workspace is retrieved. The workspace request is no longer held up by the separate provider-health request. Private workspace contents are deliberately not copied into localStorage/sessionStorage.
- Council polling now updates only the model-output container rather than reconstructing the whole page on every 1.8-second poll. This preserves focus and unsaved text in the human-direction form.
- Council job state and three provider-result Blobs are fetched concurrently.
- Successful scholarly metadata searches use Netlify CDN caching for 24 hours, with stale-while-revalidate for up to 7 additional days. The cache key varies by query and Authorization header; private workspace, health and job endpoints remain non-cacheable.
- Removed the custom one-hour asset header and rely on Netlify's automatic static-asset caching and deploy invalidation.

## Region note

The site-wide Blobs store remains in `eu-central-1` (Frankfurt). Do not change `BLOBS_REGION` without a deliberate migration: changing a Blobs region does not move existing data. The Functions region is a separate Netlify site setting. Current Netlify documentation lists custom Functions regions as available on Pro and Enterprise plans; Frankfurt is `fra`. The present project remains on its current plan, so this source does not attempt to alter the Functions region.
