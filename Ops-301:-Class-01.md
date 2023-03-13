# ***Ops 301 Reading 01***

### - These articles are relevant because we are starting the Networking part of the course and the OSI model is a massive part of that. Understanding the layers and what they do will make the course more understandable. Taking an educated guess I would say that we will be using Wireshark, therefore the article discussing it gives us a starting point.
## Layers of OSI Model

- What does “OSI” stand for?
    - Open Systems Interconnection
- List the 7 layers of the OSI model and what each one is responsible for.
    - 7: Application Layer
        - Serves as a window for the application services to access the network and for displaying the received information
    - 6: Presentation Layer (Translation Layer)
        - The data from the application layer is extracted here and manipulated as per the required format to transmit over the network
    - 5: Session Layer
        - Establishment of connection, maintenance of sessions, authentication, and also ensures security
    - 4: Transport Layer
        - End-to-end delivery of the complete message
    - 3: Network Layer
        - Transmission of data from one host to the other located in different networks
        - Routing & Logical Addressing
    - 2: Data Link Layer
        - Node-to-node delivery of the message
    - 1: Physical Layer
        - Actual Physical Connection between the devices
- Which layers are the “hardware layers”? What does that mean?

    1: Network and Physical Layers are also known as hardware layers
    2:  These layers deal with actual hardware components
- Which layers are the “software layers”? What does that mean?

    1: Network, Transport, Session, Presentation, and Application layers are the Software Layers
    2: They deal with the software aspects of network communication
## What Is Wireshark and How Is It Used?

- What is Wireshark?
    - Wireshark is a network protocol analyzer, or an application that captures packets from a network connection.
- What is a packet?
    - A packet is the name given to a discrete unit of data in a typical Ethernet network
- What 3 high-level things does Wireshark accomplish?
    - 1: Packet Capture - listens to a network connection in real-time and grabs entire streams of traffic
    - 2: Filtering - Sort through all the data to find what you need
    - 3: Visualization - allows you to visualize entire conversations and network streams.


    ### Things I want to know more about.