# aarrho Marketplace

A static e-commerce website deployed on AWS with a custom domain and HTTPS.

🌐 **Live site: [www.aarho.com](https://www.aarho.com)**

---

## What I deployed

A single-page e-commerce storefront hosted entirely on AWS — no servers, no monthly cost.

---

## AWS Services used

| Service | Purpose |
|---------|---------|
| Amazon S3 | Stores and serves the static website file |
| S3 Bucket Policy | Grants public read access to the site |
| Amazon CloudFront | CDN — delivers the site globally with HTTPS |
| AWS Certificate Manager (ACM) | Free SSL/TLS certificate for the custom domain |
| DNS (CNAME) | Points aarho.com to the CloudFront distribution |

---

## Deployment steps

**1. S3 bucket setup**
- Created bucket `aarho` in `us-east-1`
- Enabled Static Website Hosting with `index.html` as the index document
- Disabled Block Public Access
- Applied a bucket policy to allow public `s3:GetObject`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::aarho/*"
    }
  ]
}
```

**2. File upload**
- Uploaded `index.html` via the S3 console

**3. CloudFront distribution**
- Created a CloudFront distribution (Free plan)
- Set the S3 website endpoint as the origin
- Price class: All edge locations

**4. SSL certificate**
- Requested a certificate in ACM covering `aarho.com` and `www.aarho.com`
- Validated via DNS (CNAME records)
- Status: ✅ Issued

**5. Custom domain**
- Added `aarho.com` and `www.aarho.com` as alternate domain names on CloudFront
- Attached the ACM certificate
- Security policy: TLSv1.2_2021
- Added CNAME DNS record pointing to the CloudFront distribution

---

## Result

- ✅ Site live at https://www.aarho.com
- ✅ HTTPS enforced
- ✅ Globally distributed via CloudFront
- ✅ $0/month infrastructure cost

---

*Deployed as part of a Cloud computing internship at Skillinfytech.*
