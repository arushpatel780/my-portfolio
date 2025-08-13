My Portfolio Website
This repository contains the source code for my personal portfolio website. It showcases my projects, achievements, and gallery of event and hackathon photos. The website is hosted on AWS S3 with CloudFront for global delivery and HTTPS support. The deployment process is automated using Terraform and GitHub Actions.

Features
Static Website Hosting: Fully hosted on AWS S3.

Global Delivery: Fast content delivery using CloudFront CDN.

HTTPS Enabled: Secure browsing with HTTPS.

Automated Deployment: Updates are automatically deployed to S3 via GitHub Actions.

Gallery Section: Showcases event and hackathon photos.

Responsive Design: Works on desktop and mobile devices.

Project Structure
bash
Copy code
D:\My_Portfolio_Website
│
├─ site/                  # All website files (HTML, CSS, images)
│   ├─ index.html
│   ├─ error.html
│   ├─ Gallery1.jpg
│   └─ ...
├─ terraform/             # Terraform configuration for S3 & CloudFront
│   ├─ main.tf
│   ├─ outputs.tf
│   └─ provider.tf
└─ .github/               # GitHub Actions workflow
    └─ workflows/deploy.yml
Deployment
Terraform provisions the S3 bucket and CloudFront distribution.

GitHub Actions automatically deploys the site/ folder to S3 and invalidates the CloudFront cache when changes are pushed to the main branch.

How to Update
Make changes to the website in the site/ folder.

Commit your changes:

bash
Copy code
git add site/*
git commit -m "Update portfolio"
git push
The changes will be automatically deployed to S3 via GitHub Actions.

Technologies Used
HTML, CSS, JavaScript

AWS S3 & CloudFront

Terraform

GitHub Actions

Author
Arush Patel – GitHub
