# ✈️ Velo.LHR — Serverless AWS PWA

> Airport Area Hotel & Transport Guide (Heathrow Region)

A live Progressive Web App (PWA) that helps travellers find hotels, airlines, and transport options near Heathrow Airport.

🔗 **[Live Demo](https://velo.lhr.velosights.com)**

![Velo.LHR Live App](docs/43-live-velo-lhr-app.png)

## ⚠️ Disclaimer
**Velo.LHR is not affiliated with Heathrow Airport Limited.** "Heathrow" is used strictly as a geographic reference.

---

## ☁️ Cloud Architecture & DevOps

A fully deployed serverless cloud project using modern AWS practices.
Built with AI-assisted development; architecture, IAM and deployment designed and operated by me.

```mermaid
flowchart LR
  A[git push to main] --> B[GitHub Actions: deploy.yml]
  B --> C[AWS S3 bucket]
  B --> G[CloudFront cache invalidation]
  C --> D[CloudFront CDN]
  F[AWS Certificate Manager] --> D
  D --> E[velo.lhr.velosights.com]
```

*   **Hosting:** Amazon S3 (static website files)
*   **CDN & HTTPS:** Amazon CloudFront + AWS Certificate Manager (ACM) on a custom domain
*   **Security:** AWS IAM credentials stored as encrypted GitHub Actions secrets (nothing hardcoded in the repository), with a bucket-scoped policy
*   **CI/CD:** GitHub Actions (automated deployment and cache invalidation on every push to `main`)
*   **Frontend:** Vanilla JS, Service Workers (offline-first), IndexedDB

Architecture notes: see [ARCHITECTURE.md](ARCHITECTURE.md).

---

## 🚧 Challenges Solved

1. **Secrets handling:** AWS credentials are kept only in encrypted GitHub Actions secrets and never committed to the repository.
2. **S3 permissions:** Hit an `AccessDenied` error during deployment. Resolved it by fine-tuning the IAM policy so the pipeline gets only the S3 and CloudFront permissions it needs, scoped to the `velo-lhr-prod` bucket and its distribution.
3. **Cache invalidation:** Configured the pipeline to run `aws cloudfront create-invalidation` after every deployment so users always see the latest version.
4. **PWA auto-updates:** Built a version-checking mechanism using Service Workers and a `version.json` file. The app silently updates local IndexedDB data when a user reconnects.

---

## 🛣️ Roadmap

- Replace long-lived access keys with GitHub OIDC and a short-lived IAM role
- Describe the infrastructure (S3, CloudFront, ACM, IAM) as code with Terraform
- Add CloudWatch alarms and an uptime check

---

## 📸 Project Showcase

### 1. Automated CI/CD Pipeline
*GitHub Actions building, syncing to S3, and invalidating CloudFront.*
![GitHub Actions](docs/31-github-actions-deploy-success.png)

### 2. Serverless Hosting (S3 & CloudFront)
*Files synced to the S3 bucket, served globally via CloudFront.*
![S3 Bucket](docs/32-s3-files-synced-via-github.png)

### 3. Secure HTTPS (AWS Certificate Manager)
*Custom domain secured with an Amazon-issued certificate.*
![ACM Certificate](docs/34-acm-certificate-issued.png)

### 4. The Live Application
*The final PWA running on `https://velo.lhr.velosights.com`.*
![Live Site](docs/42-velo-lhr-live-on-https.png)

---

## 📂 Project Structure

```text
velo-lhr/
├── .github/workflows/
│   └── deploy.yml          # AWS CI/CD pipeline
├── public/
│   ├── data/               # JSON data and version.json
│   ├── css/                # Styling
│   ├── js/                 # App logic & IndexedDB
│   ├── index.html
│   ├── manifest.json       # PWA config
│   └── sw.js               # Service Worker
├── scripts/
│   └── generate-version.js # Auto-update logic
├── docs/                   # AWS architecture screenshots
├── ARCHITECTURE.md
├── LICENSE
├── package.json
└── README.md
```

---

## 🚀 Local Development

1. Install dependencies:

```bash
npm install
```

2. Run locally:

```bash
npm start
```

3. Build version.json:

```bash
npm run build
```

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🤝 Connect with Me

I'm currently open to opportunities in **Cloud Operations**, **Cloud Support**, **Cloud Engineering**, and **AI Systems**.

*   💼 **LinkedIn:** [Muneer Ahmed](https://www.linkedin.com/in/muneer-ahmed-it-cloud-ai-support)
*   🌐 **Live App:** [Velo.LHR](https://velo.lhr.velosights.com)
*   🐙 **GitHub:** [@mun9uk-ship-it](https://github.com/mun9uk-ship-it)

Feel free to reach out if you have any questions about the AWS architecture or the CI/CD pipeline.
