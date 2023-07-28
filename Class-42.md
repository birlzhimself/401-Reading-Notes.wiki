## Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.

Mimikatz is a powerful post-exploitation tool that can be used to gather credentials from Windows systems. It was developed by Benjamin Delpy and is widely used by both legitimate security professionals and malicious actors. Below are six credential-gathering techniques that Mimikatz is capable of performing:

Pass-the-Hash (PtH): This technique involves extracting password hashes from the local Security Account Manager (SAM) database or Active Directory Domain Controllers and then using these hashes to authenticate as legitimate users without knowing their actual passwords. It allows attackers to reuse the hashed credentials to move laterally across the network.

Pass-the-Ticket (PtT): In this technique, Mimikatz can extract Kerberos ticket-granting tickets (TGTs) from memory. These tickets can then be used to impersonate users and gain unauthorized access to resources.

Over-Pass the Hash: This technique allows attackers to modify the properties of a user's access token in memory, effectively escalating privileges and gaining administrative access.

Pass-the-Cache (PtC): This technique involves extracting cached credentials from memory, which can be useful if a user has previously logged in and the system has cached their credentials.

Pass-the-Certificate (PtCrt): With this technique, Mimikatz can extract X.509 certificates and their private keys from the Windows certificate store. Attackers can then use these certificates to authenticate and gain access to various services.

Pass-the-Key (PtK): This technique involves extracting session key material from LSASS memory, which can be used to authenticate to other systems or services within the same session.

## What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.

Defending against Mimikatz attacks is essential to maintain a secure environment. Here are four ways to mitigate such attacks:

Credential Guard: This feature is available in Windows 10 and Windows Server 2016 and later versions. It protects against PtH and PtT attacks by isolating and protecting credential data within a virtualized container called the "Isolated User Mode" (VSM). This prevents attackers from accessing plaintext credentials and hashed credentials, even if they gain administrative access.

Enhanced Memory Protections: Implementing various memory protections, such as Address Space Layout Randomization (ASLR) and Data Execution Prevention (DEP), can make it more difficult for attackers to locate and exploit memory structures where credentials are stored. These protections hinder Mimikatz's ability to extract credentials from memory.

Least Privilege and Segmentation: Limiting user privileges and network segmentation helps minimize the impact of credential theft. By following the principle of least privilege, attackers will have fewer opportunities to move laterally and access critical resources.

Monitoring and Detection: Implementing robust monitoring and intrusion detection systems can help identify suspicious activities, such as Mimikatz-like behavior. Monitoring for unusual access patterns and failed authentication attempts can alert security teams to potential credential harvesting attempts.

By combining these defenses, organizations can significantly reduce the risk of successful Mimikatz attacks and enhance their overall cybersecurity posture.