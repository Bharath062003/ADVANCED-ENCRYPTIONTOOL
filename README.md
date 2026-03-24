# ADVANCED ENCRYPTION TOOL

*COMPANY*: CODTECH IT SOLUTIONS

*NAME*: BHARATH B M

*INTERN ID*: CTIS6523

*DOMAIN*: CYBER SECURITY & ETHICAL HACKING

*DURATION*: 4 WEEKS

*MENTOR*: NEELA SANTHOSH

DESCRIPTION:
  The Advanced Encryption Tool is a cybersecurity-focused application designed to protect sensitive data by implementing strong and reliable encryption techniques. In the modern digital era, the rapid growth of online systems and data exchange has significantly increased the risk of cyber threats such as hacking, identity theft, and unauthorized data access. To address these challenges, this project provides a secure method for encrypting and decrypting files using the Advanced Encryption Standard (AES-256), which is recognized globally as one of the most robust encryption algorithms.

AES-256 is a symmetric key encryption algorithm, meaning the same key is used for both encryption and decryption. It uses a 256-bit key length, making it highly resistant to brute-force attacks due to the enormous number of possible key combinations. This makes AES-256 a preferred choice for securing classified and sensitive information in government, banking, and enterprise systems. In this tool, AES-256 is implemented in Cipher Block Chaining (CBC) mode, which enhances security by ensuring that identical plaintext blocks produce different ciphertext outputs.

A key feature of the application is the use of a secure password-based key generation mechanism. Instead of directly using the user’s password as the encryption key, the system applies the PBKDF2 (Password-Based Key Derivation Function 2) algorithm. This method strengthens the password by combining it with a randomly generated salt and applying multiple hashing iterations. As a result, the derived key becomes more resistant to dictionary and brute-force attacks, ensuring enhanced protection of encrypted data.

The encryption process begins when the user selects a file and provides a password. The application generates a random salt and an initialization vector (IV), both of which are essential for secure encryption. The file data is then padded to match the required block size and encrypted using the AES-256 algorithm. The resulting encrypted data, along with the salt and IV, is stored in a new file with a “.enc” extension. This ensures that the original file remains unchanged while the encrypted version is securely saved.

During decryption, the application reads the encrypted file and extracts the salt and IV. Using the same password entered by the user, the system regenerates the encryption key through the PBKDF2 algorithm. If the correct password is provided, the encrypted data is decrypted and restored to its original form. If the password is incorrect, the decryption process fails, thereby preventing unauthorized access. This mechanism ensures that only authorized users can retrieve the original data.

The tool is designed with simplicity and usability in mind. It provides a menu-driven interface that allows users to easily choose between encryption and decryption operations. Despite its simple design, it delivers high-level security, making it suitable for both personal and professional use. Users can protect confidential files such as documents, images, and databases without requiring advanced technical knowledge.

In conclusion, the Advanced Encryption Tool demonstrates the practical application of modern cryptographic techniques to enhance data security. It effectively combines strong encryption algorithms, secure key generation, and user-friendly functionality to create a reliable data protection system. This project not only highlights the importance of cybersecurity but also provides a foundation for developing more advanced security solutions in real-world applications.


OUTPUT:
  🔐 Advanced Encryption Tool (AES-256)

Encrypt File
Decrypt File
Exit Enter choice: 1 
Enter file path: test.txt 
Enter password: Abc@1234 
✅ File encrypted successfully: test.txt.enc


🔐 Advanced Encryption Tool (AES-256)

Encrypt File
Decrypt File
Exit Enter choice: 2 
Enter encrypted file path: test.txt.enc 
Enter password: Abc@1234 
✅ File decrypted successfully: test.txt_decrypted
