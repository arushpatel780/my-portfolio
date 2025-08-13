# My Portfolio Website

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

This is the source code for my personal **portfolio website**, showcasing my projects, achievements, and gallery of event/hackathon photos. The website is hosted on **AWS S3** with **CloudFront** for global delivery and HTTPS. Deployment is automated via **Terraform** and **GitHub Actions**.

---

## 🌟 Features

- **Static Website Hosting:** Fully hosted on AWS S3  
- **Global Delivery:** Fast loading with CloudFront CDN  
- **HTTPS Enabled:** Secure browsing  
- **Automated Deployment:** GitHub Actions syncs changes to S3 automatically  
- **Gallery Section:** Event and hackathon photos  
- **Responsive Design:** Works on both desktop and mobile  

---

## 🗂 Project Structure
My_Portfolio_Website/
│
├─ site/ # Website files (HTML, CSS, images)
│ ├─ index.html
│ ├─ error.html
│ ├─ Gallery1.jpg
│ └─ ...
├─ terraform/ # Terraform configs for S3 & CloudFront
│ ├─ main.tf
│ ├─ outputs.tf
│ └─ provider.tf
└─ .github/ # GitHub Actions workflow
└─ workflows/deploy.yml


---

## 🚀 Deployment

- **Terraform:** Provisions S3 bucket & CloudFront distribution  
- **GitHub Actions:** Automatically deploys `site/` folder to S3 and invalidates CloudFront cache on push to `main`  

---

## ✏️ How to Update

1. Make changes in the `site/` folder  
2. Stage and commit changes:

```bash
git add site/*
git commit -m "Update portfolio"
git push

GitHub Actions will automatically deploy updates to S3

💻 Technologies Used
HTML, CSS, JavaScript
AWS S3 & CloudFront
Terraform
GitHub Actions

👤 Author
Arush Patel – GitHub
