# ***Ops 401 Reading 06***

### Applying The CIA Triad To Your Enterprise File Transfer

### What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?

## 1. You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
    - This would be done by using strong passwords, limiting access to specific files, implementing backups and version control, using digital signatures or checksums to verify file authenticity, monitoring the server for potential issues or failures, and implementing disaster recovery plans. The goal would be to balance security with accessibility, protecting files from unauthorized access, tampering, or loss while remaining available to those who need them.
## 2. Explain how hashing verifies data integrity using non-technical terms.
    - Hashing is a way to make sure that data hasn't been tampered with or corrupted. It works by taking the data and using a mathematical formula to create a unique digital fingerprint called a hash. If someone changes even a small part of the data, the hash will change completely. By comparing the original hash with the new hash, we can tell if the data has been altered or not. It's like creating a secret code for your data that can only be unlocked with the original data, and if anyone tries to change it, the code won't work anymore.
## 3. How is hashing and encryption different?
    - Hashing creates a unique digital fingerprint of data for verification, while encryption transforms data into an unreadable format to keep it secret. Hashing is a one-way process and cannot be reversed, while encryption is a two-way process that requires a key to decrypt.

### Things I want to know more about.