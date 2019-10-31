(work in progress)

# Setup the Raspberry Pi (3/4)
## Install the Operating System
## Enable the TRNG Hotbits
## Chronjob for rebooting at midnight
# Install the AetherOnePi software
## Download the latest release
[Releases](https://github.com/isuretpolos/AetherOnePi/releases)
## Reboot at midnight
Because a Raspberry Pi is not a very stable server machine, you need to reboot at least every 24 hours. This assures that no memory leaks or other problems with the ARM-architecture prevents the functioning of the AetherOnePi server.

Add a new entry to the crontab with:

    crontab -e

Then add this line:

    0 0 * * * /sbin/reboot

Exit with ESC then :wq

## Restart the AetherOnePi automatically
Edit the /etc/rc.local by adding a command to call the start.sh script.

    sudo vim /etc/rc.local

    #!/bin/sh -e
    #
    # rc.local
    #
    # This script is executed at the end of each multiuser runlevel.
    # Make sure that the script will "exit 0" on success or any other
    # value on error.
    #
    # In order to enable or disable this script just change the execution
    # bits.
    #
    # By default this script does nothing.
    
    # Print the IP address
    _IP=$(hostname -I) || true
    if [ "$_IP" ]; then
      printf "My IP address is %s\n" "$_IP"
    fi
    
    #ADD THIS ADDITIONAL LINE
    /home/pi/start.sh
    
    exit 0

Exit with ESC then :wq

You can test if this works by typing in "sudo reboot", then wait 5 minutes and you should still have a working AetherOnePi server application on the freshly rebooted system.

# How to use the AetherOnePi > v1.1