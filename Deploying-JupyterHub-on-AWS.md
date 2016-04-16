This page explains how to deploy JupyterHub on AWS using DockerSwarm

1. Starting your virtual machine
    * Go to the AWS console from your preferred browser
    * Start a new machine using an instance type (c4.2xlarge) and Ubuntu Trusty 14.04
    * [Once started I have added my machine to my domain using Route 53]
2. Use letsencrypt to generate your keys for the server
    * Connect to your machine using

        `ssh -i <path_to_your_private_key> ubuntu@<your_public_ip>`
    * You will need git installed:

        `$sudo apt-get update`

        `$sudo apt-get install git`
    * Install letsencrypt

        `$git clone https://github.com/letsencrypt/letsencrypt`

        `$cd letsencrypt`

        `$./letsencrypt-auto  certonly --standalone -v -d jupyter.your.domain`
3. Install Docker
    * Add this to 

        `curl -fsSL https://get.docker.com/gpg | sudo apt-key add -`
 
        `sudo vi /etc/apt/sources.list.d/docker.list`

    * Install the package

        ``