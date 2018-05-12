
[TOC]



## Abstract

Security is a major concern in the modern day and age. A number of defensive techniques are used in order to secure your data from attackers. This project aims to focuses on providing the user with data integrity and non repudiation. It does so by taking hash of all the files inside a folder, storing them inside a JSON (JavaScript Object Notation) file and then encrypting them with public key cryptography. This application has several other modes to provide simpler functionality when the additional security is not required and what required is a faster way to hash all your files. For hash MD5,  SHA1, SHA256 and SHA512 are used and for encryption AES and RSA is utilized. The intention is to make application easily available on all popular operating systems and easily usable.

## Introduction

OS (Operating Systems) are the programs which are responsible for the functionality of your computer. At the core of the OS lies a computer program which is responsible for establishing communication between the software and the hardware of your computer known as the kernel. With the help of kernel the OS reads and writes data to your storage drive in form of files. These files on a disk are then organized with the help of directories which may consist of multiple directories or files inside them effectively forming a tree of directories.

The issue is that these files are susceptible to data corruption due to some hardware issues or forced by a person trying to compromise the integrity of our files. Some examples of data corruption caused without the involvement of a third party possessing ill intent consist of data corruption due to networking issues, removal of removable storage while still being in usage or physical damage to storage drive. These are files also susceptible to undesired data alteration by an attacker, a person who intends to expose, alter, disable, destroy, steal or gain unauthorized access to or make unauthorized use of an Asset.

A simple way to make sure your files did not lose their integrity is to utilize hashing functions. A hash function is a function which maps data of arbitrary size to that of a fixed size. This data of fixed size is known as a Hash. The hashing function always generates the same hash for every instance of same data provided to it.

Now the issue we face with hashes is that they consist of very random combinations of characters. For example the MD5 hash, which is quite an old and vulnerable hash, of the string `12345` is the following:

```
827CCB0EEA8A706C4C34A16891F84E7B
```

Due to its randomization it would not be possible to memorize these hashes and currently used hashes being much larger than length as compared to a MD5 hash further removes any possibility. Thus they are usually stored in files. Now this can be used to detect unintentional corruption of our data which we took the hash of.

With this we solved the issue of detecting unintentional data corruption but an attacker can still easily fool the user. Consider a directory which contains `data.txt` which contains some data and `hash.txt` which contains hash of `data.txt`. Now lets say an attacker wants to modify the contents of `data.txt` while still fooling the user into thinking that has data's integrity has not been compromised. All the attacker now has to do is after he modifies `data.txt` into his desired data he will take hash of `data.txt` and now he places this hash inside `hash.txt`. Now when the user will check for integrity he will think that the data did not lose its integrity when in fact integrity has now been lost.

Now the solution which will utilize to solve this problem in that we will now encrypt the `hash.txt` so that the attacker is not longer able to edit the hash of `data.txt`.

We also encounter another relatively smaller problem if we want to verify the integrity of multiple files which is that it can be a very time exhaustive process to manually take hash of each and every file and then also verify it one at a time.

In order to solve this problem we make use an automated function provided by the application which will recursively traverse the file tree and calculate the hashes of all files existing and keep them inside a JSON file. And then at the time of verification using this JSON file to verify the integrity of all the files consisting inside the directory.

## Background

In the current age of technical advancements the most valuable resource is digital data. It is due to this fact that it is very important to ensure the integrity of this digital data. Integrity is the quality of digital data which means that it has not lost its true form. The process used to verify the integrity of a file is know as file verification. The most common form of file verification consists of utilizing hashing functions.

Attackers aim to compromise other peoples data in order to get their desired outcome. There are 3 basic types of attackers.

1. Who do it for fun
2. Who do it to gain financial advantage
3. Who do it to impact society

Our goal is to be able to identify if they altered the data or not.

### Hashing

A hash function is a function which maps data of arbitrary size to that of a fixed size. This data of fixed size is known as a Hash. The process of converting data into hash is known as hashing. The hashing function always generates the same hash for every instance of same data provided to it.

An ideal cryptographic hash function has five main properties:

1. It is [deterministic](https://en.wikipedia.org/wiki/Deterministic_algorithm) so the same message always results in the same hash
2. It is quick to compute the hash value for any given message
3. It is [infeasible](https://en.wikipedia.org/wiki/Computational_complexity_theory#Intractability) to generate a message from its hash value except by trying all possible messages
4. A small change to a message should change the hash value so  extensively that the new hash value appears uncorrelated with the old  hash value
5. It is [infeasible](https://en.wikipedia.org/wiki/Computational_complexity_theory#Intractability) to find two different messages with the same hash value

### Encryption

Encryption is the method by which plain text or any other type of data is  converted from a readable form to an encoded version that can only be  decoded by another entity if they have access to a decryption key.  Encryption is one of the most important methods for providing data  security, especially for end-to-end protection of data transmitted  across networks.

This process is done by utilizing one or more keys and then passing these and the data to encrypt to an encrypting algorithm, known as ciphers, which in turn will give us with encrypted data also known as cipher text.

In order to read this cipher text we now have to reverse encryption, which is also known as decryption. In order to successfully perform decryption we need both the cipher text and the key utilized.

There are two major types of ciphers:

1. Symmetric Key Ciphers: They utilize a single key commonly referred as "Secret Key" in order to encrypt plain text. The same key is required for decryption too. Common example of Symmetric Key Cipher is that of AES (Advanced Encryption Standard) which was designed to protect government classified information.
2. Asymmetric Key Cipher: Utilizes two different but mathematically linked keys, one public and one private. The public key can be shared with everyone, whereas the private key must be kept secret. Both these keys can be used to encrypt and then you have the utilize the other key for decryption. The most common algorithm of this type is RSA.

## Design

This project is designed such that it can easily provide the facility of file verification on all major operating systems. The base functionality is taking the hash of all the files inside a directory recursively and then storing them inside a JSON file and then later using this file to check the integrity of the files.

### Base Functionality

The base functionality can be split into two use cases which are explained below.

#### Hash Generation

The first use case is to generate the hashes of all the files inside a directory and then save these into a JSON file so that we can verify the integrity of these files later.

![Base Flow Generate](baseFlow.png)

#### Hash Verification

The second use case is to take the hash of all the files inside the directory again and compare them all to the hashes previously stored inside the JSON to verify file integrity. The result will tell if the files are OK or damaged.

![Base Flow Verify](baseFlow2.png)

###  Secret Key Mode

This mode expands on the base functionality of the application and encrypts the JSON File produced in the end so that it cannot be altered by an attacker.

#### Hash Generation

The first use case in this mode is that we store hashes of all the files in a directory so that we can later use it to verify the integrity of the files while also making sure that no one is able to alter the contents of the JSON File. This is achieved by encrypting the JSON File.

![secretFlow](secretFlow.png)

#### Hash Verification

The second use case in this mode is to verify the integrity of all the files in the directory use the previously generated Encrypted JSON File. To do this we first we have to decrypt the JSON File and then compare all the hashes.![secretFlow2](secretFlow2.png)

### Single Public Key Mode

#### Hash Generation

The mode is to be utilized when there are multiple parties that want to share data while making sure that they do not lose file integrity. Let us consider the two parties Alice (A) and Bob (B). Alice wants to send data to Bob and does not wants to go through that hassle of sharing a secret key. In this case all she has to do is that she will encrypt the JSON using her private key and send the data along with the JSON file to Bob.

![publicSingleFlow](publicSingleFlow.png)

#### Hash Verification

Now that Bob has received the data and the JSON file which was encrypted using Alice's Private Key. He needs to have the public key of Alice in order to first decrypt the JSON file and then compare the hashes. The advantage provided by this mode is that Bob can safely assume that the sender of these files was Alice while also making sure no one altered the hashes.

![publicSingleFlow2](publicSingleFlow2.png)

### Dual Private Key Mode

This is the most secure mode available in the application. It makes sure that both parties know who will be receiving and sending the data.

#### Hash Generation

In this use case Alice also want to make sure that receiver of the hashes in no other than Bob himself. In order to achieve this task she will provide the application with the directory which contains the files to hash along with her private key and Bob's Public Key. The application will first encrypt the generated JSON file with Alice's private key and then with Bob's Public key.

![publicDualFlow](publicDualFlow.png)

#### Hash Verification

Now Bob has received the encrypted hashes and the data he wants to verify. In order to verify then files he first needs to decrypt is hashes. In order to do this Bob has to provide the application with his Private key and Alice's Public key. The application will first decrypt the hashes using Bob's private key and then decrypt the result using Alice's Public key. Then this decrypted JSON file will be used to verify the files.

![publicDualFlow2](publicDualFlow2.png)

## Implementation

This section will go through the different parts of the application and explain how they were implemented. The main language utilized to program this application is [Node JS](https://nodejs.org/en/) which was utilized on top of [Electron](https://electronjs.org). Electron is a very powerful frameworks which utilizes the well known Google Chrome's Open Source version known as [Chromium](https://www.chromium.org) and Node JS and  builds cross platform applications.

### The User Interface

The first thing the user looks at when he opens the application is the user interface. This user interface is implemented using Material UI Framework called [Veutify](https://vuetifyjs.com/en/) and JS Framework [Vue.js](https://vuejs.org).

#### Home Page

The home page consists of a `Select` button and a table which is used to display data later on. The below image shows us how the application looks when no work has been done.

![UI1](UI1.png)

After we have selected a directory and application completes its processing the table gets populated and the a notification telling the user that the operation is completed is shown.![UI3](UI2.png)

![UI2](UI3.png)

#### Settings Page

The settings page is where the user can select different modes and algorithms and generate a public key pair if he requires one.

![UI4](UI4.png)

### Base Functionality

The basic functionality is split into two parts as told previously. Before a task can be classified we have to wait for the user to select a directory after he presses the `select` button. Then this selected directory is analyzed if it contains a file named `QuickFIV.json` or not. If the file exists then we enter the `Hash Verification` mode and `Hash Generation` mode otherwise.

For the purpose of demonstration we will use a directory named `Test` which contains a single file named `data.txt`.

#### Hash Generation

After we select this directory in the application it uses [File System Module of Node JS](https://nodejs.org/api/fs.html) to read the directory recursively and since in this case our directory doesn't contains a `QuickFIV.json`, it will enter Hash Generation mode. After this we utilize an open source module known as `hash-files` which is available to the public via [Node Package Manager](https://www.npmjs.com/) at [hash-files](https://www.npmjs.com/package/hash-files). Now we configure the module to hash in the user's selected Hashing Algorithm as shown in the UI above. The available choices are `MD5`, `SHA1`, `SHA256` and `SHA512`. In this case we are using the default algorithm which is `SHA1`. For our directory the application will generate a file named `QuickFIV.json` whose contents will be like this.

```javascript
[
  {
    "file": "/data.txt",
    "md5": "",
    "sha1": "58d3f35ebda104f0cc7ff419cc946832154581fc",
    "sha256": "",
    "sha512": ""
  }
]
```

Since our directory only contained a single file we only have a single object inside the array. The object contains 5 properties as visible. The first one being the `file` property which tell the path of the file relative to the directory selected. The rest 4 properties being the hashes of the file. As in this case we only took the `SHA1` hash, only that property is populated.

#### Hash Verification

If we select the same directory again the application will assume that we want to verify the files present in the directory since it now contains a file named `QuickFIV.json`.

## References

[Attack (computing) - Wikipedia](https://en.wikipedia.org/wiki/Attack_(computing))

[Hash function - Wikipedia](https://en.wikipedia.org/wiki/Hash_function)

[MD5 Hash Generator](https://passwordsgenerator.net/md5-hash-generator/)

[JSON Introduction - W3Schools](https://www.w3schools.com/js/js_json_intro.asp)

[Cryptographic hash function - Wikipedia](https://en.wikipedia.org/wiki/Cryptographic_hash_function)

[Encryption - Search Security](https://searchsecurity.techtarget.com/definition/encryption)

[Veutify Material UI Framework](https://vuetifyjs.com/en/)

[Vue.js JS Framework](https://vuejs.org)

[Node JS](https://nodejs.org/en/)

[Electron](https://electronjs.org)

[Chromium](https://www.chromium.org)

[hash-files](https://www.npmjs.com/package/hash-files)

[File System Module of Node JS](https://nodejs.org/api/fs.html)

[Node Package Manager](https://www.npmjs.com/)