# The Ingredient List release standard

Use this for every app and public website. A release is not done until the evidence shows it is ready.

## Product and design
- Identify one user, problem, core workflow and release objective.
- Give each product its own design language, original artwork and visual motion. Do not reuse generic templates.
- Check all routes, buttons, forms, loading, empty, error and offline states. Test keyboard and pointer interactions, small screens, landscape, large text and reduced motion.
- Use genuine screenshots from the working product. Clearly separate concept art and promotional illustrations.
- For public websites, include title/description, canonical, sitemap, robots, structured data where accurate, favicon, OG/social preview, contact and support. Validate links, crawlability, accessibility, SEO and answer-engine discoverability. Do not promise indexing or rankings.

## Engineering and quality gates
- Review current repository, branch and deployment before changing code.
- Run formatting/lint, type/syntax checks, unit tests, build, dependency audit and browser/device smoke tests. Include regression coverage for critical workflows, persistence and migration behavior.
- Verify authentication, role authorization on the server, tenant isolation, input validation, secret handling, abuse limits, error reporting, third-party SDK disclosures and backups where relevant. No secrets or signing keys in git.
- Confirm content rights, privacy policy and accurate claims. No synthetic demo status shown as real business data.
- Compare performance on representative devices; verify responsiveness, startup, memory, crashes and battery/thermal behavior.
- Stage a pull request, attach test results and screenshots, then merge only when release checks pass. For risky deployments, retain a rollback path.

## Play release
- Confirm existing product package IDs and upload keys: never create duplicate listings for already-published titles.
- Build the signed release AAB, verify target API and native library compatibility, check Play App Signing, pre-launch reports and internal test results.
- Prepare app icon, feature graphic, genuine screenshots, description, content rating, target audience, support and privacy URLs, Data Safety and declarations.
- Use Google Mobile Ads test units during development. Add live ads only with consent/privacy requirements handled. Do not introduce ads that interrupt core workflows.
- Confirm listing and production rollout status. A build uploaded to a testing track is not a live release.

## Launch and improvement
- Publish a short working demo, release notes and a support path. Start with organic education, use cases, creator outreach and genuine community participation; do not buy reviews or installs.
- Establish a baseline for activation, retention, reliability and support feedback before paid acquisition. Fix the largest real problem first.
