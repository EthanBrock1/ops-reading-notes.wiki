# ***Ops 401 Reading 19***

## Reading
## What is Amazon GuardDuty?

### 1. What are some of the IoCs that GuardDuty can detect?
    - Malware and Trojan activity
    - Unusual API calls or unauthorized access attempts
    - Suspicious network traffic and port scanning
    - Cryptojacking (unauthorized use of computing resources to mine cryptocurrency)
    - Botnet activity
    - DNS requests to known malicious domains
    - Unauthorized changes to security groups or access control lists
### 2. What are some of the data sources which GuardDuty can use?
    - AWS CloudTrail logs
    - Amazon VPC Flow Logs
    - DNS logs from Amazon Route 53
    - VPC Flow Logs from third-party firewalls and network appliances
    - DHCP logs from Amazon VPC
### 3. How does GuardDuty use access behavior to spot potential malicious activity?
    - By analyzing CloudTrail logs to detect unauthorized API calls or changes to resource permissions
    - By analyzing VPC Flow Logs to detect unusual network traffic patterns or port scanning
    - By analyzing DNS logs to detect requests to known malicious domains
    - By analyzing DHCP logs to detect changes in IP addresses or network configurations that could indicate malicious activity.

### Things I want to know more about. 