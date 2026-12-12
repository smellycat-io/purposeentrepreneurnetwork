# Purpose Entrepreneur Network

Website for **purposeentrepreneurnetwork.com**, a program of the
[Purpose Investor Network](https://purposeinvestornetwork.org/).

## Structure

- `site/`: the static site (plain HTML/CSS, no build step)
  - `index.html`, `about.html`, `think-tanks.html`, `mentoring.html`, `events.html`,
    `podcasts.html`, `join.html`, `support.html`
  - `styles.css`: shared styles (Oswald headings, Inter body, PEN teal `#007C85`)
  - `imgs/logos/`, `imgs/photos/`: logo lockup, pen illustration, stock photos (Pexels)
  - favicons + `site.webmanifest` at the root
- `.github/workflows/deploy.yml`: deploys `site/` to S3 and invalidates CloudFront on push to `main`

## Hosting (same stack as PIN)

S3 (private bucket, CloudFront OAC) → CloudFront (ACM cert in us-east-1) → Cloudflare DNS
(DNS-only, not proxied). Domain registered at Namecheap, nameservers pointed to Cloudflare.

### GitHub secrets

| Secret | Value |
|---|---|
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | deploy user with S3 write on the bucket + `cloudfront:CreateInvalidation` |
| `AWS_S3_BUCKET` | `purposeentrepreneurnetwork.com` |
| `CLOUDFRONT_DISTRIBUTION_ID` | the PEN distribution's ID |

Until these are set, the deploy workflow skips with a notice instead of failing.

## Still to do

- Forms (waitlist, donor waitlist, email signups) are front-end only; wire them to an API
  (PIN uses `/api/subscribe` on Lambda + API Gateway).
- Fill placeholders: event date/time, podcast descriptions and show art, education topics.
