# encGUImarkdown
# SecureCrypt - Enterprise Encryption Suite

![SecureCrypt Screenshot](https://via.placeholder.com/800x500?text=SecureCrypt+Screenshot)

SecureCrypt is a professional-grade encryption application that combines modern cryptographic standards with an intuitive graphical interface. It implements a hybrid cryptosystem using RSA-3072 for key encapsulation, ECC secp521r1 for key exchange, and AES-256-GCM for authenticated encryption.

## Features

- **Military-Grade Encryption**:
  - RSA-3072 (128-bit security)
  - ECC secp521r1 (256-bit security)
  - AES-256-GCM authenticated encryption
- **Secure Key Management**:
  - PBKDF2-HMAC-SHA256 key derivation (600,000 iterations)
  - Encrypted key storage (.ekey format)
- **Large File Support**:
  - Chunked processing (64KB chunks)
  - Memory-efficient operations
  - Progress tracking
- **User-Friendly Interface**:
  - Modern PyQt5 GUI
  - Tab-based workflow
  - Responsive design
- **Cross-Platform Support**:
  - Windows, macOS, and Linux compatible

## Security Architecture

```mermaid
graph TD
    A[Plaintext] --> B[AES-256-GCM Encryption]
    B --> C[Ciphertext]
    D[Ephemeral ECC Key] --> E[ECDH Key Exchange]
    F[Recipient ECC Public Key] --> E
    E --> G[Shared Secret]
    G --> H[HKDF Key Derivation]
    H --> I[AES Key]
    I --> B
    I --> J[RSA-3072 Encryption]
    K[Recipient RSA Public Key] --> J
    J --> L[Encrypted AES Key]
Installation
Prerequisites
Python 3.7+

pip package manager

Installation Steps
Install Python:

Download from python.org

During installation, check "Add Python to PATH"

Install Required Packages:

bash
pip install pyqt5 cryptography
Download SecureCrypt:

bash
git clone https://github.com/yourusername/securecrypt.git
cd securecrypt
Windows Troubleshooting
If you encounter "Python not found" errors:

Open Settings > Apps > Apps & features

Click "App execution aliases"

Disable aliases for:

python.exe

python3.exe

Usage
bash
python securecrypt.py
Key Management
Navigate to "Key Management" tab

Enter a strong passphrase (12+ characters)

Generate ECC and RSA key pairs

Save keys to secure locations

Encryption
Select "Encryption" tab

Choose input type (text or file)

Load recipient's public keys (.pem)

Click "Encrypt"

Save output (.enc file)

Decryption
Select "Decryption" tab

Load encrypted file (.enc) or paste JSON

Load your private keys (.ekey)

Enter passphrase

Click "Decrypt"

Save decrypted content

Security Best Practices
Passphrases:

Use 12+ character passphrases with mixed character types

Never reuse passphrases across systems

Key Management:

Store private keys on encrypted drives

Rotate keys every 90 days

Use hardware security modules (HSMs) for production

Operations:

Verify recipient identities before encryption

Use secure channels for key exchange

Regularly audit security practices

Technical Specifications
Component	Specification	Security Level
Key Encapsulation	RSA-3072 with OAEP-SHA256	128-bit
Key Exchange	ECDH with secp521r1	256-bit
Key Derivation	HKDF-SHA256	256-bit
Data Encryption	AES-256-GCM	256-bit
Key Storage	PBKDF2-HMAC-SHA256 (600K iters)	256-bit
File Handling	64KB chunk processing	N/A
Support
For support or feature requests:

Open a GitHub issue

Email support@securecrypt.example.com

Report security vulnerabilities to:
security@securecrypt.example.com

License
MIT License - see LICENSE for details

Disclaimer: Always consult with security professionals before using cryptographic software in production environments.
