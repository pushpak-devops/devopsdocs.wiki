This page describes the steps to install, configure and set the timezone as per your requirement

Setting your server’s clock and timezone properly is essential in ensuring the healthy operation of distributed systems and maintaining accurate log timestamps

Installation and basics

To Install the NTP client , you need to download it with the command sudo apt install ntp
We know all the configuration files irrespective of the softwares stores into the /etc folder. Same way, the conf file of the NTP stores conf stores into ntp.conf , you can check the file i.e. nano /etc/ntp.conf
How to check current Timezone and if needs to update, how you can do. Below I am changing the timezone to Singapore

Enter command ntpstat If the command is not installed, you can install it with a command apt install nptstat

Once Installed, Enter ntpstat This will give you info like synchronised to NTP server at which stratum and polling server - this can be ignore as of now

To check the list of current Timezone. User command timedatectl

Before changing the command, you need to see and select from the List which can be found as sudo timedatectl set-timezone desired_timezone

Note the Timezone you want, for my scenario it is Asia/Singapore

Set the timezone with the command sudo timedatectl set-timezone Asia/Singapore

Verify whether the timezone has been set or not

Verify with the command timedatectl
That's all done !!