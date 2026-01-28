# References
[[1_tema_E.pdf]]
[[Lecture_2nd_topic.pdf]]
[[Lecture_3rd_topic.pdf]]
[[Lecture_4th_topic.pdf]]
[[Lecture_5th_topic.pdf]]
[NotebookLM-Lectures-1-3](https://notebooklm.google.com/notebook/c5e733e4-d6e4-4a30-af1c-091588ea7635)
[NotebookLM-Lectures-4&5](https://notebooklm.google.com/notebook/22a3f5ba-7231-41ee-a960-bc80c48f5e7e)
[[PIB_opak_skuska_Gemini.pdf]]
[[nemam-cas-na-dlhe-prednasky.pdf]]
# Lecture 1 - Introduction to information security
## ***1. Describe the key security requirements of confidentiality, integrity, and availability.***
*Confidentiality* ensures that information is accessible only to authorized users and is protected from unauthorized disclosure.

*Integrity* ensures that information and systems are accurate, complete, and protected from unauthorized modification or destruction.

*Availability* ensures that authorized users have timely and reliable access to information and systems when needed.
## ***2. Discuss the types of security threats and attacks that must be dealt with and give examples of the types of threats and attacks that apply to different categories of computer and network assets.***
Security threats and attacks can be **passive or active**, and may originate from **insiders or outsiders**. Passive attacks (e.g., eavesdropping) aim to obtain information without altering systems, while active attacks (e.g., masquerade, message modification, denial of service) disrupt system operations or data.

Different types of assets face different threats:

- **Hardware** can be stolen or disabled, affecting availability and confidentiality.
- **Software** may be copied, deleted, or modified, impacting confidentiality, availability, and integrity.
- **Data** can be read, altered, or destroyed, threatening confidentiality, integrity, and availability.
- **Networks and communication lines** are vulnerable to message interception, modification, or disruption.
Additionally, **authentication systems** are targeted through attacks such as password guessing, stolen credential files, or Trojan horses, which are commonly mitigated using multifactor authentication and secure authentication protocols.

## ***3. Summarize the functional requirements for computer security.***
The functional requirements for computer security focus on **controlling access, protecting systems, and managing risk**. Access and identity management ensure that only authorized users and processes can access systems through proper identification, authentication, and access control.

Security also requires **system monitoring and integrity**, including auditing, accountability, configuration management, and protection against system flaws or malicious code.

Operational requirements include **incident response, contingency planning, and physical and communications protection** to maintain availability and system reliability. Finally, effective security depends on **risk assessment, user awareness and training, and proper media protection** to support secure system operation.
## ***4. Explain the fundamental security design principles.***
**Fundamental security design principles emphasize simplicity**, controlled access, and layered protection. Systems should be simple (**economy of mechanism**), deny access by default (**fail-safe defaults**), and enforce checks on every access (**complete mediation**). Security is strengthened by applying **least privilege**, **separation of privileges**, and **defence in depth**.

Good system design also relies on **modularity, isolation, and open design**, ensuring security does not depend on secrecy and that shared mechanisms are minimized. Finally, security mechanisms should be **user-friendly and intuitive**, and responsibilities should be separated to reduce misuse, with formal access control models enforcing strict confidentiality rules.
## ***5. Discuss the use of attack surfaces and attack trees.***
**An attack surface** represents all the points in a system that an attacker can potentially exploit. It includes **network, software, and human vulnerabilities**, and reducing the attack surface lowers overall security risk.

An **attack tree** is a structured method for analysing security threats by mapping all possible ways an attacker can achieve a specific goal. By visualizing attack paths, attack trees help organizations **identify weaknesses and prioritize defensive measures**, making it easier to protect against potential attacks.
## ***6.  Understand the principle aspects of a comprehensive security strategy.***
A comprehensive security strategy is built around a **clear security policy** that defines acceptable use and protection requirements. It includes **prevention, detection, response, and recovery** measures to manage security incidents effectively.

The strategy also relies on **assurance and evaluation** to ensure systems enforce security policies correctly, balances protection with **cost and risk**, and follows **recognized international standards** such as those from NIST and ISO.
# Lecture 2 - Cryptographic Tools
## ***1. Explain the basic operation of symmetric block encryption algorithms.***
**Symmetric block encryption** uses a single shared **secret key** to encrypt and decrypt data. The plaintext is divided into fixed-size **blocks** (typically 64 or 128 bits), and each block is transformed into ciphertext using the encryption algorithm and the secret key.

Decryption reverses this process using the **same key**. Common block ciphers include **DES, 3DES, and AES**, and **modes of operation** (such as ECB or more secure alternatives) are used to encrypt data longer than one block.
## ***2. Compare and contrast block encryption and stream encryption.***
**Block encryption** encrypts data in **fixed-size blocks** (e.g., 64 or 128 bits) using the same key and is the most commonly used form of symmetric encryption (e.g., DES, AES).

**Stream encryption** encrypts data **one element at a time** using a pseudorandom key stream derived from the secret key and is generally **faster and simpler**.
## ***3. Discuss the use of secure hash functions for message authentication.***
**Secure hash functions** are used for message authentication by generating a fixed-length **message digest** from the message. The sender sends the message and its hash, and the receiver recomputes the hash to verify **message integrity and authenticity**.

For this purpose, hash functions must be **one-way** and **collision resistant**. They can be used with **symmetric keys**, **public-key encryption (digital signatures)**, or a **shared secret**. Modern standards require secure algorithms such as **SHA-256**, since older hashes like MD5 and SHA-1 are no longer secure.
## ***4. List other applications of secure hash functions.***
• **Password Storage:** Instead of storing plaintext passwords, operating systems store a **cryptographic hash** of the password. When a user logs in, the system hashes the entered password and compares it to the stored value.

• **Intrusion Detection and File Integrity:** The system can store a hash value H(F) for every file on a system. By periodically recalculating these hashes and comparing them to the secured originals, an administrator can detect if a file has been **corrupted or modified** by an intruder.

• **Digital Signatures:** A hash function is an essential part of the digital signature process. A hash of the message is created and then encrypted with the sender's private key to provide **origin authentication** and **non-repudiation**.

• **Public-Key Certificates:** Hash codes are generated for unsigned certificates during the creation of a **signed digital certificate**, which binds an identity to a public key.

• **Proactive Password Management (Bloom Filters):** Hash functions are used to build **Bloom filters**, which are efficient tables that allow a system to quickly check if a proposed new password is part of a **dictionary of weak passwords**

## ***5. Explain the basic operation of asymmetric block encryption algorithms.***
Asymmetric encryption (Public-Key) uses a **mathematically linked key pair** to secure data. Unlike symmetric encryption, the keys for encryption and decryption are different.
### Core Components
- **Public Key:** Distributed openly; used by the sender to **encrypt** data.
    
- **Private Key:** Kept secret by the receiver; used to **decrypt** data.
    
- **Algorithm:** Uses complex mathematical functions (e.g., prime factorization in RSA) to ensure the private key cannot be derived from the public key.
### Operational Steps
1. **Key Generation:** The receiver generates a public/private key pair.
    
2. **Encryption:** The sender transforms **plaintext** into **ciphertext** using the receiver’s **public key**.
    
3. **Transmission:** The ciphertext is sent over an insecure channel.
    
4. **Decryption:** The receiver uses their **private key** to revert the ciphertext back to plaintext.
    
### Key Functional Requirements
- **Confidentiality:** Only the private key holder can read the message.
    
- **Authentication/Digital Signatures:** Encrypting with a private key proves the sender's identity (non-repudiation).
    
- **Key Exchange:** Securely sharing a secret key for faster symmetric encryption (e.g., Diffie-Hellman).
## ***6. Present an overview of the digital signature mechanism and explain the concept of digital envelopes.***
A **digital signature** provides **authentication, data integrity, and non-repudiation**. The sender hashes the message and signs the hash using their **private key**, while the receiver verifies the signature by recomputing the hash and using the sender’s **public key**.

A **digital envelope** ensures **confidentiality** by encrypting the message with a **symmetric key**, which is then encrypted using the receiver’s **public key**. This combines the efficiency of symmetric encryption with the secure key exchange of public-key cryptography.
## ***7. Explain the significance of random and pseudorandom numbers in cryptography.***
• **Pseudorandom Number Generators (PRNGs):** These use **deterministic algorithms** to produce sequences that satisfy statistical randomness tests. While efficient, they are technically predictable if the underlying algorithm and input key are known.

• **True Random Number Generators (TRNGs):** These rely on **non-deterministic** sources, typically measuring unpredictable **natural processes** such as radiation, gas discharge, or leaky capacitors. These are increasingly provided on modern processors to provide higher security
## ***8. Explain the principle of operation of the symmetric block ciphers DES and 3DES and their modes of operation.***
**DES** is a symmetric block cipher that encrypts **64-bit blocks** using a **56-bit key**, but it is now considered insecure due to vulnerability to brute-force attacks.

**3DES** improves DES security by applying the DES algorithm **three times** with multiple keys, increasing the effective key length, though it remains **slow and limited by a 64-bit block size**.

Both use **modes of operation** to encrypt data longer than one block; the simplest is **ECB**, which encrypts blocks independently but is insecure due to visible patterns, leading to the use of more secure modes.
## ***9.  Explain the principle of operation of the asymmetric ciphers RSA and Diffie-Hellman.***
**RSA** is an asymmetric cryptographic algorithm that uses a **public–private key pair** for encryption and digital signatures. Data encrypted with one key can only be decrypted with the other, making RSA suitable for **confidentiality, authentication, and key distribution**.

**Diffie–Hellman** is an asymmetric protocol used to **securely establish a shared secret** over an insecure channel. The shared secret is then used for **symmetric encryption**, but Diffie–Hellman itself does not encrypt data or provide digital signatures.
## ***10. Description the most important encryption schemes.***
The most important encryption schemes include **symmetric, asymmetric, and hybrid approaches**.  
**Symmetric encryption** uses a shared secret key and includes algorithms such as **DES, 3DES, and AES**, with **AES** being the current secure standard.  
**Asymmetric encryption** uses public–private key pairs, with **RSA** for encryption and digital signatures, **Diffie–Hellman** for key exchange, and **ECC** providing strong security with smaller keys.

In addition, **hash functions** (e.g., SHA-256) support integrity and authentication, while **hybrid mechanisms** such as **digital envelopes** combine symmetric and asymmetric encryption to achieve both efficiency and secure key distribution.
# Lecture 3 - User Authentication
## ***1. Discuss the four general means of authenticating a user’s identity.***
The four general means of authenticating a user’s identity are based on **knowledge, possession, and biometrics (static and dynamic)**. Authentication can rely on **something the user knows** (e.g., passwords or PINs) or **something the user possesses** (e.g., smart cards or tokens).

It can also be based on **something the user is**, using static biometric traits like fingerprints or iris scans, or **something the user does**, using dynamic behavioral patterns such as voice or typing rhythm. Combining multiple methods increases security.

## ***2. Explain the mechanism by which hashed passwords are used for user authentication.***
Hashed passwords are used for authentication by **storing a hash of the password instead of the password itself**. During registration, the system combines the password with a **random salt**, hashes it, and stores the salt and hash.

During login, the entered password is hashed again using the same salt and compared to the stored hash. If they match, access is granted. Using salts and **slow hash functions** protects against password theft, rainbow table attacks, and brute-force attacks.
## ***3. Understand the use of the Bloom filter in password management.***
A **Bloom filter** is used in password management (proactive password checking) to **efficiently reject weak or commonly used passwords**. It stores hashed representations of weak passwords in a compact bit array.

When a user chooses a password, its hashes are checked against the filter; if all corresponding bits are set, the password is rejected. Bloom filters are **fast and space-efficient**, with no false negatives, though they may occasionally produce false positives.
## ***4. Present an overview of token-based user authentication.***
**Token-based authentication** verifies a user’s identity using **something the user possesses**, such as a card or hardware device. Tokens include **memory cards**, **smart cards**, and **electronic ID cards (eID)**.

Authentication is performed using **static data**, **one-time passwords**, or **challenge–response protocols**. Token-based systems are most secure when combined with a **PIN or password** as part of multifactor authentication, though they can be vulnerable to **loss or theft**.

## ***5. Discuss the issues involved and the approaches for remote user authentication.***
Remote user authentication verifies a user’s identity over an **insecure network**, making it vulnerable to threats such as **eavesdropping, replay attacks, credential theft, Trojan horses, and denial-of-service attacks**.

To address these issues, systems use **challenge–response protocols**, **encryption**, and **multifactor authentication**, ensuring that secrets are not transmitted directly and that each authentication attempt is unique and resistant to replay.

## ***6. Summarize some of the key security issues for user authentication.***
User authentication faces threats from **password weaknesses**, **network attacks**, **token/biometric issues**, and **operational attacks**. Passwords can be guessed, brute-forced, or stolen from poorly protected storage. Network threats include **eavesdropping, replay attacks, and Trojans**, while tokens and biometrics can be lost, stolen, or spoofed. Operational attacks such as **Denial of Service** or hijacking authenticated sessions also pose significant risks.
# Lecture 4 - Access Control

## ***1. Explain how access control fits into the broader context that includes authentication, authorization, and audit.*** 
Access control is the central mechanism that regulates the use of system resources according to a security policy and relies on authentication, authorization, and auditing. 
**Authentication** verifies the identity of a user, process, or device before any access decision is made.
**Authorization** determines what actions an authenticated subject is allowed to perform based on policies such as DAC, RBAC, or ABAC. 
**Access control enforcement** then grants or denies the requested operation by mediating between the subject and object. 
**Auditing** records security-relevant events to enable monitoring, accountability, and investigation of violations.

## ***2. Define the three major categories of access control policies.***
There are three main access control policy categories used to regulate how system resources are accessed:
- **Discretionary Access Control (DAC)** bases access on user identity and allows resource owners to grant permissions to others.
- **Mandatory Access Control (MAC)** enforces system-wide rules using security labels and clearances, such as “no read up” and “no write down,” to protect sensitive information. 
- **Role-Based Access Control (RBAC)** assigns permissions based on user roles rather than individual identities. 
- **Attribute-Based Access Control (ABAC)** is a modern approach that makes decisions using attributes of the subject, object, and environment.

## ***3. Distinguish among subjects, objects, and access rights.***
Subjects, objects, and access rights are the core components of an access control system and are often organized in an access matrix. 

**Subjects** are active entities, such as users or processes, that access resources and are identified by unique IDs with associated privileges. 

**Objects** are passive resources, such as files, directories, or devices, that contain or receive information and are assigned security classifications. 

**Access rights** define how a subject may interact with an object, such as read, write, or execute. These rights are recorded in the access matrix to specify exactly which actions each subject is permitted to perform on each object.

## ***4. Describe the   UNIX file access control model.***
The UNIX file access control model is an implementation of discretionary access control that regulates access to files and directories based on user identity and permissions. It is built around **inodes**, which store file metadata and permission bits, and directories organized in a hierarchical structure. 

Traditional UNIX uses a **three-class model** (owner, group, and others) with read, write, and execute permissions. 

Special bits such as **SetUID, SetGID, and the sticky bit** allow controlled privilege elevation, while the **superuser** has unrestricted access.

Modern UNIX systems extend this model with **Access Control Lists (ACLs)** to provide more fine-grained permission control.

## ***5.  Discuss the principal concepts of role-based access control.***
Role-Based Access Control (RBAC) manages access based on **user roles** rather than individual identities, assigning permissions to roles that users inherit. 
The **base model (RBAC0)** defines Users, Roles, and Resources/Permissions, linking users to roles and roles to permissions. 
**Role hierarchies (RBAC1)** allow inheritance of permissions from subordinate to superior roles, while **constraints (RBAC2)** enforce rules like mutually exclusive roles, cardinality limits, and prerequisite roles. 
The **consolidated model (RBAC3)** combines hierarchies and constraints for flexible, secure access management. RBAC simplifies administration by separating user-role assignments, role-permission definitions, and application-role mappings, making it ideal for organizations with many users performing similar functions.


## ***6. Discuss the principal concepts of attribute-based access control.***
Attribute-Based Access Control (ABAC) regulates access based on **attributes of the subject, object, and environment**, offering flexibility beyond fixed identities or roles. Access decisions are made by evaluating these attributes against formal rules, allowing or denying operations accordingly. 
ABAC policies are highly expressive, capable of implementing DAC, RBAC, or MAC concepts, but can be complex and performance-intensive. It is widely used in modern systems, including web and cloud services, often via **XACML**. ABAC integrates with **ICAM frameworks**, linking attributes to digital identities and governing access through policy management.

## ***7. Explain the identity, credential, and access management model.***
The ICAM (Identity, Credential, and Access Management) model manages digital identities, credentials, and access control to create trusted representations of individuals and non-person entities (NPEs). 
It consists of four pillars: 
- **Identity Management**, which establishes and maintains trustworthy digital identities; 
- **Credential Management**, which handles the lifecycle of tokens binding identities to credentials; 
- **Access Management**, which governs logical and physical access through resource, privilege, and policy management
- **Identity Federation**, which enables trust and secure access across organizational boundaries. ICAM emphasizes lifecycle management, secure credential issuance, and policy-driven access control to ensure reliable identity-based security.

## ***8. Explain the concept of identity federation and its relationship to a trust framework.***

**Identity Federation** enables organizations to trust digital identities, attributes, and credentials issued by external entities, supporting secure cross-organization collaboration. 
It addresses two main questions:
Trusting external identities accessing internal systems
Vouching for internal identities collaborating externally
Federation involves three parties: 
- **Identity Service Provider**
- **Relying Party**
- **User**
A **Trust Framework** underpins federation by standardizing processes (e.g., OITF), providing certification and neutrality (via OIX), enabling high-volume attribute exchange (AXN), and ensuring governance through assessors, auditors, and dispute resolvers. Essentially, identity federation allows secure identity sharing, while the trust framework defines and enforces the rules for that trust.
# Lecture 5 - Trusted computing and multilevel security
### ***1.  Explain the Bell-LaPadula (BLP) model and its relevance to trusted computing***
The Bell–LaPadula (BLP) model is a formal security model designed to ensure confidentiality in multilevel security systems by controlling access based on security levels. It enforces the _simple security property_ (“no read up”) and the _-property_ (“no write down”) to prevent unauthorized information disclosure. The model is implemented through a trusted reference monitor that mediates all access and can mathematically prove system security. BLP also helps protect against Trojan horse attacks by preventing sensitive data from being written to lower security levels. However, it focuses only on confidentiality and has limitations such as lack of downgrade support and incompatibility with integrity models.
## ***2. Summarize other formal models for computer security.***
Beyond Bell–LaPadula, several security models address integrity and conflict-of-interest requirements. 
The **Biba model** focuses on data integrity, enforcing “no write up” and “no read down” rules to prevent low-integrity data from corrupting high-integrity data. 

The **Clark–Wilson model** is used in commercial systems and ensures integrity through well-formed transactions, separation of duties, and controlled transformation of data. 

The **Chinese Wall model** prevents conflicts of interest by restricting access to competing datasets once one has been accessed. 

In addition, access control policies include **DAC**, **MAC**, **RBAC**, and **ABAC**, which regulate access based on ownership, labels, roles, or attributes respectively.

## ***3. Explain the concept of trusted systems***
Trusted systems are designed to enforce a defined security policy with a high level of assurance and user confidence. Their core is the **Trusted Computing Base (TCB)**, the minimal set of hardware and software responsible for enforcing security and resistant to tampering. 

A key component is the **reference monitor**, which enforces all access control and must provide complete mediation, isolation, and verifiability. Assurance and evaluation processes are used to prove that the system correctly implements its security policy. 

Trusted systems are especially effective against Trojan horse attacks by enforcing mandatory access controls that prevent sensitive data from being leaked.

## ***4. List and explain the properties of a reference monitor and explain the relationship between a reference monitor and a security kernel database.*** 
A reference monitor is a core component of a trusted system that controls all access between subjects and objects according to defined security policies such as Bell–LaPadula. It must provide **complete mediation**, ensuring every access attempt is checked, **isolation** to prevent tampering, and **verifiability** so its correctness can be mathematically proven. 
The reference monitor relies on the **security kernel database**, which stores security clearances and classifications used in access decisions. For each access request, the monitor compares these parameters against security rules like “no read up” and “no write down.” The database is protected by the monitor and authorized changes are logged for auditing purposes.
