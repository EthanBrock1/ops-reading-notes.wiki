# ***Ops 401 Reading 09***

## What is Public Key Infrastructure (PKI)

### 1. Name the three main components which make up PKI.
    - Certificate Authority (CA): A trusted entity that issues and manages digital certificates.
    - Registration Authority (RA): An optional component that assists the CA in verifying the identity of certificate applicants.
    - Certificate Revocation List (CRL): A list of revoked or expired digital certificates that can no longer be trusted.
### 2. How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.
    - PKI plays a critical role in ensuring secure communication between your browser and a web server. When you access a website, your browser sends a request to the server, which responds by sending a digital certificate. This certificate contains the server's public key, which your browser uses to encrypt data before sending it to the server. The encrypted data can only be decrypted by the server, using its corresponding private key. PKI ensures that the certificate is issued by a trusted authority, and that the public key belongs to the server you intended to communicate with. This prevents attackers from intercepting and reading your sensitive information.
### 3. What is the main weakness of the PKI architecture?
    - The main weakness of PKI is the potential for a compromised or fraudulent Certificate Authority (CA) to issue fake digital certificates, allowing attackers to intercept and manipulate encrypted traffic. This can happen if a CA's private key is stolen, or if the CA is coerced or bribed into issuing fake certificates. Additionally, PKI does not protect against attacks that occur before a digital certificate is issued, such as phishing or social engineering attacks that trick users into visiting a fake website.

### Things I want to know more about