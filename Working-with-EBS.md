# Lab

Amazon EBS (Elastic Block Store) is essentially a virtual hard drive that you attach to your EC2 virtual machines in AWS. Unlike S3 which stores individual files as objects, EBS acts like a traditional hard disk where you can install operating systems, run databases, and store data that needs to be constantly read and written to. When you shut down your EC2 instance, the EBS volume persists and keeps all your data, just like a physical hard drive would.

## Create a new EBS volume

> [!NOTE]
An instance "Lab" has already been set up for you

### How to create

EC2 > Volumes > Create volume

### Configs

<img width="768" height="605" alt="image" src="https://github.com/user-attachments/assets/3c836ef4-46d8-4966-ba5c-ef7513b994a4" />

#### Add tag

<img width="1425" height="235" alt="image" src="https://github.com/user-attachments/assets/5f5af536-c1b7-417a-a105-8e9bb830b0bc" />

## Attach the Volume to an Instance

<img width="1335" height="401" alt="image" src="https://github.com/user-attachments/assets/d0a594f8-5b5c-47aa-a695-bedccb23a028" />

<img width="1421" height="464" alt="image" src="https://github.com/user-attachments/assets/ff7e90f6-bbe5-4010-8df8-9f47d5bbae52" />


## Connect to your Instance "Lab"

<img width="1231" height="250" alt="image" src="https://github.com/user-attachments/assets/7a613ff4-8ddd-4918-ae0a-dddbdfb2405d" />


## Create and Configure your File System

### View the available storage on your Instance 

```bash
df -h
```

<img width="473" height="166" alt="image" src="https://github.com/user-attachments/assets/38aa016d-7974-4210-b587-44fb3113e1ca" />

> [!NOTE]
The output shows that the original 8GB /dev/xvda1 disk volume mounted at / which indicates that it is the root volume. It hosts the Linux operating system of the EC2 instance. 

The 1GB other volume that you attached to the Lab instance is not listed, because you have not yet created a file system on it or mounted the disk. Those actions are necessary so that Linux operating system can make use of the new storage space. You will take those actions next.

### Create an ext3 file system on the new volume

```bash
sudo mkfs -t ext3 /dev/sdf
```

* `mkfs:` "make file system" - it's the Linux command that formats a disk so it's ready to store files, like formatting a USB drive on Windows
* `-t ext3:` A type of file system format for Linux (like NTFS or FAT32 on Windows) that determines how data is organized and stored on the disk

### Create a directory for mounting the new storage volume

```bash
sudo mkdir /mnt/data-store
```

### Mount the new volume

```bash
sudo mount /dev/sdf /mnt/data-store
```

**To configure the Linux instance to mount this volume whenever the instance is started, you will need to add a line to /etc/fstab. Run the command below to accomplish that:**

```bash
echo "/dev/sdf   /mnt/data-store ext3 defaults,noatime 1 2" | sudo tee -a /etc/fstab
```

### On your mounted volume, create a file and add some text to it.

```bash
sudo sh -c "echo some text has been written > /mnt/data-store/file.txt"
```

## Create an EBS Snapshot

<img width="1079" height="281" alt="image" src="https://github.com/user-attachments/assets/f48e480c-96da-49fd-aa0e-0c294ed7bebd" />

<img width="1426" height="607" alt="image" src="https://github.com/user-attachments/assets/886ce3d2-9f75-4689-85df-58a8e3eb54fd" />

## Delete the file we just created in [Create and Configure file system](#create-and-configure-your-file-system)

```bash
sudo rm /mnt/data-store/file.txt
```

## Restore the EBS Snapshot

If you ever wish to retrieve data stored in a snapshot, you can Restore the snapshot to a new EBS volume.

### Create volume from snapshot

<img width="1220" height="231" alt="image" src="https://github.com/user-attachments/assets/227b5560-b42f-44c7-b4a5-0a97e5d6802b" />

<img width="1427" height="238" alt="image" src="https://github.com/user-attachments/assets/9086076b-c38e-4e31-9a43-b049e90aeefd" />

## Attach the Restored Volume to Your EC2 Instance

<img width="1227" height="404" alt="image" src="https://github.com/user-attachments/assets/fd1c3b48-bdcd-4c45-921c-ea3d434c4fa7" />

<img width="1424" height="519" alt="image" src="https://github.com/user-attachments/assets/4f4de4ed-a4b4-42f0-a5c7-0eb82f6922db" />

## Mount the Restored Volume

### Create a directory for mounting the new storage volume

```bash
sudo mkdir /mnt/data-store2
```

### Mount the new Volume

```bash
sudo mount /dev/sdg /mnt/data-store2
```

Should see file.txt saved from the above snapshot



