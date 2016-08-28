This page explains how to deploy JupyterHub on AWS using Ubuntu Trusty. JupyterHub will run on https with lower priviledges (i.e. using ubuntu user).

> Caution: this information is partially incomplete and thus you may hit some roadblocks when trying to deploy JupyterHub on AWS using these instructions. We are working to update them. Please leave suggestions for improvement on [Issue 708](https://github.com/jupyterhub/jupyterhub/issues/708). 

1. Starting your virtual machine
    * Go to the AWS console from your preferred browser
    * Start a new machine using an instance type (c4.2xlarge) and Ubuntu Trusty 14.04
    * Security group is configured to have 22, 80 & 443 opened
    * [Once started I have added my machine to my domain using Route 53] <br>**_Letsencrypt blacklists amazon.com domains_**    
2. Create server directory
    * `$ sudo mkdir /srv/jupyterhub; sudo chown -R ubuntu:ubuntu /srv/jupyterhub`    
3. Use letsencrypt to generate your keys for the server
    * Connect to your machine using

        `$ ssh -i <path_to_your_private_key> ubuntu@<your_public_ip>`
    * You will need git installed:

        `$ sudo apt-get update`

        `$ sudo apt-get install git`
    * Install letsencrypt

        `$ git clone https://github.com/letsencrypt/letsencrypt`

        `$ cd letsencrypt`    
     * Generate the keys
        `$ ./letsencrypt-auto  certonly --standalone -v -d <host.domain.name>`  **_You won't be able to use the amazon.com Public DNS host with letsencrypt_** 
     * Store the keys
        `$ mkdir /srv/jupyterhub/ssl`    
        `$ sudo cp /etc/letsencrypt/live/<host.domain.name>/fullchain.pem /etc/letsencrypt/live/<host.domain.name>/privkey.pem /srv/jupyterhub/ssl`    

4. Install Docker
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

5. Install JupyterHub

    * Install Python 3 & pip

        `sudo apt-get install python3-pip`
    * Install npm and dependencies

        `sudo apt-get install npm nodejs-legacy`

        `sudo npm install -g configurable-http-proxy`
    * Install JupyterHub

        `sudo pip3 install jupyterhub`

        `sudo pip3 install --upgrade notebook`
    * Install oauthenticator for GitHub authentication

        `sudo pip3 install oauthenticator`

6. Configuring JupyterHub

    * Go and create the OAUTH token by visiting this [url](https://github.com/settings/applications/new) and following [these instructions](https://github.com/jupyterhub/oauthenticator#github-setup)

    * Create the following `jupyter_config.py` file (`jupyterhub --generate-config`)

```
        # jupyterhub_config.py
        c = get_config()
        
        import os
        pjoin = os.path.join

        runtime_dir = os.path.join('/srv/jupyterhub')
        ssl_dir = pjoin(runtime_dir, 'ssl')
        if not os.path.exists(ssl_dir):
            os.makedirs(ssl_dir)

        # https on :8443
        c.JupyterHub.port = 8443
        # c.JupyterHub.ssl_key = pjoin(ssl_dir, 'privkey.pem')
        # c.JupyterHub.ssl_cert = pjoin(ssl_dir, 'fullchain.pem')
        c.JupyterHub.ssl_key = '/etc/letsencrypt/live/<host.domain.name>/privkey.pem'
        c.JupyterHub.ssl_cert = '/etc/letsencrypt/live/<host.domain.name>/fullchain.pem'

        # put the JupyterHub cookie secret and state db
        # in /var/run/jupyterhub
        c.JupyterHub.cookie_secret_file = pjoin(runtime_dir, 'cookie_secret')
        c.JupyterHub.db_url = pjoin(runtime_dir, 'jupyterhub.sqlite')
        # or `--db=/path/to/jupyterhub.sqlite` on the command-line

        # use GitHub OAuthenticator for local users

        c.JupyterHub.authenticator_class = 'oauthenticator.LocalGitHubOAuthenticator'
        c.GitHubOAuthenticator.oauth_callback_url = os.environ['OAUTH_CALLBACK_URL']
        # create system users that don't exist yet
        c.LocalAuthenticator.create_system_users = True

        # specify users and admin
        c.Authenticator.whitelist = {'me', 'myself', 'I'}
        c.Authenticator.admin_users = {'me', 'myself'}

        # start single-user notebook servers in ~/assignments,
        # with ~/assignments/Welcome.ipynb as the default landing page
        # this config could also be put in
        # /etc/jupyter/jupyter_notebook_config.py
        c.Spawner.notebook_dir = '~/assignments'
        c.Spawner.args = ['--NotebookApp.default_url=/notebooks/Welcome.ipynb']
```
* Use iptable to NAT 8443 to https 
```   
        $ sudo iptables -t nat -A PREROUTING -p tcp --dport 443 -j REDIRECT --to 8443
```
* Start JupyterHub   
```   
        $ export OAUTH_CALLBACK_URL=https://<host.domain.name>/hub/oauth_callback
        $ export GITHUB_CLIENT_ID=<client id from Github>
        $ export GITHUB_CLIENT_SECRET=<client secret from Github>
        $ jupyterhub -f ./jupyterhub_config.py
```
Please note that you may need to run the jupyterhub process ( ie. run the command ``jupyterhub -f ./jupyterhub_config.py`` ) using ``sudo`` to avoid permission errors. 
