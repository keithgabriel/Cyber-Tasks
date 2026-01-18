# Website Cloning Using Social Engineer Toolkit (SET)

## 1. Lab Overview
This documentation describes a website cloning attack performed using the Social Engineer Toolkit (SET) in a controlled and authorized lab environment. The purpose of this exercise is to demonstrate how phishing attacks work and how attackers harvest credentials through cloned websites.

---

## 2. Lab Environment
- **Attacker Machine:** Kali Linux  
- **Attacker IP Address:** 10.6.6.1  
- **Target Website:** http://dvwa.vm  
- **Target IP Address:** 10.6.6.13  
- **Tool Used:** Social Engineer Toolkit (SET)

---

## 3. Launching the Social Engineer Toolkit

SET was launched with root privileges to allow full functionality.

```bash
sudo su
setoolkit
The terms and conditions were accepted to proceed.

📸 Screenshot reference: SET launch screen

4. Selecting Website Cloning Options
Inside SET, the following menu options were selected step by step:

mathematica
Copy code
1) Social-Engineering Attacks
2) Website Attack Vectors
3) Credential Harvester Attack Method
2) Site Cloner
The Site Cloner option allows SET to replicate a legitimate website and capture credentials entered into the cloned page.

📸 Screenshot reference: Website attack vector and site cloner selection

5. Site Cloner Configuration
SET requested configuration details for the attack:

IP address for POST back: 10.6.6.1

URL to clone: http://dvwa.vm

SET successfully cloned the DVWA login page and hosted it on the attacker machine.

📸 Screenshot reference: Site cloning configuration

6. Executing the Website Cloning Attack
When a victim navigates to the attacker’s IP address (http://10.6.6.1), they are presented with a cloned version of the DVWA login page.

The page appears legitimate, increasing the likelihood that users will enter their credentials without suspicion.

📸 Screenshot reference: Cloned phishing login page

7. Credential Harvesting
After the victim submitted login credentials, SET captured the information and displayed it in the terminal.

Example output:

pgsql
Copy code
POSSIBLE USERNAME FIELD FOUND: username=ladies@gmail.com
POSSIBLE PASSWORD FIELD FOUND: password=Hash1234
📸 Screenshot reference: Captured credentials displayed in SET

8. Report Generation and Review
Once the attack was stopped, SET automatically generated an XML report containing the harvested credentials.

Report location:

bash
Copy code
/root/.set/reports/
The report was viewed using:

bash
Copy code
cat /root/.set/reports/<report-name>.xml
📸 Screenshot reference: XML report showing harvested credentials

9. Analysis of Results
Data Captured
Username

Password

Form submission parameters

CSRF token

Why the Attack Was Successful
The cloned website looked identical to the legitimate site

Users trusted the familiar login interface

The URL was not carefully inspected by the user

10. Security Lessons Learned
Users should always verify URLs before entering credentials

Security awareness training is essential

Phishing detection and prevention tools should be implemented

Multi-factor authentication reduces the impact of stolen credentials

11. Ethical Considerations
This lab was conducted strictly for educational purposes in a controlled environment. Website cloning and credential harvesting are illegal without proper authorization and must only be performed for approved security testing.

12. Conclusion
This exercise demonstrated how attackers can use website cloning techniques to harvest credentials using the Social Engineer Toolkit. The lab highlights the importance of user awareness and strong security controls in preventing phishing attacks.