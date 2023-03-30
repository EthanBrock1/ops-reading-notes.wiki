# ***Ops 301 Reading 14***


## **What is Group Policy and What Role Does It Play in Data Security?**

1. What role does Group Policy play in Windows Active Directory?
    - provides a centralized place for administrators to manage and configure operating systems, applications, and users’ settings.
2. Name and describe different ways GPOs can benefit security.
    - **Password Policy:** Passwords that aren’t regularly rotated, are too simple or use common passphrases are at risk of being hacked through brute force. GPOs can be used to establish password length, complexity and other requirements.
    - **Systems Management:**  GPOs can be used to simplify tasks that are at best mundane and at worst critically time-consuming. You can save yourself hours and hours of time configuring the environment of new users and computers joining your domain by using GPOs to apply a standardized, universal one.
    - **Health Checking:** GPOs can be used to deploy software updates and system patches to ensure your environment is healthy and up to date against the latest security threats.
3. How can the acronym “LSDOU” help you figure out which policies are in effect?
    -  The order that GPOs are processed is known as LSDOU, which stands for local, site, domain, and organizational unit. The local computer policy is the first to be processed, followed by the site level to domain AD policies, then finally into organization units. If there happen to be conflicting policies in LSDOU, the last applied policies win out.


    ### Things I want to lean more about.