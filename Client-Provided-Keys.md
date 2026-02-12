# Lab

In this lab, you're creating your own secret encryption key on your computer using a tool called OpenSSL, then using command line commands to upload a file to your Amazon storage bucket while providing that key to encrypt the file. The key point here is that Amazon never saves your key—they only use it temporarily to encrypt your file, then forget it—so unlike the previous lab where Amazon could always decrypt your files, this time they can't. You'll test this by trying to download the file you just uploaded without providing your key (which will fail), then trying again with your key (which will work), proving that you're the only one who can access that file since you're the only one with the key.

**This is a continuation from** [[Server side Encryption (Server Provided Keys)]]