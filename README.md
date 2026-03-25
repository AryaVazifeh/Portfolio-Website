# Personal Portfolio Website

Personal resume and portfolio website — CS student at Toronto Metropolitan University, QA engineer, and incoming co-op.

Built from scratch with vanilla HTML, CSS, and JavaScript. No frameworks, no build tools, no dependencies. Deployed on AWS S3 + CloudFront with Cloudflare DNS.

---

## Live Site

[arya-v.com](https://arya-v.com)

---

## Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JS |
| Hosting | AWS S3 (static website hosting) |
| CDN | AWS CloudFront |
| DNS | Cloudflare |
| SSL | AWS Certificate Manager (ACM) |
| Contact form | Formspree |
| Fonts | Google Fonts (Instrument Serif, DM Mono, Cabinet Grotesk) |

---

## Architecture

```
User's browser
    │
    ▼ DNS lookup
Cloudflare DNS ──resolves──▶ CloudFront edge IP
    │
    ▼ HTTPS request (SSL terminated at CloudFront)
AWS CloudFront (global CDN)
    │
    ▼ cache miss only
AWS S3 bucket (origin — stores index.html, resume.pdf)
```

- **Cloudflare** handles DNS only (proxy off — CloudFront manages CDN and HTTPS)
- **CloudFront** serves cached files globally and enforces HTTPS
- **S3** is the origin — all files live here
- **ACM** provides the free SSL certificate attached to the CloudFront distribution
- **Formspree** receives contact form submissions and forwards them to email

---

## Project Structure

```
/
├── index.html        # Entire site — single file, no build step
├── resume.pdf        # Downloadable resume (linked in contact section)
└── README.md
```

---

## Sections

- **Hero** — name, role, stats, scrolling marquee
- **About** — bio, skills by category (languages, cloud, QA, finance)
- **Experience** — SOTI (upcoming co-op), Unity Health Toronto, GFC / TMU Students' Union
- **Projects** — Face Recognition Model Study, Cloud Analytics Dashboard, Bug Database, this site
- **Education** — TMU Honours BSc CS, Finance minor, GPA
- **Contact** — GitHub, LinkedIn, email, live contact form

---

## Deployment

### Upload to S3

```bash
aws s3 cp index.html s3://YOUR-BUCKET-NAME/index.html
aws s3 cp resume.pdf s3://YOUR-BUCKET-NAME/resume.pdf
```

### Invalidate CloudFront cache after updates

```bash
aws cloudfront create-invalidation \
  --distribution-id YOUR-DISTRIBUTION-ID \
  --paths "/*"
```

### AWS setup (one-time)

1. **S3** — create bucket, enable static website hosting, set public read bucket policy
2. **ACM** — request SSL cert in `us-east-1`, validate via DNS
3. **CloudFront** — point at S3 website endpoint, attach ACM cert, set default root object to `index.html`
4. **Cloudflare DNS** — CNAME records pointing domain to CloudFront URL, proxy **off** (grey cloud)

---

## Local Development

```bash
# Open directly
open index.html

# Or serve with Python
python3 -m http.server 8080
# visit http://localhost:8080
```

---

## Contact Form

Powered by [Formspree](https://formspree.io). Submissions are forwarded to email automatically.

---

## License

This project is personal and not licensed for reuse. Feel free to use it as inspiration for your own.
