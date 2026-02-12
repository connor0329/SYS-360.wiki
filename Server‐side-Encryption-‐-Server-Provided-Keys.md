# Lab

In this lab, you're setting up a storage space (bucket) on Amazon's servers where you can store files, then learning how to encrypt those files in different ways. First, you'll upload a file and let Amazon automatically encrypt it with their own key that they manage for you. Then you'll create your own encryption key using Amazon's key management tool and use that to encrypt another file you upload. The main point is to see the difference between letting Amazon handle all the encryption behind the scenes versus having more control by using your own key—though in both cases, Amazon still does the actual encrypting and has access to decrypt if needed. You're basically comparing two flavors of Amazon handling your file security.

## Create an S3 bucket

### Config

Keep all selections default

<img width="940" height="186" alt="image" src="https://github.com/user-attachments/assets/5d75a692-da89-4d02-809c-454f16eda708" />

**Cloud Service managed keys:** The storage service (e.g. S3) creates and manages the keys used for encryption. The client has no control over the keys - but they are assured that their data is encrypted at rest. This is now the default for S3