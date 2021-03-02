## Running PhotoSite Ruby on Rails Application on AWS:

> Initially, Login to your EC2 instance using PuTTY.
> In PuTTY, Go to 'Session', then give your Instance's IPV4 public IP address in Host-name.

![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/Putty/Putty-Home.png)

Next go to 'Data' under 'Connection' and give username as 'ec2-user'.

![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/Putty/EC2-User.png)

> Then,  SSH, Go to 'Auth', then click on browse for Private-Key and navigate to '.ppk' file location.

![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/Putty/PPK-Key.png)

### After the successful login, Enter the commands as suggested in the screenshot below:

sudo yum update -y
sudo yum install docker -y
sudo service docker start

![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/Putty/Putty_Commands.JPG)

sudo docker run -it -p 80:3000 satyadevgolla/photosite:2.0

![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/Putty/Project_Running.png)

### Result:

![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/Putty/Success.png)

![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/Putty/Sample_comments.png)

![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/Putty/Index_image.png)




