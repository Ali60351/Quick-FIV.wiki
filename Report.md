# Quick FIV Report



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

## References

[Attack (computing) - Wikipedia](https://en.wikipedia.org/wiki/Attack_(computing))

[Hash function - Wikipedia](https://en.wikipedia.org/wiki/Hash_function)

[MD5 Hash Generator](https://passwordsgenerator.net/md5-hash-generator/)

[JSON Introduction - W3Schools](https://www.w3schools.com/js/js_json_intro.asp)