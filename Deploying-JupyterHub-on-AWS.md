This page explains how to deploy JupyterHub on AWS using Ubuntu Trusty. JupyterHub will run on https with lower priviledges (i.e. using ubuntu user).

1. Starting your virtual machine
    * Go to the AWS console from your preferred browser
    * Start a new machine using an instance type (c4.2xlarge) and Ubuntu Trusty 14.04
    * Security group is configured to have 22, 80 & 443 opened
    * [Once started I have added my machine to my domain using Route 53]
2. Use letsencrypt to generate your keys for the server
    * Connect to your machine using

        ` ssh -i <path_to_your_private_key> ubuntu@<your_public_ip>`
    * You will need git installed:

        `$ sudo apt-get update`

        `$ sudo apt-get install git`
    * Install letsencrypt

        `$ git clone https://github.com/letsencrypt/letsencrypt`

        `$ cd letsencrypt`

        `$ ./letsencrypt-auto  certonly --standalone -v -d jupyter.your.domain`
3. Install Docker
    * Add the GPG repository key

        `$ sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D`

    * Add an entry to the apt source files
 
        `$ echo  "deb https://apt.dockerproject.org/repo ubuntu-trusty main" | sudo tee /etc/apt/sources.list.d/docker.list >/dev/null`
    * Install the package

        `$ sudo apt-get update; sudo apt-get upgrade docker-engine`

    * Create a docker group and add ubuntu to that group

        `$ sudo usermod -aG docker ubuntu`
    * Logout and login again - this insure the user is running with the appropriate privilege

    * Start Docker

        `sudo service docker start`

    * Test your installation

        `$ docker run hello-world`
4. Install JupyterHub

    * Install Python 3 & pip

        `sudo apt-get install python3-pip`
    * Install npm and dependencies

        `sudo apt-get install npm nodejs-legacy`

        `sudo npm install -g configurable-http-proxy`
    * Install JupyterHub

        `$ sudo pip3 install jupyterhub`
5. Configurating JupyterHub

    * Generate the config file

        `$ jupyterhub --generate-config`