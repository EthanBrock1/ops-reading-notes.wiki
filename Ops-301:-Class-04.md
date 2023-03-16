# ***Ops 301 Reading 04***

# **VirtualBox Network Settings Guide**

This article is relevant because it explains the netowrk settings in VirtualBox in more detail.

1. Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
    - Not Attached
2. Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
    - Bridged adapter
3. What are the three options of promiscuous mode and what does each do?
    - **Deny** - any traffic not intended to the virtual network adapter of the VM is hidden from the VM.
    - **Allow VMs** - All traffic is hidden from the VM network adapter except the traffic transmitted to and from other VMs.
    - **Allow All** - There are no restrictions in this mode. VM network adapter can see all incoming and outgoing traffic.
4. What is Port Forwarding?
    - The process of intercepting traffic addressed to the appropriate IP address and port in addition to redirecting that traffic to a different IP address and/or port.

    ### Things I want to learn more about