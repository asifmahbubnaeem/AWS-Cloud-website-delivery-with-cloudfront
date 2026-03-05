<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Website Delivery with CloudFront

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-cloudfront)

**Author:** asif naeem  
**Email:** asifnaim0123@gmail.com

---

## Website Delivery with CloudFront

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-cloudfront_1dddddwe)

---

## Introducing Today's Project!

In this project, I will demonstrate how to use cloudfront to access the S3 buckets static website for speedy access along with restricting public acceess to S3 bucket directly.

### Tools and concepts

Services I used were s3 bucket, cloudfront service. Key concepts I learnt include content delivery network (CDN), distributed caching.

### Project reflection

This project took me approximately 75 minutes. The most challenging part was enabling the index.html aas default object while setting up for cloudfront caching. It was most rewarding to see the cloudfront service is in action for our website.

I chose to do this project today because I wanted to have hands on experience of cloudfront.

---

## Set Up S3 and Website Files

I started the project by creating an S3 bucket to store our files of the webapp. I can't use CloudFront for this task because coudFront is not storage solution. It is a content delivery network that simply hosts contents those are stored somewher e else like amazon S3.

The three files that make up my website are index.html, which is the main page of the website. style.css, which contains the style of the page and script.js, which contains the functionality of the page like click events and other event related functions.

I validated that my website files work by opening the html file in the browser

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-cloudfront_qgo7wcd3)

---

## Exploring Amazon CloudFront

Amazon CloudFront is a content delivery network, which means it speeds up the distribution of our static and dynamic web content, such as html, css, js and image files.  Businesses and developers use CloudFront because it caches the websites so that this can be accessed more quickly.

To use Amazon CloudFront, you set up distributions, which are for single website. I set up a distribution for the origin is our S3 bucket.

My CloudFront distribution's default root object is that would be shown by deault in case of unavailabity of any contents from s3 bucket.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-cloudfront_qgo7wcdt)

---

## Handling Access Issues

When I tried visiting my distributed website, I ran into an access denied error because cloudfront waas not given access permission to S3 bucket, and by default S3 buckets are private.

My distribution's origin access settings were public.

To resolve the error, I set up origin access control (OAC). OAC is a special user for cloudfront that prevents public access to our s3 bucket contents. But still can be accessed through cloudfront.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-cloudfront_egrhntyu)

---

## Updating S3 Permissions

Once I set up my OAC, I still needed to update my bucket policy because s3 bucket should explicitly grant the OAC access permission.

Creating an OAC automatically gives me a policy I could copy, which grants the permission from S3 bucket.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-cloudfront_eg98ntyu)

---

## S3 vs CloudFront for Hosting

For my project extension, I'm comparing the static website performance with the cloudfront distributed website. I initially had an error with static website hosting because I need to update one property of the s3 bucket that restricts all public access.

I tried resolving this by allowing all public access. I still ran into an error because I have not updated the bucket policy which still restricts to access the bucket objects.

I could finally see my S3 hosted website when I have updated the bucket policy as follows:

{
    "Sid": "PublicReadGetObject",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::asifwork-s3/*"
}

This worked because it allows to access the s3 objects from public request.

Compared to the permission settings for my CloudFront distribution, using S3 meant more easy than cloudfront setup. I preferred cloudfront for adding more security.

---

## S3 vs CloudFront Load Times

Load time means the time required to load the contents of our website. The load times for the CloudFront site were faster than the S3 site because the in case of cloudfront' cdn cache data travels a much shorter distance from an edge location to the end user.

A business would prefer CloudFront when it require a speedy response while S3 static website hosting might be sufficient when a delayed response would not bother the user , in case of a personal blogging site.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-cloudfront_12verpuh)

---

---
