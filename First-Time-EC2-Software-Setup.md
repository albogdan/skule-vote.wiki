# Initial EC2 Software Setup
The following sections are for setting up the EC2 instance's required software packages. They should be done in order.

1. [Installing Python Dependencies](#installing-python-dependencies)
2. [Updating Node Version](#updating-node-version)
3. [Installing Yarn](#installing-yarn)
4. [Installing Nginx](#installing-nginx)
5. [Installing PostgreSQL](#installing-postgresql)
6. [Enabling UFW](#enabling-ufw)
7. [Installing Docker](#installing-docker)
8. [Installing Docker-Compose](#installing-docker-compose)
9. [Installing CodeDeploy Agent](#installing-codedeploy-agent)
10. [Creating ENV_VARS File](#creating-env_vars-file)
11. [Setting up CertBot](#setting-up-certbot)

## Installing Python Dependencies
Run the following to update `Python` and its dependencies.

```bash
sudo apt-get update
sudo apt-get install -y python3-pip python3-setuptools python3-virtualenv
```

## Updating Node Version
Run the following to update the `Node` version.

```bash
sudo apt-get install -y npm
sudo npm install -g n
sudo n 14.17.0
```
## Installing Yarn
Run the following to install `Yarn`.

```bash
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt update && sudo apt install yarn
```

## Installing Nginx
Run the following to install `Nginx`.

```bash
sudo apt-get install nginx
sudo mv /etc/nginx/sites-available/default /etc/nginx/sites-available/default.old
```

Now in `scripts/nginx` we have a `default` file which is the file that contains the default config for `Nginx` for our case. Copy the contents of this file to a new file called `/etc/nginx/sites-available/default`, or clone the `skule-vote` GitHub repo and then run the following command: 
```bash
sudo cp ../scripts/nginx/default /etc/nginx/sites-available
```

Finally, restart `Nginx`.
```bash
sudo systemctl restart nginx
```

## Installing PostgreSQL
Run the following to install `PostgreSQL`.

```bash
sudo apt-get install postgresql-client-common postgresql-client-12
```

## Enabling UFW
Run the following to enable `Uncomplicated Firewall (UFW)`. We open ports for SSH (22) and Nginx (80 and 443). 

```bash
sudo ufw allow ssh
sudo ufw allow 'Nginx Full'
sudo ufw enable
```

## Installing Docker
Run the following to install `Docker`. 

```bash
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
sudo usermod -aG docker $USER
```
Now make sure to log out and lock back in at this point for the group membership to update. To test that we have properly installed `Docker` we will run the following command - make sure that it doesn't error out or give any `Permission Denied` errors:

```bash
docker run hello-world
```

## Installing Docker-Compose
Run the following to install `Docker-Compose`. 

```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

Run `docker-compose` afterwards to make sure that the install worked correctly.

## Installing CodeDeploy Agent
Run the following to install the `CodeDeploy Agent`. 

```bash
cd ~
sudo apt-get update
sudo apt-get install -y ruby-full
sudo apt install wget
wget https://aws-codedeploy-ap-southeast-1.s3.ap-southeast-1.amazonaws.com/latest/install
chmod +x ./install
sudo ./install auto
sudo service codedeploy-agent start
sudo service codedeploy-agent status
```

With the final command you should see a green and live status for the `CodeDeploy Agent`.

## Creating ENV_VARS File
Make sure to create the `ENV_VARS` file in the root (`/`) directory where you define all of the environment variables needed for the application. 


## Setting up CertBot
Run the following to install and setup `CertBot`. 

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d vote.skule.ca
```

Replace `vote.skule.ca` with whatever domain you are hosting the site on.

To recertify certbot if the certificate expires, just run

```bash
sudo certbot --nginx -d vote.skule.ca
```

If it doesn't work the first time, run it again. 