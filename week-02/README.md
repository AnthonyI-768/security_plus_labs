# Week 2: Cryptography and PKI

* Verified the Kali download by hashing it with PowerShell Get-FileHash and matching it to the official SHA-256
* Built my own Certificate Authority with OpenSSL, signed a server certificate with SANs, and served HTTPS from nginx on Ubuntu (10.10.10.100). curl and Firefox on Kali rejected it until I trusted the root CA, then connected with no warnings
* Hid a text file inside a JPG with steghide and pulled it back out with the passphrase
* Brushed up on: public vs private keys, symmetric vs asymmetric, hashing and salting, digital signatures, certificates and chain of trust, TPM vs HSM, steganography
