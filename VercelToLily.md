# Migrating from Vercel to LILY

**Complete Next.js Migration Guide**

## TLDR

1. Sign up to LILY and connect GitHub
2. Deploy your repo with `lly deploy` or the console
3. Copy env vars across and redeploy
4. Test on your `lilylabs.app` address
5. Point your production domain at LILY

For more details and gotchas, carry on reading.

## Introduction

Before we start it's important to understand a few concepts.
Vercel and LILY are both ways of deploying code from a git repo to servers (such as a production web server).

LILY builds apps from GitHub repositories, compiles each one to WebAssembly and runs it under its own address at `<slug>.lilylabs.app`. The supported languages and frameworks are listed in the [docs](https://docs.lilylabs.io/get-started/introduction).

The guide uses Next.js, which has a few more gotchas due to its tight integration with Vercel. If you've got another JavaScript project on Vercel, you should be able to follow along and skip the Next.js parts.

Before you start, check LILY's [current limitations](https://docs.lilylabs.io/get-started/introduction#current-limitations) for anything you rely on at Vercel, such as deploys on push, preview deployments, managed databases and CI pipelines. Plans and support options are at [lilylabs.io/pricing](https://lilylabs.io/pricing).

## 0. Pre-migration checklist

- **Check your version of Next.js**: see `package.json` and compare it with LILY's [Next.js guide](https://docs.lilylabs.io/get-started/frameworks/nextjs).
- **Check your lockfile is committed**: LILY installs dependencies with npm, pnpm or yarn, depending on the lockfile it finds.
- **Check `vercel.json`**: if it does not exist, you're not using any Vercel-specific config. If it holds redirects, rewrites or headers, plan to move them into `next.config.js` (see step 4). If it holds cron jobs, check how you will trigger them after the move.
- **Check your storage**: if your app uses a database or key-value store connected through Vercel, decide whether it stays where it is. Note its connection string for step 3.
- **Check for Vercel-only code**: `@vercel/*` packages and code that reads `VERCEL_URL`, `VERCEL_ENV` or other `VERCEL_` variables. Plan to set any values your code expects from Vercel yourself.
- **Review your Vercel dashboard settings**: Settings › Build and Deployment, Settings › Environment Variables, Settings › Domains.
- **Plan the time you'll need**: the setup itself takes a few hours. To factor in DNS delays, testing and questions to support, I'd plan for a few days (small to medium projects) to a couple of weeks (larger ones).

## 1. Preparation

- Plan the migration at the start of a sprint for larger projects
- Inform your team about the upcoming changes
- Ensure your project is in a GitHub repository (mirror it there first if it lives on GitLab or Bitbucket)
- Commit and push all pending changes
- Verify the Next.js features in use (middleware, ISR, image optimisation, API routes)
- Set up comprehensive testing
- Lower the TTL on the DNS record for your production domain a day ahead, so the switch in step 8 propagates quickly
- Read LILY's custom domain guide ([docs.lilylabs.io/get-started/guides/custom-domain](https://docs.lilylabs.io/get-started/guides/custom-domain))

## 2. Sign Up and Create a New Project on LILY

1. Go to [platform.lilylabs.io](https://platform.lilylabs.io) and create an account (email, Google or GitHub)
2. Connect your GitHub account. LILY needs the connection to read private repositories
3. Deploy, with the CLI or the console:

   **CLI.** Install `lly` and sign in (on Windows, see the install options in the docs):

   ```sh
   curl -fsSL https://get.lilylabs.io/install.sh | sh
   lly login
   ```

   Then run this in a clone of your repository:

   ```sh
   lly deploy
   ```

   No flags are needed. `lly` uses the checked-out branch, shows the apps it detected and asks for any empty values. `--ref` deploys another branch, tag or commit, and `--apps` picks apps in a monorepo.

   **Console.** Start a new project, pick the repository, choose the branch and the apps, review the variables and ports, then deploy.

4. LILY detects Next.js by the `next` dependency in `package.json`. Next.js apps need no port setting and are public by default
5. When the build is done, LILY gives you an address such as `https://copperfox.lilylabs.app`

The first build may run without your environment variables: empty variables do not block a deploy, and step 3 adds them. If your build fails without them, fill them in when `lly` or the console asks for values, then deploy again.

## 3. Migrate Environment Variables

LILY keeps one set of environment variables per app. There are no separate Production, Preview and Development scopes as on Vercel, so copy your production values.

1. Export the production values from Vercel, either from **Settings › Environment Variables** or with the Vercel CLI ([vercel.com/docs/cli/env](https://vercel.com/docs/cli/env)):

   ```sh
   vercel env pull .env.production --environment=production
   ```

   Remove any `VERCEL_` entries from the file, and don't commit it.

2. Add them to LILY:
   - **Console**: open the app, select the **Environment** tab, select **Bulk edit** and paste one `KEY=value` per line
   - **CLI**:

     ```sh
     lly env <slug> push .env.production
     lly env <slug> set NEXT_PUBLIC_SITE_URL=https://www.example.com
     ```

3. Apply them. A running app keeps the values it was started with, so redeploy:

   ```sh
   lly redeploy <slug>
   ```

   In the console, the **Environment** tab offers **Redeploy** after saving.

A few things to know:

- Some variables, such as tokens, keys and database URLs, are treated as secrets and their values are not shown again after saving.
- `NEXT_PUBLIC_` variables are built into the client bundle by Next.js, so they need to be set before the build. Redeploy after changing them.

Details: [docs.lilylabs.io/get-started/guides/environment-variables](https://docs.lilylabs.io/get-started/guides/environment-variables)

## 4. Migrate Build, Redirects, Rewrites, Headers

There is no build command to configure. LILY detects the app, installs dependencies according to the lockfile and builds it.

If you want the deploy settings in the repository, `lly deploy --save` writes them to a `lily.toml` in the project root, so the next deploy needs no flags. For an app in the repository root it looks like this:

```toml
[project]
name = "my-app"

[apps."."]
name = "web"

[apps.".".env]
NEXT_PUBLIC_SITE_URL = "https://www.example.com"
STRIPE_SECRET_KEY = { secret = true }  # not sent; the value is set on LILY
```

`lily.toml` holds apps, variables, ports and connections between apps ([docs.lilylabs.io/cli/lily-toml](https://docs.lilylabs.io/cli/lily-toml)). For the redirects, rewrites and headers in `vercel.json`, the portable option is to move them into the `redirects()`, `rewrites()` and `headers()` functions in `next.config.js`, and test each one on the `lilylabs.app` address.

## 5. Migrate Serverless/Edge Functions

There are no separate functions to set up. LILY builds the whole Next.js app, API routes included, as one app.

The app is compiled to WebAssembly. If a route cannot be compiled, the build tells you, and the Node fallback in the docs covers what to do. Test middleware, ISR pages and image routes on the `lilylabs.app` address before you switch the domain.

Details: [docs.lilylabs.io/cli/app#fallback](https://docs.lilylabs.io/cli/app#fallback)

## 6. Add Domain

1. In LILY: open the app and select the **Domains** tab, or use the CLI:

   ```sh
   lly domain <slug> add www.example.com
   ```

   It prints two DNS records: a `CNAME` that points `www.example.com` at `<slug>.lilylabs.app` (routing), and a `TXT` record at `_lily-verify.www.example.com` (ownership).

2. Note both records. You create them in step 8, because changing the `CNAME` moves your live traffic
3. If your domain's DNS is hosted on Vercel, you can create the records there, or move your DNS to another provider first
4. A bare domain such as `example.com` only works if your DNS provider supports `ALIAS` records or CNAME flattening. Otherwise serve the app on `www` and redirect the bare domain at your DNS provider. Wildcard domains are not supported
5. HTTPS certificates are issued automatically. The domain moves from **Pending** to **Verified** to **Active**

## 7. Test Thoroughly

Test on the app's own address, for example `https://copperfox.lilylabs.app`.

- Click through your main pages and request each API route
- Test middleware, ISR pages and images in particular
- Add the `lilylabs.app` address to your auth provider's allowed callback URLs if you sign in during testing
- Follow the app's output with `lly attach <slug>`, and read the build log with `lly attach <slug> --build`. In the console, both are on the app's **Log** tab

Details: [docs.lilylabs.io/get-started/guides/logs](https://docs.lilylabs.io/get-started/guides/logs)

## 8. Go Live and Clean Up

1. Create the `TXT` record and change the `CNAME` for your domain to `<slug>.lilylabs.app`, exactly as `lly domain` printed them. No nameserver change is needed
2. Whilst DNS propagates, you can check it with `dig CNAME www.example.com +short` or [https://www.whatsmydns.net/](https://www.whatsmydns.net/)
3. Check the domain until it is **Active**: `lly domain <slug> check www.example.com`, or **Check** on the **Domains** tab
4. Test thoroughly after DNS propagation
5. Update TTL settings if needed (to old values)
6. To ship new changes, run `lly deploy` in the repo or select **Redeploy** in the console ([docs.lilylabs.io/get-started/fundamentals/deployments](https://docs.lilylabs.io/get-started/fundamentals/deployments)). To roll back a bad deploy, redeploy an earlier tag or commit with `lly redeploy <slug> --ref <tag-or-commit>` ([docs.lilylabs.io/get-started/guides/redeploy](https://docs.lilylabs.io/get-started/guides/redeploy))
7. Keep the Vercel project until the domain is Active on LILY and verified. If something goes wrong before then, point the `CNAME` back to Vercel
8. Once verified, you can pause or delete the Vercel project

## What LILY Does With a Next.js App

- **Detection:** `next` in `package.json`
- **Dependencies:** installed with npm, pnpm or yarn, depending on the lockfile
- **Build:** each app is compiled to WebAssembly
- **Routes that cannot be compiled:** see the Node fallback in the docs
- **Port:** none needed; the app is public at `https://<slug>.lilylabs.app`

For the most up-to-date information, refer to [LILY's Next.js guide](https://docs.lilylabs.io/get-started/frameworks/nextjs) and the [LILY docs](https://docs.lilylabs.io).
