# ! under construction ! 2/10/2017

##Set up your environment
ACESlint requires a Linux (or Unix, BSD, MAC OS) environment. You will need _gcc_ and _libxml2_. Optionally you may elect to compile with MySQL - this will require the "devel" components of MySQL to be present on the system.

###Install Linux
You will need to obtain root-level access to a linux-ish system or install fresh on a PC. You will not need a GUI and the horsepower requirements are low (by modern workstation standards). Any modern PC that runs Win7 or better will suffice. 4GB of RAM would be a reasonable place to start. We prefer Fedora (RedHat) or Ubuntu distributions. Others will certainly work

Download _fedora_ at  
https://getfedora.org/en/workstation/download/

Download _Ubuntu_ at  
https://www.ubuntu.com/download/desktop

Another alternative is renting a virtual cloud host. This requires no local hardware and can be done for about $10 per month. Our host of choice is _Digital Ocean_. You can spin up a "droplet" on their system for your own private use with a public-facing IP address in a matter of a couple of minutes.



##Obtain the source code
The simplest approach would be to "wget" the raw acesline.c source file from this GitHub repository.
I am going to assume that your Linux system can get to the public internet and resolve a domain name.

On the linux command line:

*Change the working directory to the directory you want to work from:  
``cd /root/myaceslintdirectory``

*Download the source file:

``wget https://raw.githubusercontent.com/autopartsource/aceslint/master/aceslint.c``

Open the file with the _nano_ text editor to verify that it looks like a C source file  
``nano aceslint.c``

You should see lines near the top that look like  
``#include <stdio.h>``

This is not the "purist". Cloning the repository to your local system would be ideal, but this is a very simple (single source file) project and we won't get hung up on parliamentary procedure. We are here to validate automotive catalog data - not learn how to participate in a git ecosystem. If you already know how to clone a repo, you don't need to be reading this page.




  




##Compile the source

##Do a test run

##Get the results into a useful form