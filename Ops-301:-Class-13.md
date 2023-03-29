# ***Ops 301 Reading 13***

## **What is Active Directory?**

1. What exactly is “Active Directory” and are the key services it provides?
    - Active Directory (AD) is Microsoft’s directory and identity management service for Windows domain networks.
    - ### **Key Service:** 
        - Active Directory Domain Services (AD DS) – the core Active Directory service used to manage users and resources.
        - Active Directory Lightweight Directory Services (AD LDS) – a low-overhead version of AD DS for directory-enabled applications.
        - Active Directory Certificate Services (AD CS) – for issuing and managing digital security certificates.
        - Active Directory Federation Services (AD FS) – for sharing identity and access management information across organizations and enterprises.
        - Active Directory Rights Management Services (AD RMS) – for information rights management (controlling access permissions to documents, workbooks, presentations, etc.)
2. What are the differences between a domain, forest, and tree in Active Directory?
    - A **domain** is a collection of objects (e.g. users, devices) that share the same Active Directory database. A domain is identified by a DNS name like company.com.
    - A **tree** is a collection of one or more domains with a contiguous namespace (they have a common DNS root name like marketing.company.com, engineering.company.com, and sales.company.com).
    - A **forest** is a collection of one or more trees that share a common schema, global catalog, and directory configuration—but aren’t part of a contiguous namespace. The forest typically serves as the security boundary for an enterprise network.
3. How can objects (e.g. users, devices) within a domain be grouped?
    - AD groups can be created and managed using the Active Directory Users and Computers (ADUC) management console, which is a Microsoft Management Console.
4. Explain the benefits of Active Directory, as you would to a family member.
    - Active Directory lets admins to control what users can access instead of having a lot of crap to sort through to get what they need, instead they only have what the need to sort through.

    ### Things I want to know more about.