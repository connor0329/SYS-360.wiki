# Lab

## Create a Table 

Search > DynamoDB > Create table

We're creating a DynamoDB database table to store information about songs, where each item (row) represents a song and is identified by the artist's name and the song title


### Config 

<img width="1288" height="341" alt="image" src="https://github.com/user-attachments/assets/066af7c2-2d4e-41d2-a3cd-e832c9cd3e86" />

## Write Data to the Table

Click music (link for table) > Explore Table Items > Items returned > Create item

### Add number attribute named awards

<img width="178" height="286" alt="image" src="https://github.com/user-attachments/assets/ea55ef1c-b613-4d69-87cf-d669375b03cd" />

<img width="801" height="46" alt="image" src="https://github.com/user-attachments/assets/5025df3e-5463-480e-952b-979bd46a4247" />

### Add string attribute named AlbumTitle 

<img width="152" height="269" alt="image" src="https://github.com/user-attachments/assets/e1f3ebed-ad14-447a-b558-e042a1fcea01" />

<img width="805" height="44" alt="image" src="https://github.com/user-attachments/assets/d821fa36-88dd-4ac5-8be5-6fe93db17d1f" />

### Values for each Attribute

<img width="1025" height="248" alt="image" src="https://github.com/user-attachments/assets/55bfc6e8-d3c4-427f-aa66-f89d3f21228d" />

## Query Data

<img width="896" height="460" alt="image" src="https://github.com/user-attachments/assets/9a31ad32-8e3d-4147-9169-50e9be3cf22d" />

<img width="890" height="229" alt="image" src="https://github.com/user-attachments/assets/71f7ff0a-12c3-4c5b-9ed7-f9b322670814" />

## Create a Global Security Index 

DynamoDB > Tables > Music > Indexes

A Global Secondary Index (GSI) lets you query a DynamoDB table using a different attribute than the one you originally set as the partition key. In this lab, we're creating one on AlbumTitle so we can search for songs by album instead of only by Artist

### Creation of Index 

<img width="1289" height="447" alt="image" src="https://github.com/user-attachments/assets/efb2fdd9-0a99-4866-acc3-2647a8a070b5" />


