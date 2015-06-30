# IP Settings:

##  Set IP address & enable interface:
    
    (config)# interface g0/0
    (config-if)# ip address 10.1.1.2 255.255.255.0
    (config-if)# no shutdown

**Check interfaces**

    # show ip interface brief
 
##  Configure a static route

**Recursive**

    (config)# ip route 192.168.1.0 255.255.255.0 10.0.1.2

**Directly Connected**
    
    (config)# ip route 192.168.1.0 255.255.255.0 g0/0

**Check route**

    # show ip route

