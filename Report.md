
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

### Base Functionality (Unsecure Mode)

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

If we select the same directory again the application will assume that we want to verify the files present in the directory since it now contains a file named `QuickFIV.json`. Now just like the other mode this mode will also utilize `hash-files` and `Node File System Module` and gather the hashes of the files inside the directory. Now it will compare this computed hash to the ones stored in the `QuickFIV.json` and tell if they are same or not. In order to demonstrate how errors are handles in basic procedure I edited the contents of `data.txt` and added a new file named `new.txt` after the hash was computed.

![1526149840115](UI8.png)

We can see application is telling that `data.txt` is Corrupted and giving an error next to `new.txt` since it wasn't hashed before. If nothing is disturbed then we see something similar to the window below.

![1526150021403](UI9.png)

### Secret Key Mode

This mode builds upon the base functionality and provides the facility to encrypt the `QuickFIV.json` so that no one is able to successfully change the hashes unless he knows of the secret key used. The `QuickFIV.json` is very likely to get destroyed if altered. A slight UI change is also made when this mode is activated.

![1526146783061](UI5.png)

Now we have a new text input which the user will use to input the secret key. The user is required to input the secret key before he selects the directory.

#### Hash Generation

After following the base procedure defined inside the Base Functionality (Unsecure Mode) the application will utilize the [crypto-js module](https://www.npmjs.com/package/crypto-js) and import AES algorithm from it. Then using this AES algorithm and the secret key provided inside the UI, the `QuickFIV.json` will be encrypted and look like this when opened in a text editor.

 ```
U2FsdGVkX1/KKtPKP4PPtdeJ0/S4vlEJFx6Apwj7N9B4x+KVqf+Tp0Bk6sFlgfve0AKs/JOeyOcTfXVml737+wIh8EPbTxcGc7zYu8emZ+XKnmDB69gGO5gGVYi9FTwb/38B5JGBuJze6tWUMc5yfD0PIPc0OZxydAHElGcLsrs=
 ```

#### Hash Verification

In addition to the unsecured mode the user now has to provide the application with a secret key in order to first decrypt the `QuickFIV.json` and then if the secret key entered is correct the usual verification will be carried out. If the key is incorrect an error message will be displayed.

![1526147275382](UI6.png)

We get this error because if we use an incorrect key the data is transformed into something else instead of the original JSON content.

### Public Key Pair Generation

Before we dive into the public key modes we first need public key pairs. For this we can just simply click the `Generate Public Key Pair` button inside the `Settings` Page of the application. Clicking the button will ask the user to input the directory where he wants to save the public and private keys. After the location to save is confirmed the application will utilize [Node RSA module](https://www.npmjs.com/package/node-rsa) and generate 512 bit keys.

### Single Public Key Mode

Like the `Secret Key Mode` this mode also builds upon the `Unsecured Mode` but it provides additional features as compared to `Secret Key Mode`. It encrypts the data so that it cannot be edited but it also lets the user identify who generated the `QuickFIV.json` which is now encrypted.

#### Hash Generation

In this case lets say Alice wants to send data to Bob and facilitate Bob in file verification. To achieve this task Alice will supply the application with her Private Key. The application will use Node RSA and the private key and encrypt the `QuickFIV.json`. Now after the encryption the contents of `QuickFIV.json` are no longer readable.

```
3431 3333 2035 6636 3120 6562 6666 2063
3063 6420 6563 6537 2066 3431 3420 3362
3561 2031 3064 660a 6534 3565 2066 3938
3520 3264 3535 2039 6238 6320 6434 3161
2037 6564 6220 6139 3266 2066 6136 650a
3030 3036 2066 3362 6620 3136 3035 2066
3733 6220 3935 3031 2034 3734 3320 3930
3834 2063 3837 660a 6532 3330 2032 3830
6420 3936 3766 2061 6565 6120 3664 6665
2064 6631 6420 6232 3431 2031 3930 330a
6338 6432 2033 3437 3220 3534 3636 2065
3665 3620 6438 6234 2037 6431 6620 6462
3937 2035 6463 330a 3165 3766 2030 3466
6120 6437 6162 2066 3930 3320 6238 3363
2034 6362 6220 3830 6365 2034 3739 360a
3139 6164 2064 6236 6620 3736 6530 2038
6336 6320 6462 3431 2062 3730 6120 6232
6665 2038 6235 390a 3139 3365 2063 6264
3320 3963 3939 2035 3764 3020 6165 3239
2037 6534 6120 3035 3632 2063 3235 350a
3236 6366 2032 6562 3220 3739 3866 2034
6535 6220 3030 3234 2065 3866 3320 3766
3466 2031 3439 360a 3933 6231 2031 6533
3720 6330 3261 2062 3964 3520 6230 3862
2035 3665 3920 6161 3833 2064 3231 310a
6630 3266 2063 6435 6420 6535 6233 2037
3162 3920 6632 6539 2065 3063 6320 3634
3537 2036 3866 630a 6562 3634 2037 6132
3220 3030 3636 2038 3637 3520 3637 3738
2063 6338 6420 6139 3364 2030 3163 630a
3836 6231 2038 6438 3520 6431 3362 2065
6339 6520 6364 3430 2063 3038 6120 3933
3636 2034 3130 340a 6266 3934 2038 3265
3420 6162 6237 2063 3637 6320 3665 6437
2035 3230 6320 6338 3832 2032 3832 660a
6134 6539 2030 3133 3720 3235 3163 2031
3237 6320 3534 6231 2066 6362 3420 3865
3963 2033 3438 360a 3430 6632 2039 3862
6420 3265 6232 2066 3337 6420 3862 3532
2033 3431 3320 3665 3565 2031 6566 650a
3431 3332 2032 3030 3320 6531 6564 2035
3765 3020 3864 3132 2035 6134 6620 6635
3735 2066 3830 660a 6336 6537 2066 3536
3720 6131 3031 2063 3733 6120 6537 6339
2065 3338 6520 6632 6335 2033 6430 640a
3236 6135 2061 6265 6320 3932 3136 2039
6631 3720 3632 3062 2063 3838 3720 3938
3262 2036 6135 370a 6463 3935 2031 6461
6420 3731 3363 2062 6263 6420 6632 3431
2031 6335 3720 3866 3636 2037 6262 610a
```

#### Hash Verification

Now after Bob has received the data and the encrypted `QuickFIV.json`, in order to verify his files he need to supply the application with Public Key of Alice. After that the application will use Node RSA to decrypt the file against the public key. If the key is correct base procedure will continue otherwise an error will be displayed.

![1526148783961](UI7.png)

### Dual Public Key Mode

Now this mode is an extension of the `Single Public Key Mode`. It has the advantage that now the sender can also make sure only the receiver is able to read the contents of the `QuickFIV.json`.

#### Hash Generation

Now is this mode we will utilize an additional Public Key pair. Alice will now provide the application with her Private key and also the Public key of Bob. Now the application after generating the `QuickFIV.json` file will encrypt the file with Alice's Private Key and then Bob's Public Key. After the encryption the file looks like a total disaster. It contains so many special characters that most text editors will not be able to render its content.

#### Hash Verification

After Bob has received the data he now needs to provide the application with his own Private key and Alice's Public key. Now the application will use Node RSA and decrypt the `QuickFIV.json` file twice. First using the Private key of Bob and then using Alice's Public key. If the keys are correct the base procedure will be followed otherwise an error similar to previous case will be displayed.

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

[hash-files - NPM](https://www.npmjs.com/package/hash-files)

[File System Module of Node JS](https://nodejs.org/api/fs.html)

[Node Package Manager](https://www.npmjs.com/)

[crypto-js - NPM](https://www.npmjs.com/package/crypto-js)

[Node RSA - NPM](https://www.npmjs.com/package/node-rsa)