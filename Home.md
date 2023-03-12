# Public Key Encryption Steps:
1. Get the recipients public key
2. Use symmetric key to to encrypt data
3. Encrypt the symmetric key with recipients public key
4. Send encrypted data and the encrypted symmetric key
5. Recipient decrypt symmetric encryption key with the "private key"
6. Recipient decrypt data with symmetric key
