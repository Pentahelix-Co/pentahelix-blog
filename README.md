# Pentahelix Blog Content

Posts for [pentahelix.co/blog](https://pentahelix.co/blog). The website (`pentahelix-landing`) reads this repo through the GitHub API and caches every page. When you push to `main`, a webhook refreshes the cache. **New and edited posts go live within seconds of the push, without redeploying the website.**

```
posts/<slug>.md      one file per post; the filename is the URL slug
docs/seo-guide.md    how to pick topics, write, and optimise a post (read this first)
```

Images do not go in this repo. They live in the `penta-website` Cloudflare R2 bucket, under `blog/`.

---

## Publishing a new post

### 1. Pick the slug

The filename becomes the URL: `posts/cara-menghitung-hpp-umkm.md` → `/blog/cara-menghitung-hpp-umkm`. Use lowercase words joined by hyphens, and include the main keyword. **Never rename a file after publishing.** Old links would break.

### 2. Write the post

Create `posts/<slug>.md`. Copy the frontmatter from an existing post and change the values:

```markdown
---
title: Cara Menghitung HPP untuk UMKM, Lengkap dengan Contoh
seoTitle: 'Cara Menghitung HPP UMKM: Rumus & Contoh'
description: Panduan menghitung harga pokok produksi untuk usaha kecil.
seoDescription: Cara menghitung HPP UMKM langkah demi langkah, lengkap dengan rumus dan contoh perhitungan kedai kopi.
date: 2026-12-10
category: Panduan UMKM
cover: blog/barista-kedai-kopi-hpp-umkm.jpg
coverWidth: 1600
coverHeight: 1067
coverAlt: Barista menyiapkan kopi di balik meja kedai
tags: [UMKM, Keuangan UMKM]
keywords: [cara menghitung HPP, rumus HPP, HPP UMKM]
---

Isi artikel dalam Markdown...
```

All fields, and which ones are required, are listed in [docs/seo-guide.md §7](docs/seo-guide.md#7-frontmatter-reference). The structure and writing style are in §5 and §6 of the same guide.

### 3. Upload the cover image

1. Resize and compress the image to a JPG of about 1600 px wide and under 200 KB (see [seo-guide §8](docs/seo-guide.md#8-images)). Name it after its content and keyword, for example `pemilik-umkm-membuat-laporan-keuangan.jpg`.
2. Note its pixel size for `coverWidth` and `coverHeight`. One way: `file my-image.jpg`.
3. Upload it to the `penta-website` bucket under `blog/`:
   - **Cloudflare dashboard:** R2 → `penta-website` → open the `blog/` folder → Upload.
   - **Command line (rclone):** set up the remote once (ask the team for the R2 keys):
     ```bash
     rclone config create r2 s3 provider=Cloudflare \
       access_key_id=<KEY> secret_access_key=<SECRET> \
       endpoint=https://ed65f8e042514bf5820c6e88a78c76e6.r2.cloudflarestorage.com no_check_bucket=true
     ```
     Then upload each image:
     ```bash
     rclone copy my-image.jpg r2:penta-website/blog/
     ```
4. In the frontmatter, set `cover: blog/my-image.jpg`. Leave out the domain; the website adds it.

Images inside the post body work the same way: `![Alt text](blog/my-other-image.jpg)`. A full `https://` URL also works.

**Upload the image before you push the post.** If you don't, the post will go live showing a broken image.

### 4. Preview locally (optional, recommended)

Clone this repo next to `pentahelix-landing`, then in `pentahelix-landing` run:

```bash
BLOG_CONTENT_DIR=../pentahelix-blog pnpm dev
```

Open `http://localhost:3000/blog/<slug>`. In this mode the site reads posts from your local folder, so you can check drafts before pushing anything.

### 5. Publish

```bash
git add posts/<slug>.md
git commit -m "add: <slug>"
git push
```

That's it. The push triggers the webhook, and the post appears on `/blog`, on the homepage (if it is the newest or `featured`), and in the sitemap. Then work through [seo-guide §12](docs/seo-guide.md#12-after-publishing), which includes adding links from 1–2 older posts.

## Editing or deleting a post

- **Edit:** change the file, set `updated: YYYY-MM-DD` if the change matters to readers, and push.
- **Delete:** remove the file and push. The URL will return 404. If the post had traffic, ask a developer to add a redirect in `pentahelix-landing`.

## If a change doesn't show up

1. Check that you pushed to `main`.
2. In GitHub, open this repo → Settings → Webhooks → Recent Deliveries. The latest delivery should show a `200` response.
3. Trigger a refresh by hand:
   ```bash
   curl -X POST "https://pentahelix.co/api/revalidate?secret=<BLOG_WEBHOOK_SECRET>"
   ```
4. As a fallback, the site re-fetches everything at least once a day.

Pages refresh with stale-while-revalidate. The first visit after a push may still show the old version while the new one is built in the background. Reload to see the new version.

---

## One-time setup (developers)

**Website environment variables** (`pentahelix-landing`, in production):

| Variable | Value |
| --- | --- |
| `BLOG_GITHUB_REPO` | `Pentahelix-Co/pentahelix-blog` |
| `BLOG_GITHUB_BRANCH` | `main` (default) |
| `BLOG_GITHUB_TOKEN` | Fine-grained token with read-only **Contents** access to this repo only. Required if the repo is private; recommended either way to avoid rate limits. |
| `BLOG_ASSETS_URL` | Public URL of the `penta-website` bucket, without a trailing slash, e.g. `https://assets.pentahelix.co` |
| `BLOG_WEBHOOK_SECRET` | A random string, e.g. `openssl rand -hex 32` |

**R2:** turn on public access for `penta-website`, preferably through a custom domain. That domain is `BLOG_ASSETS_URL`.

**GitHub webhook** (this repo → Settings → Webhooks → Add webhook):

- Payload URL: `https://pentahelix.co/api/revalidate`
- Content type: `application/json`
- Secret: the same value as `BLOG_WEBHOOK_SECRET`
- Events: just the push event
