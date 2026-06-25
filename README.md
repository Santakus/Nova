# ☁️ AWS S3 Static Website Hosting Project

> **Project:** Hosting a Static Website on Amazon S3
> **Platform:** Amazon Web Services (AWS)
> **Service Used:** Amazon S3 (Simple Storage Service)

---

# Project Overview

The purpose of this project was to learn how to host a static website using Amazon S3. During this practical exercise, I created an S3 bucket, configured the required permissions, enabled Static Website Hosting, uploaded website files, and successfully deployed a TemplateMo website to the cloud.

This project demonstrates the fundamental concepts of cloud storage, website hosting, and access management using AWS.

---

# Project Implementation

## 🔹 Step 1: Search for a Website Template

The first step was to search for a free website template. I visited the TemplateMo website using my web browser and selected a responsive website template that would be used for this project.

The template was downloaded and extracted to my local computer before uploading it to AWS.

![step 1](images/img11.png)
---

## 🔹 Step 2: Sign in to AWS

After preparing the website files, I signed in to my AWS Management Console using my AWS account credentials.

The AWS Console provides access to all AWS cloud services, including Amazon S3, EC2, IAM, Lambda, and many others.

![step 2](images/img22.png)

---

## 🔹 Step 3: Open Amazon S3

Inside the AWS Management Console, I searched for **Amazon S3** using the search bar and opened the service.

Amazon S3 is an object storage service used to store files such as images, videos, documents, backups, and static website content.

![Step 3](images/img3.png)

---

## 🔹 Step 4: Create an S3 Bucket

I clicked the **Create Bucket** button and created a new bucket named:

`s3practically`

The bucket name must be globally unique because Amazon S3 does not allow duplicate bucket names across AWS.

After entering the bucket name, I accepted the default configuration and successfully created the bucket.

---

## 🔹 Step 5: Configure Bucket Permissions

Once the bucket was created, I opened the **Permissions** tab.

This section is responsible for controlling who can access the bucket and its contents.

I reviewed the Block Public Access settings and prepared the bucket for public website hosting.

---

## 🔹 Step 6: Create and Apply a Bucket Policy

To make the website publicly accessible, I created a Bucket Policy.

The policy grants public read access (GetObject permission) to all website files stored inside the bucket.

Without this configuration, visitors would receive an **Access Denied** message when trying to access the website.

After validating the policy, I saved the changes successfully.

![Step 6](images/img3.png)

---

## 🔹 Step 7: Open the Properties Tab

After configuring the permissions, I navigated to the **Properties** tab.

The Properties section contains additional bucket features such as Versioning, Encryption, Event Notifications, and Static Website Hosting.

---

## 🔹 Step 8: Enable Static Website Hosting

Within the Properties page, I enabled the **Static Website Hosting** feature.

This configuration allows Amazon S3 to serve the files stored inside the bucket as a public website over the internet.

---

## 🔹 Step 9: Configure the Index Document

After enabling Static Website Hosting, I specified:

`index.html`

as the default index document.

This file serves as the homepage of the website whenever users visit the S3 website endpoint.


---

## 🔹 Step 10: Upload Website Files

Finally, I uploaded all the website files from the TemplateMo project (**templatenovapay**) into the S3 bucket.

The uploaded files included HTML, CSS, JavaScript, images, fonts, and other assets required for the website to function correctly.

Once the upload process was completed, the website became available through the S3 Static Website Hosting endpoint.

![Step 10](images/img5.png)

---

# Project Result

The project was completed successfully.

The TemplateMo website was deployed on Amazon S3 and became publicly accessible through the Static Website Hosting URL.

This practical exercise provided hands-on experience with cloud storage, website deployment, bucket policies, and AWS cloud services.

![step 10](images/img8.png)

---

# Project Architecture

```text
              User
                │
                ▼
           Internet
                │
                ▼
     Amazon S3 Bucket (s3practically)
                │
                ▼
   Static Website Hosting Enabled
                │
                ▼
      HTML • CSS • JavaScript Files
                │
                ▼
        Website Accessible Online
```

---

# Skills Demonstrated

* ☁️ Amazon S3
* 🌐 Static Website Hosting
* 🔐 Bucket Policy Configuration
* 📁 Cloud Storage Management
* 🌍 Public Website Deployment
* 🖥️ AWS Management Console
* 📄 HTML, CSS & JavaScript
