Welcome to the page, below describes "How you can install the apache and configure/host a webpage"

Installing the Apache

First, log into your Ubuntu machine and update your system packages using the apt command $ sudo apt update

Once the update process is complete, install the Apache2 web server software into your machine by typing the command sudo apt install apache2

Now, you've the Apache installed in your machine, to cross check whether the services of Apache are up or enabled, below commands can help Is active sudo systemctl is-active apache2 Is enabled sudo systemctl is-enabled apache2

Validate if it is Installed , Up & Running in the browser

Open the browser and hit the public IP address / domain name (if registered) , default Apache page with wording it works appear that means you've done till step successfully

Now, by default Apache hosts the website under a folder var/www/html where index.html file resides

Go to the /html directory with the help of the command cd var/www/html

Type ls -l this will show you that index.html resides in the folder

Open the index.html in an editor, either vi or nano. I've used nano editor

Enter any HTML code, for example

<title> Pushpak's Hosting using Apache Webserver</title> APACHE
I'm running this website on an Ubuntu Server server!. This is Pushpak Sharma

Press ctrl+X and select Y and hit ENTER

Your hosting as per your HTML code is done

Now, go back to the browser and refresh the page

ALL DONE !!

