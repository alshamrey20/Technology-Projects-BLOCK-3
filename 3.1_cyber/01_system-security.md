# Exploring Your System's Security

## Task 1 --- List System Users

Run:

    cat /etc/passwd

### Screenshot

(Add screenshot here)

### Questions

1.  How many users exist on the system?
2.  Which accounts appear to be system accounts?
3.  Why do operating systems create system accounts?
There are 37 local accounts listed in /etc/passwd.
examples of system accounts include root, daemon, www-data, sshd, and systemd-network
operating system crate dedicated accounts so each service can run with only the premissions if needs
### Reflection

Explain why understanding system users is important for cybersecurity.
knowing which accounts belong on a system helps administrators spot unfamiliar accounts and identify accounts with unnecessary permissions
------------------------------------------------------------------------

## Task 2 --- Inspect Running Processes

Run:

    ps aux

### Screenshot

(Add screenshot here)

### Questions

1.  Which processes are running as `root`?
2.  Why can processes running as root be dangerous?
3.  What could happen if a malicious program ran with root privileges?
1. Examples of processes runnings as root include network manger
 wpa _supplicant lightdm and sshd
2. processed running as root can access protected files and change system setting. A bug or security flaw in one of these processes can affect the whole system
3. A malicious program running as root could steal or delete files, create new administrator accounts, or disable
    ### Reflection
I learned that ps aux shows which accounts runs each process.Giving program only the permissions they need limits the damage they can cause 
if somethings goes wrong.
What did you learn about system processes and security?

------------------------------------------------------------------------

## Task 3 --- Identify Open Network Ports

Run:

    ss -tuln

### Screenshot

(Add screenshot here)

### Questions

1.  Which ports are open?
2.  Which services appear to be listening?
3.  Why might open ports represent a security risk?

### Reflection

Explain the relationship between open ports and potential attack
surfaces.
