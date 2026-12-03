# Partner portal preview 2 – Vercel test package

This package was built from `partner-portal-preview-2.html` for a public layout review. Its home page is `index.html`; the four local font files are in `fonts/`. It has eight filterable/searchable resource cards, but no sign-in or working resource links. The supplied qualifier PNG was replaced with original checklist artwork in this public package pending licensing review. The supplied spelling “Parter Portal” is retained.

**Anyone with the deployment URL can view the catalog titles and descriptions.** Do not add confidential documents, private links, secrets, or partner-only materials. This is not the later Clerk-gated portal.

## Deploy

1. Use a company-approved Vercel Pro/Enterprise workspace or eligible Pro trial. Vercel Hobby is restricted to personal, non-commercial use, even for a temporary business pilot. Obtain company approval for the public test and the workspace before publishing.
2. On your computer, install Node.js and the Vercel CLI (`npm install -g vercel`), then sign in with `vercel login`.
3. Extract `partner-portal-preview-2-vercel.zip`, open a terminal in the extracted `partner-portal-preview-2-vercel` folder (containing `index.html`), and run `vercel deploy --prod`. Select the intended account/team, create a **new** project, choose **Other** for framework, and leave the build command and output directory empty/default. Do not deploy into the unrelated `enablement` project.
4. Open the returned URL in a private browser window. Check fonts, desktop/mobile layout, filters, search, all eight cards, and that card links do not open anything. Share it with your UAT group only after confirming the public visibility.

No Clerk keys or environment variables are needed. The original `partner-portal-preview-2.html` is a design preview, not the deployable package with local fonts and public-safe artwork.
