# cisco-class-1
# Setup Doc

## Navigating IOS

### The Modes

- Switch> is User EXEC mode
- Switch# is Privileged EXEC mode
- Switch(config)# is Global config mode
- Switch(config-line)# is Line config mode
- Switch(config-if)# is Interface config mode

### Enter Privileged EXEC mode

1. Switch> enable
2. Switch#

### Go back to User EXEC mode

1. Switch> enable
2. Switch# disable
3. Switch>

### Enter Global config mode

The short form is conf t

1. Switch> enable
2. Switch# configure terminal
3. Switch(config)#

### Enter Console line config mode

1. Switch> enable
2. Switch# configure terminal
3. Switch(config)# line console 0
4. Switch(config-line)#

### Enter VTY line config mode

1. Switch> enable
2. Switch# configure terminal
3. Switch(config)# line vty 0 15
4. Switch(config-line)#

### Enter Interface config mode

1. Switch> enable
2. Switch# configure terminal
3. Switch(config)# interface fastethernet 0/1
4. Switch(config-if)#

### Go back one level

1. Switch(config-if)# exit
2. Switch(config)#

### Go straight to Privileged EXEC mode

Ctrl + Z does the same thing.

1. Switch(config-if)# end
2. Switch#

---

## Keyboard Shortcuts

- Tab: finishes a partly typed command
- Ctrl + C: cancels the current command or leaves config mode
- Ctrl + A: moves the cursor to the start of the line
- Ctrl + E: moves the cursor to the end of the line
- Ctrl + Z: returns to Privileged EXEC mode
- Ctrl + Shift + 6: stops a running process
- Up and Down keys: scroll through earlier commands
- Space: shows the next page of long output
- Enter: shows the next line of long output

---

## Getting Help

### List all available commands

This works in any mode.

1. Switch# ?

### See what can come after a command

Type the command, a space, then a question mark.

1. Switch# show ip ?

### List commands that start with certain letters

Type the letters and a question mark with no space.

1. Switch# s?

---

## Basic Device Configuration

### Name a device

1. Switch# configure terminal
2. Switch(config)# hostname (type name here)

### Secure Privileged EXEC mode

1. Switch# configure terminal
2. Switch(config)# enable secret (password here)
3. Switch(config)# exit

### Secure the console line

1. Switch# configure terminal
2. Switch(config)# line console 0
3. Switch(config-line)# password (password here)
4. Switch(config-line)# login
5. Switch(config-line)# end

### Secure the VTY lines

1. Switch# configure terminal
2. Switch(config)# line vty 0 15
3. Switch(config-line)# password (password here)
4. Switch(config-line)# login
5. Switch(config-line)# end

### Encrypt all plain-text passwords

1. Switch(config)# service password-encryption


### Create a banner message

The # signs mark the start and end of the message.

1. Switch# configure terminal
2. Switch(config)# banner motd "write banner here"

---

## Save Configurations

### Save the configuration

The short form is copy run start

1. Switch# copy running-config startup-config

### View the running configuration

1. Switch# show running-config

### View the startup configuration

1. Switch# show startup-config

### Restart the switch

1. Switch# reload

### Delete the saved configuration

1. Switch# erase startup-config
2. Switch# reload

### Save the configuration

1. Switch# copy running-config

---

## IP Addressing

A switch works at Layer 2, so it only needs an IP address for remote management.

### Enter the management interface (SVI)

1. Switch(config)# interface vlan 1
2. Switch(config-if)#

### Set the IP address and subnet mask

1. Switch(config-if)# ip address "ip address and subnet here"

### Turn the interface on

1. Switch(config-if)# no shutdown

### Turn the interface off

1. Switch(config-if)# shutdown

---

## Verify Connectivity

### Show interface info

1. Switch# show interfaces
2. Switch# show interfaces vlan 1

### Show the IP settings of an interface

1. Switch# show ip interface vlan 1

### ping IP address

1. Switch# ping "ip address here"

## Configuring interfaces on a router

### Entering the gigabitEthernet ports
1. R1> enable
2. R# config t
3. R1(config)# interface gigabitEthernet "port number here"
4. R1(config-if)#

### Assigning a Ip address 
1. R1(config-if)# Ip address "Ip address and Subnet Mask goes here"
2. R1(config-if)# No shutdown
3. R1(config-if)# exit

## To verify interface configuration
1. R1> enable
2. R1# show ip interface brief