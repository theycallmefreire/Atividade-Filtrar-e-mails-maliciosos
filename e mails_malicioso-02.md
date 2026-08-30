<img width="1356" height="550" alt="image" src="https://github.com/user-attachments/assets/844b7fef-84b3-41a8-a217-17d174d24ce6" />
<img width="1287" height="437" alt="image" src="https://github.com/user-attachments/assets/e6cd980d-595e-4129-ac91-13341c165864" />

Time of activity: Aug 29th 2026 at 18:32

List of Affected Entities: h.harris@thetrydaily.thm

Reason for Classifying as True Positive: The email sender domain (amazon.biz) is not an official Amazon domain. Additionally, the email content uses social engineering (false delivery urgency) and contains a shortened HTTP link (bit.ly) to mask the malicious phishing destination.

Reason for Escalating the Alert: N/A (No escalation required as no endpoints clicked the link or executed malicious code; standard L1 containment applies).

Recommended Remediation Actions: 
1. Block sender domain 'amazon.biz' on Secure Email Gateway.
2. Purge the suspicious email from 'h.harris@thetrydaily.thm' inbox.
3. Block URL 'http://bit.ly/3sHkX3da12340' at firewall/web proxy level.

List of Attack Indicators:
- Email address: urgents@amazon.biz
- Domain: amazon.biz
- URL: http://bit.ly/3sHkX3da12340
