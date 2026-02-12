# Lab

In this lab, you're setting up a storage space (bucket) on Amazon's servers where you can store files, then learning how to encrypt those files in different ways. First, you'll upload a file and let Amazon automatically encrypt it with their own key that they manage for you. Then you'll create your own encryption key using Amazon's key management tool and use that to encrypt another file you upload. The main point is to see the difference between letting Amazon handle all the encryption behind the scenes versus having more control by using your own key—though in both cases, Amazon still does the actual encrypting and has access to decrypt if needed. You're basically comparing two flavors of Amazon handling your file security.

## Create an S3 bucket

### Config

Keep all selections default

<img width="940" height="186" alt="image" src="https://github.com/user-attachments/assets/5d75a692-da89-4d02-809c-454f16eda708" />

**Cloud Service managed keys:** The storage service (e.g. S3) creates and manages the keys used for encryption. The client has no control over the keys - but they are assured that their data is encrypted at rest. This is now the default for S3

### Upload a small file

Select the bucket > Upload > Add files > Upload

## Create a Customer Managed Key in KMS

A customer managed key in **KMS** is an encryption key that you create and control yourself through Amazon's **key management service**, giving you the ability to set usage policies, revoke access, and decide who can use it. Amazon still stores and has access to this key (unlike client-side encryption where only you have the key), but you have much more control over it compared to Amazon just managing everything automatically.

### Steps

#### Access

<img width="712" height="132" alt="image" src="https://github.com/user-attachments/assets/9d89994e-0de9-40c2-915a-e710760bca20" />

#### Creating the Key

* Create a key > Key Type: Symmetric > Key Usage: Encrypt and Decrypt > Next
* Add an Alias > Next

**Add these Key Administrators**

<img width="1145" height="375" alt="image" src="https://github.com/user-attachments/assets/d23726a8-a110-4a8c-8a93-298738ef35f8" />

* **vocareum:** The main administrative role that runs your AWS Academy Learner Lab environment and needs access to manage your key for lab operations
* **voclabs:** A secondary lab role that handles various lab functions and needs permission to work with your encryption key during lab activities
* **vocareum-eventbridge:** Allows automated event-based actions in the lab (like scheduled tasks or triggered processes) to use your key when needed

**Add the same roles for Key Permissions**

<img width="1176" height="457" alt="image" src="https://github.com/user-attachments/assets/099ccd91-5669-4b87-a13a-8ffc3ff7885e" />

## Use native S3 SSE (S3 Master Key) to protect a file in S3 Bucket

Amazon's S3 service will automatically encrypt the file in your bucket using a key Amazon creates and manages entirely by Amazon

**Select you're already created s3 bucket > Upload file > Add file > Properties**

<img width="1437" height="434" alt="image" src="https://github.com/user-attachments/assets/afab0265-e6de-4bc2-beb3-ca49ca5e7dab" />

## Use native AWS KMS SSE (KMS Master Key) to protect a file in S3 Bucket

This means uploading a file to your S3 bucket and having S3 encrypt it, but instead of using S3's automatic key, you're telling it to use the custom key you created in the KMS service. S3 still does the encryption work, but it's using your KMS key that you have more control over.

**Select you're already created s3 bucket > Upload file > Add file > Properties**

<img width="1429" height="711" alt="image" src="https://github.com/user-attachments/assets/08b69f37-6dfb-47b1-b650-e8faac138ff1" />









