# Lab

In this lab, you're creating your own secret encryption key on your computer using a tool called OpenSSL, then using command line commands to upload a file to your Amazon storage bucket while providing that key to encrypt the file. The key point here is that Amazon never saves your key—they only use it temporarily to encrypt your file, then forget it—so unlike the previous lab where Amazon could always decrypt your files, this time they can't. You'll test this by trying to download the file you just uploaded without providing your key (which will fail), then trying again with your key (which will work), proving that you're the only one who can access that file since you're the only one with the key.

**This is a continuation from** [[Server side Encryption (Server Provided Keys)]]

## Download the OpenSSL For Windows Binaries Zip File

```bash
brew install openssl   # For MAC
```

## Create a key that you can use to encrypt your files

```bash
openssl enc -aes-128-cbc -k secret -P
```

This will output three values: **salt**, **key**, and **iv**

**Salt:** Random data mixed with your password ("secret") to make the key generation more secure and harder to crack.  

**Key:** The actual encryption key you'll use to encrypt and decrypt your file—this is what you need to save and provide to AWS   

**IV:** Random starting data used during encryption to make your encrypted file unique, even if you encrypt the same content multiple times

> [!NOTE]
Save the **Key** to a file in a safe place for later use

## Copy a file from your computer to S3 bucket using Server-Side Encryption (SSE) with a Client key

**To upload:**

```bash
aws s3 cp /path/to/your/file s3://your-bucket-name/ --sse-c --sse-c-key your-key-value
```

* `-sse-c` says you want to use client side encryption 

### In the S3 Console, view the properties of the file you uploaded

<img width="1147" height="234" alt="image" src="https://github.com/user-attachments/assets/b06cd517-becb-4630-a3db-0f3b2ce24014" />

You should see an error under encryption settings as AWS does not have the key

## Now download one of the files (used server-side encryption) we uploaded in the previous lab

**To: Download**

```bash
aws s3 cp s3://your-bucket-name/filename /path/where/to/save
```
It should work as you have permission to the file and AWS has the decryption key

## Download the file you just uploaded using your key

```bash
aws s3 cp s3://your-bucket-name/filename /path/where/to/save --sse-c --sse-c-key your-key-value
```







