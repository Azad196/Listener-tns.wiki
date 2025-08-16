Listener is a process/service.
listener.ora is a file.
Location : $ORACLE_HOME/network/home

Server : 192.168.56.10

listener.ora

It has 
ip/host = 192.168.56.10
db = prod
port = 1521 (default)

Purpose of Listener : It is used to establish connection with user.

How to configure listener?
It can be configured with two ways

1. Manually
2. Tool/Utility (netmgr/netca)

Before setting listener, let's check for IP ADDRESS and HOSTNAME

<img width="842" height="587" alt="image" src="https://github.com/user-attachments/assets/8ce19070-83eb-42e9-b063-8504f53defc5" />

<img width="380" height="106" alt="image" src="https://github.com/user-attachments/assets/367eaee6-100b-4563-bcf4-a06467c32d96" />


First, with netmgr

<img width="545" height="163" alt="image" src="https://github.com/user-attachments/assets/b1ac97d5-7cfd-4d68-8bf0-3fdd1135b07d" />


After this, it will open "Oracle Net Manager"

<img width="772" height="647" alt="image" src="https://github.com/user-attachments/assets/78211fd2-cee6-415c-bf6d-b5f988b20930" />


To set listener, click on - Local > Listener > +

It will open Pop-up.
We can then set name of the listener.
Listener name : LISTENER (default)
Then click on "OK"

<img width="757" height="591" alt="image" src="https://github.com/user-attachments/assets/f7c38bbf-831d-4969-ac38-ac789c6b6b6c" />


Now, click on "Add Address", to set listener address

<img width="767" height="647" alt="image" src="https://github.com/user-attachments/assets/b059cd64-6f76-46b4-ab06-dc1bb6dc05fa" />

Here we need to enter details.

<img width="770" height="645" alt="image" src="https://github.com/user-attachments/assets/5706b534-4c0f-4f53-8fb5-a3b29f405681" />


Set Listener Location:

<img width="437" height="577" alt="image" src="https://github.com/user-attachments/assets/b402af8b-39f3-42a7-ad31-9f5be02f92aa" />


Now, we need to set "Database Services"
After that click on "Add Database"

Here we need to enter details as 
Global Database Name: prod
SID: prod

<img width="451" height="582" alt="image" src="https://github.com/user-attachments/assets/ba085eb0-3272-4002-b572-f7983edc1c8c" />


Now, at last we need to save this.
File > Save Network Configuration

<img width="752" height="331" alt="image" src="https://github.com/user-attachments/assets/3e80564d-6ac0-44d9-837b-f40d64a2ad7c" />


To start Listener.

<img width="1027" height="712" alt="image" src="https://github.com/user-attachments/assets/cf13ce26-c8eb-408a-80cb-daa99ecdc92a" />


