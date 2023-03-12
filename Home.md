# Public Key Encryption Steps:
1. Get the recipients public key
2. Use symmetric key to to encrypt data
3. Encrypt the symmetric key with recipients public key
4. Send encrypted data and the encrypted symmetric key
5. Recipient decrypt symmetric encryption key with the "private key"
6. Recipient decrypt data with symmetric key


# Digital Signature
1. Verifies identity of sender
2. Helps achieve integrity
3. Helps achieve non-repudiation
4. Does not provide confidentiality by default.