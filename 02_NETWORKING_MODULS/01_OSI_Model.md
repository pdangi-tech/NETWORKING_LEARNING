# OSI Model

OSI stands for Open Systems Interconnection.

It is a conceptual framework that helps standardize and describe the functions of communication systems and networks.

The model consists of seven layers, and each layer has its specific tasks and responsibilities.

### Innovation and Flexibility

- Each layer can be improved separately.

- Innovations in physical mediums (like faster cables) don't affect other layers.

- Allows easy upgrades and keeps compatibility

## OSI Model Layers

![image_4](images/image_4.png)

## OSI Layers

### 1. Application Layer

The softwares which interact one human to another works in application layer.

- Example: Browsers

### 2. Presentation Layer

- Shows data in the correct format

- Encryption / Decryption

- Compression / Decompression

- Converts the data into machine-representable binary format (ASCII to EBCDIC).

- This process is called Translation

![image_1](images/image_1.png)

### 3. Session Layer

- Create and maintain the sessions

- Authentication & Authorization is involved here

- It uses Timeframes

![image_7](images/image_7.png)

### 4. Transportation Layer

- Making sure that the data is transferred effectively

- Protocols involved → TCP, UDP

- Transportation is done in 3 steps:

a. Segmentation  b. Flow Control c. Error control

![image_5](images/image_5.png)

### 5. Network Layer

- It does logical addressing (IP addressing done in the network layer is known as logical addressing).

- Moving a packet from source to destination called Routing

- Load-balancing happens over here

### 6. Data Link Layer

- The primary functions of the Data Link Layer include framing, physical addressing, error detection and correction, and flow control.

- The frame includes Source Mac Address and Destination Mac Address.

- MAC Address → 12-digit alpha-numeric number of the network interface of your computer

### 7. Physical Layer

- It represents the actual physical medium, such as Ethernet cables or wireless signals.

- NIC card covert frames into bits. (Encoding)

- Transmits Data using bits in the form of signals

### Client Side

RAW —-> ENCRYPTED —> SEGEMENT —-> PACKET—-> FRAME —--> BITS

### Server Side

BITS —> FRAME → PACKET —-> SEGEMENT —> DECRYPTED —-> RAW

## TCP/IP Model

TCP/IP stands for Transmission Control Protocol/Internet Protocol developed by ARPA.

It is the set of communication protocols used on the Internet and similar computer networks.

It provides end-to-end data communication.

It contains five layers and all the functionalities are organized in these five layers.

Application, Transport, Internet, Date Link, Physical.

![image_6](images/image_6.png)

### Encapsulation

![image_3](images/image_3.png)

### Depsulation

![image_2](images/image_2.png)
