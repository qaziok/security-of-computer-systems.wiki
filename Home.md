<div style="display: table;
   position: absolute;
   top: 0;
   left: 0;
   height: 100%;
   width: 100%;"
   >
   <div style="display: table-cell;
      vertical-align: middle;
      text-align: center;">
      <div style="margin-left: auto;
         margin-right: auto;
         width: 400px;">
         <h1>Security of Computer Systems</h1>
         <h2>Project Report</h2>
         <h3>Author:</h3>
         <h4>Jakub Dajczak 184347</h4>
      </div>
   </div>
</div>

<div style="page-break-after: always;"></div>

### Versions:

| **Version** | Date       | Description of changes   |
|-------------|------------|--------------------------|
| **1.0**     | 20.04.2023 | Creation of the document |


# Project - control term

## Description

Project consist of two applications - one server(console) and one client(GUI). Server is responsible for communication with clients and managing them. It allows connected clients to see that they are active and helps them to create secure connection with each other. Client application allows user to connect to other people and chat with them. It also allows to send files to other users.

### Technologies

All the applications are written in Python - version 3.11. I chose Python because had experience with it, and know its syntax. This language is not the best choice for creating applications like this, but I wanted to learn something new.

To network communication I used socket standard library. It allows to create TCP connection between two applications. To encrypt and decrypt messages and files I used pycryptodome library. It is a Python implementation of the standard library cryptography. It contains many encryption algorithms like AES, RSA, SHA256. To serialize and deserialize objects I used pickle library. It allows to convert Python objects to bytes and back.

To build Client application I used pyQt6 framework. It is a cross-platform framework which allows to create GUI applications using Python. It is based on Qt framework which is used to create GUI applications in C++.

### Encryption

All communication between server, clients is encrypted. User first exchanges public keys with server and generates secret key which is encrypted using RSA algorithm and sent to server. It is used to encrypt and decrypt messages using AES algorithm.

Communication between clients are realized with peer-to-peer connection. As mentioned before, server is responsible for managing clients and creating secure connection between them. It is done by sending public keys of clients to each other. After that, clients using their p2p connection exchange secret keys and use them to encrypt and decrypt messages.

## Results

For now my application allows user to connect to server, create connection to other users - chat with them and send files. It is not perfect, but it works. It isn't bug free, but it supports all the basic functionalities.

### Server

Server by default listen for all the connections from users. In console, it shows server logs - information about handshake with client(exchanging public keys, session keys etc.), updates from clients - when they want to connect to other user, when they're leaving or changes their nick or status.

<figure>
<img src="https://user-images.githubusercontent.com/72215548/233448237-0ca608da-257a-4dea-9bb1-73c6a8b59f65.png" alt="Server"/>
<figcaption align = "center"><b>Img. 1 - Server console</b></figcaption>
</figure>

### Client

#### Login screen

On logging screen user can enter their nick and password. Username is a nick which will be displayed to other users. Password will be used to secure user keys from access, but it is not implemented yet. For now, user can enter any password, and it will be accepted, because keys are generated at the lunch of the application.

<figure>
<img src="https://user-images.githubusercontent.com/72215548/233448486-5d7b00c2-ffb9-4f00-94d6-b41be0c417bf.png" alt="Login" style="display: block; 
           margin-left: auto;
           margin-right: auto;
           width: 60%;"/>
<figcaption align = "center"><b>Img. 2 - Login screen</b></figcaption>
</figure>

#### Main chat screen

After logging in (rather connecting to server) user can see main chat screen. On the right side, they can see their username and status - by default it is set to "Hello World!". User can change their status or nick by clicking on checkmark button. After that, server will be notified about changes and will update other users. Under status, user can find logout button. It allows user to disconnect from server without closing the application. Under that user can see list of all active users. They can choose one of them and click connect button. After that, other user will be notified that they want to connect to him. If they accept, connection will be established and user can chat with other user.

On the left side, user can see main chat window - by default it contains example messages. Under that, user can find file button to choose file to send. Lower there is input field where user can type message and send button to send it. Next to send button, user can find combo box which allows to choose encryption mode. By default, it is set to "EAX".

<figure>
<img src="https://user-images.githubusercontent.com/72215548/233448617-55e61429-3ae1-46b0-a7a1-1f52e4d5ba78.png" alt="Main" style="display: block; 
           margin-left: auto;
           margin-right: auto;
           width: 60%;"/>
<figcaption align = "center"><b>Img. 3 - Main chat screen</b></figcaption>
</figure>

That's how looks information about connection request. User can accept or decline it. If they accept, connection will be established and user can chat with other user.

<figure>
<img src="https://user-images.githubusercontent.com/72215548/233448678-c92d5e95-aad5-44a6-949b-dcdac9d22682.png" alt="Connect" style="display: block; 
           margin-left: auto;
           margin-right: auto;
           width: 20%;"/>
<figcaption align = "center"><b>Img. 4 - Connection request</b></figcaption>
</figure>

#### Sending messages and files

When user wants to send file, they can choose it by clicking on file button. File information will be sent next to message from input field. User can download file by clicking on message with file information. After that, file will be downloaded.

<figure>
<img src="https://user-images.githubusercontent.com/72215548/233448759-f6428fed-4cb1-4674-937e-0e752e4edfd7.png" alt="Send" style="display: block; 
           margin-left: auto;
           margin-right: auto;
           width: 60%;"/>
<figcaption align = "center"><b>Img. 5 - Sending file</b></figcaption>
</figure>

When user clicks on message with file information, file will be downloaded, and special progress bar with file name will be shown under chat window.

<figure>
<img src="https://user-images.githubusercontent.com/72215548/233448847-f011a00d-2074-4d39-bf40-f6b4e3075440.png" alt="Download" style="display: block; 
           margin-left: auto;
           margin-right: auto;
           width: 60%;"/>
<figcaption align = "center"><b>Img. 6 - Downloading file</b></figcaption>
</figure>

## Summary

I'm much closer to finishing my project than my friends are. That's uplifting for sure. The most important thing I need to finish is to implement password protection for user keys with their storage and choosable encryption mode. Another thing is to implement save user disconnection and reconnecting - now it's just a lot of errors. Also file transfer speed is very low, and I need to improve it.

# Project - final term

## Description

## Results

## Summary

# Literature

For now:
- https://docs.python.org/3/library/socket.html
- https://pycryptodome.readthedocs.io/en/latest/index.html
- https://doc.qt.io/qtforpython/
- https://geekyhumans.com/encrypted-file-transfer-via-sockets-in-python/

