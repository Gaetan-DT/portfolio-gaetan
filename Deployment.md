# Deployment Guide

## Overview

| Service | Role |
|---|---|
| Cloudflare Pages | Hosts the static site + SSL |
| OVH | Domain registrar — DNS + root redirect |

Target URLs:
- **Live site**: `https://gaetan.detoffoli.fr`
- **Root redirect**: `detoffoli.fr` → `https://gaetan.detoffoli.fr` (301)

---

## Step 1 — Deploy on Cloudflare Pages

1. Go to [Cloudflare Pages](https://pages.cloudflare.com) and log in (create a free account if needed)
2. Click **Create a project** → **Connect to Git**
3. Select the `portfolio-gaetan` GitHub repository
4. Build settings:
   - **Framework preset**: None
   - **Build command**: *(leave empty)*
   - **Build output directory**: `/` (root)
5. Click **Save and Deploy**
6. Wait for the deployment to complete — Cloudflare will provide a URL like `portfolio-gaetan.pages.dev`

> Keep this `*.pages.dev` URL — you will need it in Step 2.

---

## Step 2 — Add custom domain in Cloudflare Pages

1. In your Cloudflare Pages project, go to **Custom domains**
2. Click **Set up a custom domain**
3. Enter `gaetan.detoffoli.fr`
4. Cloudflare will display a CNAME record to add — copy it

---

## Step 3 — Configure DNS at OVH

Log in to the [OVH Control Panel](https://www.ovh.com/manager) and go to your domain `detoffoli.fr`.

### Add CNAME for the subdomain

Navigate to **DNS Zone** and add the following record:

| Type | Subdomain | Target | TTL |
|---|---|---|---|
| CNAME | `gaetan` | `portfolio-gaetan.pages.dev` | 3600 |

> Use the exact `*.pages.dev` URL provided by Cloudflare in Step 2.

### Add the root redirect

Navigate to **Redirections** (not DNS Zone) and create:

| Type | Source | Destination |
|---|---|---|
| 301 Permanent | `detoffoli.fr` | `https://gaetan.detoffoli.fr` |

> Use OVH's built-in web redirect feature — no extra DNS record needed for this.

---

## Step 4 — Verify

DNS propagation can take a few minutes up to 24 hours.

Check that:
- [ ] `https://gaetan.detoffoli.fr` loads the site with a valid SSL certificate
- [ ] `http://detoffoli.fr` redirects to `https://gaetan.detoffoli.fr`
- [ ] `https://detoffoli.fr` redirects to `https://gaetan.detoffoli.fr`

---

## Subsequent deployments

Every `git push` to the `main` branch automatically triggers a new deployment on Cloudflare Pages. No manual action required.