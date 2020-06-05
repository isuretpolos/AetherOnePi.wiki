(work in progress)

# Setup the Raspberry Pi (3/4)
## Install the Operating System
Follow the [easy tutorial](https://www.youtube.com/watch?v=RQ6JvnXwDCM) on youtube.

## Install JDK 8
AetherOnePi runs still on [Java 1.8](https://www.linuxbabe.com/desktop-linux/install-oracle-java-8-debian-jessie-raspbian-jessie-via-ppa), not 11 or higher, because most of its basic code is based on Processing 3.x. When we will switch to Processing 4.x one day, or maybe divide the components of the project into gui / server, then we also will switch towards Java 11+.


## Enable the TRNG Hotbits
For unknown reasons the Raspian OS has not enabled by default the TRNG. You can easily enable it with two commands:

    sudo apt-get install netpbm
    sudo apt-get install rng-tools

For testing if that works just type:

    sudo cat /dev/hwrng  | rngtest -c 1000

You should see a line with "rngtest: FIPS 140-2 failures: 0". A failure is a pattern in the random generator, which could be exploit by an hacker when using the randomness for cryptology. Natural or true randomness does not show exploitable patterns, therefore "failures: 0" should show up.

## Chronjob for rebooting at midnight
Because a Raspberry Pi is not a very stable server machine, you need to reboot at least every 24 hours. This assures that no memory leaks or other problems with the ARM-architecture prevents the functioning of the AetherOnePi server.

Add a new entry to the crontab with:

    crontab -e

Then add this line:

    0 0 * * * /sbin/reboot

Exit with ESC then :wq

# Install the AetherOnePi software
## Download the latest release
- [Releases](https://github.com/isuretpolos/AetherOnePi/releases) or watch the video ["AetherOnePi - How to download the last version"](https://www.youtube.com/watch?v=rUDjjWe6PtA&feature=youtu.be)
- [Beta Builds](https://github.com/isuretpolos/AetherOnePi/actions) ... click on a build, the "artifact" can be donwloaded from the upper right corner if the build was a success

## start.sh
Create a start.sh script for automatically (re)starting the aetherOne server:

    vim start.sh

Insert this content:

    sudo killall java
    rm nohup.out
    nohup sudo /home/pi/java/jdk1.8.0_144/bin/java -jar -Xmx1024m AetherOnePi-1.1.0.jar &

Then give it also some executable rights:

    chmod 766 start.sh

In order to run the script, just type:

    ./start.sh

The application now should run in the background thanks to the nohup and the "&" at the end of the line. For checking how it is doing read the nohup.out file:

    sudo less nohup.out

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