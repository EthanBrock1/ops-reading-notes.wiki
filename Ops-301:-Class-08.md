# ***Ops 301 Reading Ops***

# **Computer Network - AAA (Authentication, Authorization and Accounting)**

1. Explain each of the three A’s as you would to a non-technical family member. 
    - **Authentication:** Makeing sure someone is who they say, similar to checking someones ID
    - **Authorization:** Makeing sure that someone can't access stuff they shouldn't have access to, similar to security clearance.
    - **Accounting:** Monitoring and capturing events by someone on the network, same as setting up cameras at home to see whats is happening at all times around your house and recording the events that occur.
2. What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
    -  If the ACS server fails to authenticate, the administrator should mention using the local database of the device as a backup.
3. What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
    - The client or Network Access Server (NAS) sends authentication requests to the ACS server and the server takes the decision to allow the user to access the network resource or not according to the credentials provided by the user. 

# **RADIUS Concepts**

1. What are the benefits of using RADIUS for authentication and authorization?
    - RADIUS enables a company to maintain user profiles in a central database that all remote servers can share. Heightend security and better effeciency
2. What is RADIUS and what does it stand for?
    - **Remote Authentication Dial-in User Service** It is a network protocol that is commonly used to authenticate and authorize users attempting to connect to embedded routers, modem servers, software, and wireless apps.
3. Research: What encryption algorithms does RADIUS use?
    - MD5 XORing with a shared secret.