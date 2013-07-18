**This pages will get you started with developing on the ES. It is quit easy to get started as a developer because the ES can be run as virtual machine with all software installed, so all you need to do to get start developing is to setup the development environment by adding the development plugin, then checkout the source code with git.**

For working on the source code one normally create one’s own private Git repository, known as a "fork" and then send changes back to Searchdaimon. Some trusted developers also have direct access to the Searchdaimon Git repository.

**Table of Contents**

1. Getting an ES up and running
2. Setting up development environment and ssh login
3. Seting up SSH communication to GitHub
4. Geting the code into the ES
5. Compiling the source code
6. Crawling some test data
7. Tips & tricks

# Getting an ES up and running

Start by obtain a running ES. For example by downloading an ES virtual machine image from http://www.searchdaimon.com/download/ or use one of the torrents in the [torrent folder](https://github.com/searchdaimon/enterprise-search/tree/master/torrents). Import and run on VMware/Xen/VirtualBox. Alternatively you can [run a version on Amazon Web Services](http://www.searchdaimon.com/platforms/amazon_elastic_compute_cloud_ec2/run_es_on_amazon_ec2/) or [install from an ISO image](http://www.searchdaimon.com/wiki/kickstart_installation).

# Development environment and SSH login

1. Access your ES thru the console and login as root (the password will be visible in the console). Use yum to setup the development environment and dependencies:  
`yum install boitho-devel`

2. Disable automatic updates. You must disable automatic updates to prevent that new official ES updates overwrites your changes. Open the searchdaimon.repo file for editing:  
`nano -w /etc/yum.repos.d/searchdaimon.repo`  
Find the [boitho-production] section and set it from “enabled=1” to “enabled=0”.

3. Run the enable-root-login.sh to allow for ssh logins:  
`sh /home/boitho/boithoTools/script/enable-root-login.sh`

4. Change the root password:  
`passwd`

5. Use a ssh client to log on to the ES as root. Then become the boitho user:  
`su – boitho`  
Go to the ES home directory.  
`cd boithoTools`

#Seting up SSH communication to GitHub
If you are ever going to submit code back to a GitHub repository, Searchdaimons or your own fork, you will have to setup git and a ssh key so you can authenticate yourself to GItHub.

## Generate a new SSH key for GitHub communication

To generate a new SSH key you have to be logged in as the boitho user, then enter the code below. We want the default settings so when asked to enter a file in which to save the key, just press enter.

<pre>
ssh-keygen -t rsa -C "your_email@example.com"
# Creates a new ssh key, using the provided email as a label
# Generating public/private rsa key pair.
# Enter file in which to save the key (/c/Users/you/.ssh/id_rsa): [Press enter]
</pre>

No need to enter a passphrase.

Display your newly generated public key:
<pre>
cat ~/.ssh/id_rsa.pub
</pre>

## Add your SSH key to GitHub

1. At [GitHub.com](https://github.com/) go to your [Account Settings](https://github.com/settings)
2. Click ["SSH Keys"](https://github.com/settings/ssh) in the left sidebar
3. Click "Add SSH key"
4. Copy & paste your key into the "Key" field
5. Click "Add key"
6. Confirm the action by entering your GitHub password
Run the following code to show the key.

_( freely transformed from https://help.github.com/articles/generating-ssh-keys )_

# Geting the code into the ES

## Method 1: Forking the Searchdaimon repository

Start by going to https://github.com/searchdaimon/enterprise-search and press the Fork button to make your own private copy of the repository.

### Setup on the ES
You will then have to setup your newly forked repository on the ES.

Start by setting up your name and email. Replace your name and email address with your own.
<pre>
git config --global user.name "<b>Your name</b>"
git config --global user.email "<b>you@example.com</b>"
</pre>

Setup Git to use your forked repository. Replace git@github.com:<b>you</b>/enterprise-search.git with the correct path to your repository.

<pre>git clone --no-checkout git@github.com:<b>you</b>/enterprise-searcht.git /home/boitho/boithoTools.git</pre>

Setup the .git repository by running:

<pre>
mv /home/boitho/boithoTools.git/.git /home/boitho/boithoTools/
cd /home/boitho/boithoTools/
git reset --hard HEAD
git pull
</pre>

### Optional 
You may want to set the editor for writing commit messages to something more user friendlier than Vim if you are not familiar with it. For example nano: 

`git config --global core.editor "nano"`

## Method 2: You have direct access

If you are a member of the Searchdaimon core team you will have direct access.

Start by setting up your name and email. Replace your name and email address with your own.
<pre>git config --global user.name "<b>Your name</b>"
git config --global user.email "<b>you@example.com</b>"</pre>

Setup Git and import the code from GitHub:
<pre>
git clone --no-checkout git@github.com:searchdaimon/enterprise-search.git /home/boitho/boithoTools.git
mv /home/boitho/boithoTools.git/.git /home/boitho/boithoTools/
cd /home/boitho/boithoTools/
git reset --hard HEAD
git pull
</pre>

### Optional 
You may want to set the editor for writing commit messages to something more user friendlier than Vim if you are not familiar with it. For example nano:  

`git config --global core.editor "nano"`

# Compiling the source code

The basic steps to compiling the source code is to be loged in as the boitho user and cd to the /home/boitho/boithoTools/ folder. Then run `make` to make all or `make [binary]` to make a specific binary.

Compile all the ES source code:  
`make`

More information is available at [[Overview of the code]].

# Crawling some test data

Before you can begin developing you will have to obtain some data to crawl so Searchdaimon have collected some data set useful for testing. More information about each one is available at http://www.opentestsearch.com/test-sets/ .

Use the web based administrator interface on the ES to setup at least 2 different collection with data. For example by indexing the following with the Intranet connector:

<pre>
Collection name    Url
Enwiki             http://datasets.opentestset.com/datasets/enwiki_2011/basic/
Enronsmall         http://datasets.opentestset.com/datasets/Enron_files/basic/lay-k/
</pre>

You may want to set the "delay" option to 0 when you add you collection so the crawler gos as fast as possible.


# Tips & tricks
### Firewall

yum uses http and git has its own port at 9418, so remember to open ports 80 and 9418 if you have an external firewall.