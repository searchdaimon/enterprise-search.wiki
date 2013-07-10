The normal way to develop on the ES core code is to create one’s own private repository, known as a "fork" and then send changes back to Searchdaimon. Some trusted developers also have direct access.

# Up and running

1. Obtain a running ES. Download an ES virtual machine image from http://www.searchdaimon.com/download/ or use on of the torrents in the torrent folder. Import and run on VMware/Xen/VirtualBox. Alternatively you can [run a version on Amazon Web Services](http://www.searchdaimon.com/platforms/amazon_elastic_compute_cloud_ec2/run_es_on_amazon_ec2/) or [install from an ISO image](http://www.searchdaimon.com/wiki/kickstart_installation).

2. Log in as root (the password will be visible in the console). Use yum to setup the development environment and dependencies:  
`yum install boitho-devel`

# Setting up ssh
Access your ES from the console and run the enable-root-login.sh to allow for login is root thru ssh
`sh /home/boitho/boithoTools/script/enable-root-login.sh`

Become the boitho user  
`su – boitho`  
Go to the ES home directory.  
`cd boithoTools`

## Generate a new SSH key

To generate a new SSH key, enter the code below. We want the default settings so when asked to enter a file in which to save the key, just press enter.

<pre>
ssh-keygen -t rsa -C "your_email@example.com"
# Creates a new ssh key, using the provided email as a label
# Generating public/private rsa key pair.
# Enter file in which to save the key (/c/Users/you/.ssh/id_rsa): [Press enter]
</pre>

No need to enter a passphrase.

Display the newly generated public key:
<pre>
cat ~/.ssh/id_rsa.pub
</pre>

## Add your SSH key to GitHub

1. Go to your [Account Settings](https://github.com/settings)
2. Click ["SSH Keys"](https://github.com/settings/ssh) in the left sidebar
3. Click "Add SSH key"
4. Paste your key into the "Key" field
5. Click "Add key"
6. Confirm the action by entering your GitHub password
Run the following code to show the key.

_( freely translated from https://help.github.com/articles/generating-ssh-keys )_

# Geting the code into the ES

## Method 1: Forking the Searchdaimon repository

Start by going to https://github.com/searchdaimon/enterprise-search and press the Fork button to make your own private copy of the repository.

### On the ES
You will then have to setup your repository on the ES.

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