# CRYPTOGRAPHY
Cryptography is a practice of securing a data by converting them into an encrypted form so that the adversaries cannot access them.

# TYPES OF ENCRYPTION
1. **_Symmetric key encryption_** :- It uses only single key(unique key) to both encrypt and decrypt data during communication between sender and receiver.
It is a faster process but less secured.

Common algorithms used are AES(Advanced encryption standard) and DES(Data encryption standard).

2. **_Asymmetric key encryption_** :- In this encryption, two keys are used separately for encryption and decryption between sender and receiver. It is secured compared to symmetric encryption.
* Public key --> To encrypt the text.
* Private key --> To decrypt the text.

Common algorithm used is RSA(Rivest-Shamir Adleman)

# WORKING OF SYMMETRIC ENCRYPTION
We are going to perform symmetric encryption using AES algorithm. Follow the below steps carefully;
* Create a new .txt file using nano command on kali linux terminal.
* Now on a new terminal, Execute command "Openssl enc -aes-256-cbl -pbkdf2 -in [file].txt -out [new_filename].enc". When this command is executed, the message inside [file].txt is encrypted and saved as output in [new_filename].enc.
* For decryption, execute command "Openssl enc -aes-256-cbc -d -salt -pbkdf2 -in [new_filename].enc out [decrypted_filename].txt". Here the [new_filename].enc is inserted and decryption takes place, coming decrypted message in the [decrypted_filename].txt.
* To view the decrypted text, view the [decrypted_filename].txt file using cat command.

# IMP TERMS
* _openssl_ --> A tool
* _enc_ --> Encryption command
* _-pbkdf2_ --> used to set/create encryption password interface
* _-salt_ --> To add complexity to the command (like adding salt to food)
* _-in_ --> Insert function
* _-out_ --> Output function to store encrypted text
* _-d_ --> Decryption

# WORKING OF ASYMMETRIC ENCRYPTION
Here, we are going to create both public and private key. But first we are going to create private key and then public key using RSA Algorithm. This is because generation of public key is not possible without private key, like need of lock before generating a key. Generate a new file and below are the steps to perform asymmetric encryption;
* Execute command "Openssl genrsa -out [filename].pem 2048". This command uses rsa algorithm and generates private key [filename].pem.
* Execute command "Openssl rsa -pubout -in [filename].pem -out [FILENAME].pem". This command uses private key to generate a new public key [FILENAME].pem.
* Now we have both public and private key. To encrypt file using public key, execute command "Openssl pkeyutl -encrypt -pubin -inkey [FILENAME].pem -in [file].txt -out [filename].msg". Here the file [file].txt is encrypted and stored as [filename].msg.
* To decrypt [filename].msg file using private key, execute command "Openssl pkeyutl -decrypt -inkey [filename].pem -in [filename].msg -out [new_filename].txt". Now [filename].msg is decrypted and stored the decrypted message as [new_filename].txt.

# IMP TERMS 
* _.pem_ --> Standard format for saving/generating keys
* _-pubin_ --> To specify the public key
* _-pubout_ --> Used to download/generate public key
* _-inkey_ --> Inserting the key
* _-in_--> Inserting a file
* _-out_--> Output file