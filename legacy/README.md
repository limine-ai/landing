# Legacy landings

Earlier versions of the Limine landing, kept for reference and rollback.
Nothing in this folder is deployed: `.vercelignore` excludes it, and
`vercel.json` redirects `/legacy/*` to `/` as a second guard.

## 2026-10-landing-salud

The landing that was live at limine.ai until December 2026 (health claims
audit product page). It is the exact content of commit `859871b` on `main`:
`index.html`, `b.css`, `b.js`, `og.png`, `favicon.svg`, `assets/logos/`.

### Rolling back

Fastest, no git needed: in Vercel, open the project's Deployments, find the
production deployment of commit `859871b` (1 Oct 2026) and choose
"Promote to Production" (or "Instant Rollback").

With git, either revert the commit that replaced the landing:

    git revert <commit that introduced the conceptual landing>
    git push origin main

or restore the files by hand:

    git checkout 859871b -- index.html b.css b.js og.png assets vercel.json
    git rm -f .vercelignore
    git commit -m "Vuelve la landing anterior" && git push origin main
