# AWS S3: Build our Own S3 Bucket

**Module:** AWS S3 – Simple Storage Service  
**Date Completed:** 1 December 2026  
**Author:** Manjiri — [GitHub Profile](https://github.com/manjiri-sonawane)

---

## What This Project Does

In this hands-on session, I learned how to create my own Amazon S3 bucket on AWS.

I created a private S3 bucket, enabled versioning, configured a lifecycle rule, and practised uploading, deleting, and restoring a file.

I also learned the importance of keeping S3 buckets private and avoiding unnecessary public access and access keys.

## Architecture / How It Works

              AWS Cloud
                  |
             Amazon S3
                  |
           Private Bucket
                  |
          ┌───────┼────────┐
          |       |        |
      Versioning  Lifecycle  Block Public
       Enabled      Rule      Access
          |
      Upload File
          |
      Delete File
          |
    Restore Previous
        Version

## Services & Tools Used

- **AWS:** Amazon S3
- **Features:** Bucket Versioning, Lifecycle Rules
- **Security:** Block Public Access
- **Other:** AWS Management Console

## Steps to Reproduce

1. Sign in to the AWS Management Console.
2. Search for S3 and open the Amazon S3 service.
3. Click **Create bucket**.
4. Enter a unique bucket name.
5. Keep the bucket private and enable Block Public Access.
6. Create the S3 bucket.
7. Open the bucket's Properties tab.
8. Enable bucket Versioning.
9. Configure a Lifecycle Rule.
10. Upload a test file to the bucket.
11. Delete the uploaded file.
12. Open the versions view and restore the previous file version.
13. Verify that the file is available again.

## Screenshot / Proof of Work

<img width="1424" height="507" alt="Screenshot 2026-12-01 at 7 33 01 PM" src="https://github.com/user-attachments/assets/83a326e1-22de-4bc8-8f73-f237a1edab3f" />
<img width="1440" height="798" alt="Screenshot 2026-12-01 at 7 34 47 PM" src="https://github.com/user-attachments/assets/2eacfd9c-455c-406f-b983-e569a599b756" />
<img width="1429" height="715" alt="Screenshot 2026-12-01 at 7 37 20 PM" src="https://github.com/user-attachments/assets/54b8981b-a50f-45c5-ae8d-6de0ab4ab378" />
<img width="1428" height="719" alt="Screenshot 2026-12-01 at 7 48 54 PM" src="https://github.com/user-attachments/assets/cb98a45e-3cdc-475a-b81d-a10322f798e7" />
<img width="1419" height="483" alt="Screenshot 2026-12-01 at 7 57 19 PM" src="https://github.com/user-attachments/assets/1d7212e9-63b9-490b-b5d8-cddb539eba94" />

## What I Learned

- Understood the basics of Amazon S3.
- Learned how to create a private S3 bucket.
- Practised enabling bucket versioning.
- Learned how lifecycle rules help manage object storage.
- Uploaded and deleted a file.
- Practised restoring a previous version of a deleted file.
- Understood the importance of keeping S3 buckets private.

## Common Mistakes to Avoid

- Always keep Block Public Access enabled when public access is not required.
- Enable versioning before testing object recovery.
- Configure lifecycle rules carefully.
- Check lifecycle rule settings before applying them to important objects.
- Never upload AWS access keys or secret credentials to GitHub.

---

*Built as part of my AWS and DevOps learning journey at [ClouderWay Academy](https://clouderway.com).*
