# ! under construction ! 2/10/2017

##Set up your environment
ACESlint requires a Linux (or Unix, BSD, MAC OS) environment. You will need _gcc_ and _libxml2_. Optionally you may elect to compile with MySQL - this will require the "devel" components of MySQL to be present on the system.

###Install Linux
You will need to obtain root-level access to a linux-ish system or install fresh on a PC. You will not need a GUI and the horsepower requirements are low (by modern workstation standards). Any modern PC that runs Win7 or better will suffice. 4GB of RAM would be a reasonable place to start. We prefer Fedora (RedHat) or Ubuntu distributions. Others will certainly work

Download _fedora_ at  
https://getfedora.org/en/workstation/download/

Download _Ubuntu_ at  
https://www.ubuntu.com/download/desktop

Our initial development machine for this project was an old Dell Vostro 200 (circa 2008) running Fedora 25 with no GUI installed. You could certainly install a GUI (Gnome, KDE etc). You could also use USB flash media to interact with the system completely off-net. The machine sat in our server room and all access to it was via SSH using the PuTTY Windows client. Getting data on and off of the system was done via _wget_ and _pscp_ (part of the PuTTY suite). This particular machine had been retired from office use and was headed for the recycle pile. We were able to crunch ACES files containing 400k application nodes in under 5 minutes. The point is that you don't need a fancy machine to run aceslint against huge datasets.

Another alternative is renting a virtual cloud host. This requires no local hardware and can be done for about $10 per month. This option would require you to interact with the system via SSH. Our host of choice is _Digital Ocean_. You can spin up a "droplet" (dynamically saleable virtual private host) on their system for your own private use with a public-facing IP address in a matter of a couple of minutes.


##Obtain the source code
The simplest approach would be to "wget" the raw acesline.c source file from this GitHub repository. You could also "save link as" on the aceslint.c in a web browser. 

I am going to assume that you are interacting with your Linux system vial the command-line and that is can get to the public internet and resolve a domain name.

On the linux command line:

Change the working directory to the directory you want to work from:  
``cd /root/myaceslintdirectory``

Download the source file:

``wget https://raw.githubusercontent.com/autopartsource/aceslint/master/aceslint.c``

Open the file with the _nano_ text editor to verify that it looks like a C source file  
``nano aceslint.c``

You should see lines near the top that look like  
``#include <stdio.h>``

This is not the approach that a "purist" would take. Cloning the repository to your local system would be ideal, but this is a very simple (single source file) project and we don't want to get hung up on parliamentary procedure. We are here to validate automotive catalog data - not learn how to participate in a _git_ ecosystem. If you already know how to clone a repo, you don't need to be reading this page!

##Compile the source
check that your system has the C compiler installed with this command:

``gcc``

If you see:  
``gcc: fatal error: no input files``

Then you have the compiler installed. If you see something like:  
``command not found``

You will need to install gcc:  
  On Fedora type:  
``dnf install gcc``

You will need to install gcc:  
  On Ubuntu type:  
``apt-get install gcc``









##Do a test run

##Get the results into a useful form