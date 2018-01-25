## What is all about?
![web_site_preview](https://preview.ibb.co/fLCNyb/Screenshot_from_2018_01_25_02_00_26.png)

Website that generates private, public and secret keys of symmetric and asymmetric crypthography such as RSA and AES. The library that had been used is _Chilkat_ for Node.js.

## Asymmetric encryption
On button click _generate asymmetric encryption_ application generates following: 
* private key
* public key
* encrypt text from cleared text that is saved in file 
* decrypt encypted file
* create hash 

## Symmetric encyption
On button click _generate symmetric encryption_ application generates following:
* secret key
* encrypt cleared text from saved file
* decypt encrypted file

## Generate digital signature
On button click _generate digital signature_ application do following:
* gets cleared text from file _fileToEncrypt.txt_
* gets hash from file _hash/hash-sha256.txt_ what is created in second section (_symmetric encyption_)
* encrypts hash of cleared text with secret key
* saves generated signature in file _digitalSignatureEncrypted.txt_


## Decrypt digital signature
* gets encrypted digital signature from file _digitalSignatureEncrypted.txt_
* gets cleared text from file _fileToEncrypt.txt_
* calculates hash from cleared text - using SHA256
* decrypts encrypted digital signature with public key and compares with generated hash
* if error shows then digital signature or file was compromised (somebody changed one or more characters in file)
* if success then file was not compromised
