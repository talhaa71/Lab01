1\.       Checks such as the launch never opening port 22 should be placed in a delivery pipeline before a commit is merged onto the main branch. If the commit fails the check it never reaches the main branch, and the developer can correct their mistakes before their fault makes any meaningful impact. In AWS, the IAM Access Analyzer checks policies against AWS best practices, which can be used as a base checklist, and modified to fit a specific system (AWS, n.d.).  
2\.       Bool may allow someone without MFA and an access key to bypass MFA, BoolifExists requires aws:MultiFactorAuthPresent or blocks the request.  
3\.       If someone changes IAM access to allow, or a new policy sets IAM access to allow, deny will override the allow and prevent privilege escalation.  
4\.       If an attacker took over the onboarding team, the SecurityTeam would be the most valuable to join. Under iam:CreatePolicyVersion, the attacker can create new group policies. Permission boundary limits what any user can ever do , and excludes IAM write actions (AWS, n.d.). Condition on the group name removes iam:AddUserToGroup from SecurityTeam during onboarding.  Service policy control denies iam:CreatePolicyVersion to anyone not an admin (AWS, n.d.). Setting Service control policy is the best route to follow as the right people, admins are able to create policies while new average users don’t have this permission.  
5\.       The admin password could’ve ended up in the GitHub repo and anyone with permission to the repo can see it in the history. In the docker image, anyone can pull the image to see the password. Finally, documentation containing the password can be read by anyone with access to the file or viewing the work.  
6\.       Block Public Access stops the bucket from being shared with the public; whereas TLS only permits requests over HTTPS, and not HTTP or TLS older than 1.2, regardless of who sent the request. This stops data from being viewed by attackers during transit.  
7\.       A customer managed KMS key adds a second layer of verification to read data in a bucket. A compromised account with shared permissions can read the data, a KMS key is not shared and is specific to a user (AWS, n.d.). The KMS key can be disabled to prevent a user from reading data instantly, and it logs the details of the use of the key in CloudTrail. Administrators have permissions to create, enable, disable, delete, and update KMS keys for users, where as people who use it can encrypt, decrypt and generate data kay using the KMS key. It costs \$1 per month for each customer managed key, and additional for API requests beyond the free tier (AWS, n.d.). A failure for KMS is if the key is lost or disabled, the data becomes permanently locked and unreadable.  
8\.        

|   | Principal | Action | Resource | Request Context | Which statement decided |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 1 | arn:aws:iam::032619915730:role/nimbus/nimbus-onboarding-svc | iam:AttachUserPolicy | user/nimbus/alice | iam:PolicyARN \= arn:aws:iam::aws:policy/AdministratorAccess | AttachOnlyTheMFAGuardPolicy |
| 2 | arn:aws:iam::032619915730:role/nimbus/nimbus-onboarding-svc | iam:AttachUserPolicy | user/nimbus/alice | iam:PolicyARN \= arn:aws:iam::032619915730:policy/nimbus/Nimbus-RequireMFA | AttachOnlyTheMFAGuardPolicy |
| 3 | arn:aws:iam::032619915730:role/nimbus/nimbus-onboarding-svc | iam:CreateLoginProfile | arn:aws:iam::032619915730:user/bob-user |   | CreateAndTagNimbusUsersOnly |

 

9\.   	All four services share the instance role, and  
10\.  The lab alerts on lab01-risky-iam, risky IAM changes and lab01-signin0without-mfa, successful console sign ins without MFA. These events can be early steps of an attack, an IAM change like a new admin policy likely means an attacker has gained more privilege, and a sign-in without MFA can mean credentials are stolen and security measures are removed. If these events are only logged, it may be weeks before someone checks CloudTrail and views these events, all the while the attacker has created other backdoors into the system.  
11\.   One action is adding privilege to maintain there access such as by adding themselves to a group (Mitre, n.d.). Another one is turning off logs to hide their actions and bypass defenses (AWS, n.d.). The event trail shows turning off logs:

{

"source": \["aws.cloudtrail"\],

"detail-type": \["AWS API Call via CloudTrail"\],

"detail": {

                          	"eventSource": \["cloudtrail.amazonaws.com"\],

                          	"eventName": \["StopLogging "\]

}

}

12\.  With no SSH there is nothing on the internet to exploit, and without a key pair there is no longer a private key that can be stolen or shared. The server can be debugged through the Command Line Interface or AWS console to get the system log, which shows the reject records.  
13\.  Egress filtering stops outbound traffic from a web container, and it can block Command and control channel connections to non-traditional ports is its rules block them. However, it can not block http and https port 80 and 443, and DNS. This lets the attacker get credentials of an instance role and it gives them access to other service roles.  
14\.  Comparing the fingerprint of the console’s self singed certificate prevents man in the middle attacks (Rmeddane, 2024). An attacker may have their own certificate but the fingerprint comes from the AWS API proving it is a trusted server. A user may skip this check as the warning is quite common, and the finger print is a long string that becomes burdensome to compare as it needs to compared after every new certificate. The AWS Certificate Manger and a certificate by a public certificate authority is trusted by all bowsers by default and it renews itself compared to the self signed certificate (AWS, n.d.). HSTS instructs the browser to use HTTPS for a certain amount of time, and prevents communication over HTTP (OWASP, n.d.). Certificate transparency requires public certificate authorities to publish their certificates in append-only logs and certificates that violate logs can be spotted quickly (Mozilla, n.d.).  
15\.  HTTPS check returned https: 200, and Security Headers check returned Strict-Transport-Security which shows encryption for transmission. Ports 22 and 8080 check returned closed, S3 Gateway returned \[Gateway Available\], and security rules returned inbound from 8443 and outbound from 443 and 80, which shows a smaller attack surface. The login page returned 429 after a certain number of login attempts showing protection against password guessing.

Part G: emily already exists with status 'offboarded'

 

 

 

Amazon Web Services. (n.d.). *IAM Access Analyzer policy validation*. Retrieved November 16, 2026, from [https\://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-validation.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-validation.html)

Amazon Web Services. (n.d.). *Permissions boundaries for IAM entities*. Retrieved November 16, 2026, from [https\://docs.aws.amazon.com/IAM/latest/UserGuide/access\_policies\_boundaries.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)

 

Amazon Web Services. (n.d.). *Service control policies (SCPs)*. Retrieved November 16, 2026, from [https\://docs.aws.amazon.com/organizations/latest/userguide/orgs\_manage\_policies\_scps.html](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)

 

[https\://docs.aws.amazon.com/kms/latest/developerguide/concepts.html](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html)

 

Amazon Web Services. (n.d.-e). *AWS Key Management Service pricing*. Retrieved November 16, 2026, from [https\://aws.amazon.com/kms/pricing/](https://aws.amazon.com/kms/pricing/)

[https\://attack.mitre.org/techniques/T1098/003/](https://attack.mitre.org/techniques/T1098/003/)

 

[https\://aws-samples.github.io/threat-technique-catalog-for-aws/Techniques/T1562.008.html](https://aws-samples.github.io/threat-technique-catalog-for-aws/Techniques/T1562.008.html)

[https\://live.paloaltonetworks.com/t5/next-generation-firewall/what-is-certificate-pinning-and-how-to-deal-with-ssl-decryption/td-p/571722](https://live.paloaltonetworks.com/t5/next-generation-firewall/what-is-certificate-pinning-and-how-to-deal-with-ssl-decryption/td-p/571722)

[https\://docs.aws.amazon.com/elasticloadbalancing/latest/classic/ssl-server-cert.html](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/ssl-server-cert.html)

[https\://cheatsheetseries.owasp.org/cheatsheets/HTTP\_Strict\_Transport\_Security\_Cheat\_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Strict_Transport_Security_Cheat_Sheet.html)

[https\://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Certificate\_Transparency](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Certificate_Transparency)

 

