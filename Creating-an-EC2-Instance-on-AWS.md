# Introduction to Bookworm

![bookworm screenshot](https://github.com/YaleDHLab/lab-workshops/blob/master/bookworm/images/federalist.png)

Bookworm is an open-source data visualization package that helps reveal trends in plaintext documents over time. The following guide will walk users through the steps required to create a Bookworm instance from source code on a Linux server. At the end of the guide, you should have an interactive web page that looks like the image above.

# Getting Started with Amazon Web Services

To get started, we will need access to a Linux server. To do so, we'll [register for an account with Amazon Web Services](aws.amazon.com/free) (AWS), which gives students one year of free services. After registering, you'll be able to create Linux servers with just a few mouse clicks. For the purposes of this guide, you'll want to proceed as follows:

## Creating an EC2 Instance

**To create an EC2 Instance, you'll first need to sign into your AWS account.**

![account signin](https://github.com/YaleDHLab/lab-workshops/blob/master/bookworm/images/sign_in.png)

**Once signed in, click on "Services" in the top navigation bar, then select "EC2" in the menu.**

![navigation menu](https://github.com/YaleDHLab/lab-workshops/blob/master/bookworm/images/navigation.png)

**Click "Launch Instance":**

![launch instance](https://github.com/YaleDHLab/lab-workshops/blob/master/bookworm/images/launch_instance.png)

**Click the "Select" button next to the Ubuntu Server 14.04 LTS (ami-d732f0b7):**

![choose ubuntu](https://github.com/YaleDHLab/lab-workshops/blob/master/bookworm/images/choose_ubuntu.png)

**Choose the m4.large option and click "Review and Launch":**

![use m4.large](https://github.com/YaleDHLab/lab-workshops/blob/master/bookworm/images/use_m4.large.png)

**Scroll down to "Security Groups" and click "Edit security groups":**

![edit security groups](https://github.com/YaleDHLab/lab-workshops/blob/master/bookworm/images/edit_security_groups.png)

**Click "Add Rule", select the HTTP rule with all default settings, and click "Review and Launch":**

![add http](https://github.com/YaleDHLab/lab-workshops/blob/master/bookworm/images/add_http.png)

**Scroll down to Storage and click "Edit storage". In the following screen, change the value in the "Size (GiB)" input field to 16, then click Review and Launch:**

![add storage](https://github.com/YaleDHLab/lab-workshops/blob/master/bookworm/images/add_storage.png)

**Finally, click "Launch":**

![launch the instance](https://github.com/YaleDHLab/lab-workshops/blob/master/bookworm/images/launch.png)

**On the following screen, select "Create a new key pair" from the dropdown, set the Key pair name to bookworm, click "Download Key Pair", accept the terms and conditions, and click "Launch Instance":**

![get the pem file](https://github.com/YaleDHLab/lab-workshops/blob/master/bookworm/images/get_pem.png)

That's it! You're now ready to connect to your Linux server! To do so, you can follow the guide for Windows here, or the guide for Mac users here.