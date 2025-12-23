# Static Website Hosting using AWS S3 & CloudFront

## Project Overview
This project demonstrates hosting a static website on Amazon S3 and delivering it globally using Amazon CloudFront. Route 53 configuration was explored for custom domain routing.

## AWS Services Used
- Amazon S3 – Static website hosting
- Amazon CloudFront – Content Delivery Network (CDN)
- Amazon Route 53 – Domain and DNS management (partial)
- AWS Certificate Manager – SSL (explored)

## Architecture
User → CloudFront → S3

## Implementation Steps
1. Created an S3 bucket and uploaded static website files
2. Enabled static website hosting on S3
3. Configured public access using bucket policy
4. Created a CloudFront distribution with S3 as origin
5. Verified website access using CloudFront domain
6. Explored Route 53 hosted zone and DNS records
7. Documented architecture and deployment steps

## Notes
- Route 53 and SSL configuration were explored but not finalized to avoid billing and DNS conflicts.
- AWS resources can be deleted without affecting this GitHub project.

## Author
Rutuja Dipak Bankar
