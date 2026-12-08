# Summit Charge — static site

Single-file static site (`index.html`) for summitcharge.ca. No build step, no framework — just HTML/CSS, deployed from GitHub to AWS via S3 (private bucket) + CloudFront (CDN + HTTPS) using GitHub Actions and OIDC (no AWS access keys stored anywhere).

## 1. Push this to GitHub

```bash
cd summit-charge-site
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/summit-charge-site.git
git push -u origin main
```

## 2. Create the S3 bucket (private — not "static website hosting" mode)

```bash
aws s3api create-bucket \
  --bucket <YOUR_BUCKET_NAME> \
  --region <YOUR_AWS_REGION> \
  --create-bucket-configuration LocationConstraint=<YOUR_AWS_REGION>

aws s3api put-public-access-block \
  --bucket <YOUR_BUCKET_NAME> \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

Keep the bucket fully private. CloudFront reaches it through Origin Access Control (OAC), not a public bucket policy — this is the current AWS-recommended pattern (the older "S3 static website hosting + public bucket" approach is deprecated for anything production-facing).

## 3. Request an SSL cert for your domain (must be in us-east-1 for CloudFront)

```bash
aws acm request-certificate \
  --domain-name summitcharge.ca \
  --subject-alternative-names www.summitcharge.ca \
  --validation-method DNS \
  --region us-east-1
```

Validate it (add the CNAME record ACM gives you to your DNS), then wait for `Status: ISSUED`.

## 4. Create the CloudFront distribution

Easiest done once in the console (S3 origin → pick the bucket → "Origin access control settings (recommended)" → create new OAC → attach your ACM cert → add `summitcharge.ca` and `www.summitcharge.ca` as alternate domain names → default root object `index.html`). Note the **Distribution ID** — you need it below.

After creating it, apply the bucket policy so only this distribution can read the bucket:

```bash
# fill in aws/bucket-policy.json with your bucket name, account ID, and distribution ID first
aws s3api put-bucket-policy \
  --bucket <YOUR_BUCKET_NAME> \
  --policy file://aws/bucket-policy.json
```

## 5. Point DNS at CloudFront

In Route 53 (or wherever summitcharge.ca is registered), add an ALIAS (or CNAME if not Route 53) from `summitcharge.ca` and `www.summitcharge.ca` to the CloudFront distribution's domain name (`xxxxxxxxxxxxx.cloudfront.net`).

## 6. Set up GitHub → AWS OIDC (no long-lived keys)

```bash
# one-time per AWS account: register GitHub as an OIDC provider
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com \
  --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1

# fill in aws/trust-policy.json with your account ID + github username first
aws iam create-role \
  --role-name summit-charge-deploy \
  --assume-role-policy-document file://aws/trust-policy.json

# fill in aws/deploy-permissions-policy.json with your bucket name, account ID, distribution ID first
aws iam put-role-policy \
  --role-name summit-charge-deploy \
  --policy-name summit-charge-deploy-permissions \
  --policy-document file://aws/deploy-permissions-policy.json
```

## 7. Fill in the placeholders

In `.github/workflows/deploy.yml`, `aws/trust-policy.json`, `aws/deploy-permissions-policy.json`, `aws/bucket-policy.json` — replace every `<YOUR_...>` placeholder with your real account ID, region, bucket name, GitHub username, and CloudFront distribution ID.

## 8. Push to `main`

GitHub Actions runs on every push to `main`: syncs `index.html` (and any assets you add, like `qr-code.png`) to S3, then invalidates the CloudFront cache so changes show up immediately instead of waiting out the CDN TTL.

## Before you go live

- `index.html` references `qr-code.png` — generate a real QR code pointing at `https://summitcharge.ca` and drop it in this folder (same name, or update the `<img src>`).
- The services copy (roadside charging, event power, off-grid, rentals) is my best guess from the business card and logo — confirm it actually matches what Summit Charge sells before this is public.

## Simpler alternative worth considering

This S3 + CloudFront + OIDC setup is the standard "do it properly" path, but it's also the most moving parts for a one-page static site. If ongoing AWS console/CLI babysitting isn't something you want, **AWS Amplify Hosting** does steps 2–6 for you automatically from a connected GitHub repo (build, CDN, HTTPS cert, custom domain) in a few clicks, still counts as "GitHub + AWS," and costs about the same at this traffic level. Worth a look before committing to the manual route above.
