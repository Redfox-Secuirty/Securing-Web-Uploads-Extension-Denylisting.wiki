At the forefront of cybersecurity lies an ever-present battle between web defenders and attackers; one such battleground is file uploads – an integral component of many web applications that, if neglected properly, can become an entryway for cyber threats to enter. Uploading web shells without authorization stands out as one particularly risky tactic that allows attackers to gain entry to web servers; this comprehensive guide explores this innovative method of bypassing extension denylisting to upload web shells while providing information on both its mechanics as well as strategies necessary to combat it.

# **The Threat Landscape: Denylisting and Their Vulnerabilities**

To secure file upload features, developers often employ extension denylisting, which prohibit the upload of files with extensions (.php, .exe, .js, etc.) known to be executable or harmful. Consequently, this security measure aims to prevent the direct upload of scripts that could be executed on the server to initiate a web shell or other forms of attacks. However, reliance on denylisting specific extensions can be an Achilles’ heel if not implemented with a deep understanding of the underlying server behaviour and potential bypass techniques.

## **Anatomy of an Extension Bypass Attack:**

Bypassing denylisting is not about brute force; it’s an art that combines creativity with technical acumen. Here’s how attackers typically orchestrate this type of bypass:

**1. Initial Reconnaissance:** Once reconnaissance is complete, attackers move on to identifying server types to exploit their unique characteristics.

**2. Server Type Identification:** With server type identified, attackers proceed to manipulate server behaviour to bypass security measures.

**3. Manipulating Server Behaviour:** For Apache servers, an attacker might upload a .htaccess file with directives that force the server to interpret files with a custom, non-standard extension (like .l33t) as executable PHP files. This step is about outsmarting the server into defying its own rules.

**4. Crafting and Uploading the Web Shell:** With the pathway cleared, the web shell can be uploaded using the newly allowed extension. This web shell can then act as a gateway for the attacker to execute commands, steal data, or further compromise the server.

### **Strengthening Defenses Against Extension Denylisting Bypass Techniques**

The prevention of such attacks necessitates a layered and nuanced approach to security. Here are essential strategies:

> * **Robust File Validation:** Moving beyond validation, attention to Allowlisting and server configurations is paramount for a comprehensive defense strategy.

> * **Use of Allowlisting:** Beyond Allowlisting, continuous monitoring and maintenance are critical for staying ahead of evolving threats.

> * **Security Configuration:** Ongoing vigilance against evolving threats necessitates continuous monitoring and maintenance.

> * **Regular Updates and Audits:** Essential for promptly identifying and mitigating vulnerabilities, maintaining up-to-date systems and conducting routine audits are imperative.

**Practical:**

**Goal:** Find Carlos’s secret

1. Navigate to https://portswigger.net/web-security/all-labs#file-upload-vulnerabilities > Access the following lab from the file upload vulnerabilities.

![image](https://github.com/Redfox-Secuirty/Securing-Web-Uploads-Extension-Denylisting/assets/173128884/0570f7c8-4699-4f09-b940-eb79a91d6efb)

2. Navigate to “My account” tab.

![image](https://github.com/Redfox-Secuirty/Securing-Web-Uploads-Extension-Denylisting/assets/173128884/53847ddf-2bd8-4204-be74-4bfb5dd3656f)

3. Login with the default credentials (wiener: peter).

![image](https://github.com/Redfox-Secuirty/Securing-Web-Uploads-Extension-Denylisting/assets/173128884/ab420c63-ed1d-40a6-bf27-5269dac3ca99)

4. Try uploading a image file with .png extension and you may notice that you are successfully able to upload an image file.

![image](https://github.com/Redfox-Secuirty/Securing-Web-Uploads-Extension-Denylisting/assets/173128884/c62c2cb5-15d7-4b3c-8e1d-30ddb113fef7)

5. During penetration testing, an attempt to upload a web shell with a “.php” extension may initially seem futile due to server restrictions on allowable file extensions. This limitation often leads to a moment of discouragement, where many might consider abandoning this avenue of attack. However, for those testing Apache servers (in this lab), the presence of a “.htaccess” file can be a game-changer. This configuration file for Apache allows for detailed management of server behaviour, including how file types are handled. By crafting a custom “.htaccess” file, pentesters can redefine server rules to accept and execute files with non-standard extensions, effectively bypassing the extension denylisting. This method highlights the importance of understanding server specifics and leveraging them to circumvent seemingly strict upload policies.

6. Next go back to the “My Account” tab.

7. Upload any text file.

![image](https://github.com/Redfox-Secuirty/Securing-Web-Uploads-Extension-Denylisting/assets/173128884/7caefbef-e022-4d46-a636-1137f960f1e0)

8.Intercept the “Upload” request using Burp Suite.

![image](https://github.com/Redfox-Secuirty/Securing-Web-Uploads-Extension-Denylisting/assets/173128884/d0c9c637-4e24-497f-93f0-5a0a83812277)

9. Observe the file name parameter and remove any contents of the original file.

![image](https://github.com/Redfox-Secuirty/Securing-Web-Uploads-Extension-Denylisting/assets/173128884/e0181b67-bd98-4a22-9751-1c9243a55fa8)

10. Change the filename parameter to “.htaccess” and add the following in the body of the request AddType application/x-httpd-php .l33t and click “Forward”.

![image](https://github.com/Redfox-Secuirty/Securing-Web-Uploads-Extension-Denylisting/assets/173128884/31548cfc-b9c5-4599-92e8-f14b905a9a86)

11. This step involves modifying the request to upload a “.htaccess” file, instructing the server to treat files with the custom “.l33t” extension as executable PHP scripts, thereby bypassing the restriction on executing files with standard executable extensions.

12. Next go back to the file upload page, upload a random “image” file with “.png” extension and intercept the upload request.

13. Change file name parameter to “exploit.l33t”, Add the following <?php echo file_get_contents(‘/home/carlos/secret’); ?> to the body of the request and click “Forward”.

![image](https://github.com/Redfox-Secuirty/Securing-Web-Uploads-Extension-Denylisting/assets/173128884/1b64d37a-11c6-4812-af44-080c05e908c3)

14. This step updates the file name in the request to “exploit.l33t” and incorporates a PHP script into the request body. You may change this script to any php shell code according to your need in real world scenarios). In our case this script is designed to read and display the contents of the file located at ‘/home/carlos/secret’.

15. Go back to the “My Account” tab, Right-click the image icon and select the “Open image in new tab”.

![image](https://github.com/Redfox-Secuirty/Securing-Web-Uploads-Extension-Denylisting/assets/173128884/9096b3ea-2121-4362-9dd3-1f4f9d4c5d87)

16. Observe that we retrieve the goal of this lab that is to retrieve the Carlos’s secret.

![image](https://github.com/Redfox-Secuirty/Securing-Web-Uploads-Extension-Denylisting/assets/173128884/cb3a0c9d-5bf1-4a61-8b40-e4d08349165c)

### **TL;DR**

The exploration of bypassing denylisting to upload web shells, demonstrated in the PortSwigger Web Security Academy’s lab, is a stark reminder of the game between cyber attackers and defenders. It not only showcases the attackers’ ingenuity in finding loopholes but also highlights the indispensable need for robust, layered security defenses in web applications. Through this exercise, the critical role of stringent file validation, preference for Allowlisting, and continuous security auditing is brought to the forefront, emphasizing that security is an ongoing process that requires constant vigilance and adaptation.

This scenario underscores the vital lesson for cybersecurity professionals: understanding vulnerabilities and implementing proactive, resilient strategies amid evolving cyber threats demands continuous learning and improvement.

[Redfox Security](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. If you are looking to improve your organization’s security posture, [contact us](https://redfoxsec.com/contact-us/) today to discuss your security testing needs. Our team of security professionals can help you [identify vulnerabilities and weaknesses in your systems and provide recommendations to remediate them](https://redfoxsec.com/services/).

“Join us on our journey of growth and development by signing up for our comprehensive [courses](https://training.redfoxsec.com/).”
