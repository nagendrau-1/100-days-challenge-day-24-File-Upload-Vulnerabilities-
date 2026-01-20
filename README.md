# 100-days-challenge-day-24-File-Upload-Vulnerabilities

File upload vulnerabilities.

Improper validation allowed attackers to execute malicious code.

File Upload Vulnerabilities occur when an application allows users to upload files without proper validation, enabling attackers to upload malicious files that can compromise the system.

Here’s a clear and security-focused breakdown for learning and awareness:

What Are File Upload Vulnerabilities?

They happen when a web app fails to properly check, sanitize, and control uploaded files. 

This can allow attackers to upload scripts, malware, or backdoors instead of safe files like images or documents.

Common Risks

•	Remote Code Execution (RCE) – Uploading a .php, .jsp, or .aspx shell and running commands on the server

•	Malware Distribution – Hosting malicious files for others to download

•	Website Defacement – Replacing pages or images

•	Data Breach – Accessing sensitive server files

•	Server Takeover – Full system compromise

Common Attack Techniques

•	Bypassing File Extension Checks

Example: shell.php.jpg

•	MIME Type Spoofing

Changing headers to p

retend it's an image

•	Null Byte Injection

Example: shell.php%00.png

•	Overwriting Files

Uploading a file with the same name as a system file

•	Path Traversal

Example: ../../shell.php

Example (Educational Only)

If a site only checks .jpg, an attacker may upload:

backdoor.php.jpg

If the server executes .php inside uploads, this can run malicious code.

Prevention & Best Practices

•	Allow only specific file types (whitelist)

•	Rename uploaded files randomly

•	Store uploads outside the web root

•	Disable execution in upload directories

•	Validate both MIME type and file content

•	Set size limits

•	Use antivirus/malware scanning

•	Apply proper file permissions

•	#FileUploadVulnerabilities

#WebSecurity

#EthicalHacking 

#CyberAwareness 

#CyberEducation

Academy: SKILLSUPRISE

Mentor: Manojkumar Koravangi




