# ***Ops 401 Reading 14***

# Reading
## The Pros and Cons of Network Intrusion Detection Systems

### 1. List 2 differences between firewalls and an IDS?
    - Function: Firewalls are used to prevent unauthorized access to a network by blocking incoming traffic that does not meet certain security criteria, while allowing authorized traffic to pass through. On the other hand, IDS are designed to monitor network traffic for signs of suspicious activity, such as attempts to exploit vulnerabilities or unauthorized access, and alert security teams if they detect such activity.

    - Response: Firewalls typically respond to security threats by blocking traffic, dropping packets or terminating connections. IDS, on the other hand, can be configured to take different actions in response to detected threats, such as logging the event, sending an alert to security personnel, or even blocking the offending traffic. Unlike firewalls, IDS can also detect attacks that bypass firewall defenses.

### 2. Under what circumstances would you choose a network-based IDS over a host-based IDS?
    - Choosing between a network-based IDS (NIDS) and a host-based IDS (HIDS) depends on the specific security needs and requirements of an organization. NIDS can monitor all network traffic, while HIDS can be more practical for organizations with limited resources or critical servers that need to be protected. Compliance requirements and specific use cases can also influence the choice between NIDS and HIDS.

### 3. Name 3 major drawbacks of a NIDS?
    - They won't prevent incidents by themselves.
    - An experinced engineer is needed to administer them.
    - They don't process encrypted packets.

### Things I want to know more about