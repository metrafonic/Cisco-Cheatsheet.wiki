# Basic Configuration w Auth:

##  Change Hostname:

    > enable
    # configure terminal
    (config)# hostname nyhostname
    (config)# exit

##  Enable Secret:

    (config)# enable secret newsecret

##  Password for vty & comm-port login:

**VTY:**

    > enable
    # configure terminal
    (config)# line vty 0 15
    (config-line)# login local
    (config-line)# exit

**COM-PORT:**

    > enable
    # configure terminal
    (config)# line con 0
    (config-line)# login local
    (config-line)# exit

**Add the local user:**

    (config)# username admin secret [newpasswd]
    (config)# exit

##  Save Config:

    # copy running-config startup-config
    # show startup-config
