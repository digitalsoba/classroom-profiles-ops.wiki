# How to set up a development environment on windows
Developing on windows in somewhat annoying; this guide will help you set up an environment to develop on. 

## Installing WSL 
* Open the Microsoft store by searching for the application in the task bar
* Click the search bar and search for `ubuntu`
* Click `Ubuntu 18.04 LTS` and install the application
* Launch the application in the same window or search for it in your task bar
* A terminal window will pop up with the text `Installing, this will take a few minutes`
* Once finished, it'll ask to create a username and password *Note: This is separate from your windows one, you can use anything you want*
* After creation you will see `user@computername` inside the terminal. Congratulations, you've installed WSL on your computer!

## Mounting your Windows drive to Ubuntu
You'll notice you wont see your windows folders inside WSL, this runs under a subsystem under windows. We're going to mount our Windows directory on WSL. 
* To mount your Windows directories into WSL run this command in the terminal; this will create a symbolic link from the Windows mount into your Ubuntu home folder: `sudo ln -s /mnt/c/ windows`
* Verify the link is correct with the command `ls -la`, you'll see a windows directory. Change directory into Windows with `cd windows`. Do another `ls` to verify you see everything in your Windows `C:\` drive

## Installing all required packages
This project requires a few tools: Docker, Npm, and Composer. This section will cover installing them all in WSL. 

### Composer
In your WSL terminal run the following command to install the php dependencies + composer(This will take awhile): 

`sudo apt update && sudo apt install -y composer php php-curl php-common php-cli php-mysql php-mbstring php-mbstring php-fpm php-xml php-zip php-ldap unzip zip`

Once installed verify composer and php packages properly work by running `composer install` in the directory of the classroom-profiles repo. Use `cd path/to/project/` to change directory in your terminal. 

### NPM
We're going to install Node.js and npm using NVM(Node Version Manager). Run the command below and source your bashrc file.

`curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | bash`

`source ~/.bashrc`

`nvm install --lts`

Once install verify you can use npm by running `npm install` in the project directory. 

### Docker
Installing the latest version of Docker requires the addition of the official Docker repository. We're essentially following their official [docs](https://docs.docker.com/install/linux/docker-ce/ubuntu/), but I'm cutting out the unnecessary tasks. 

```console
# Update package index
sudo apt update

# Install dependencies
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg-agent software-properties-common

# Add official docker GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# Install the repository
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

# Update apt package index again
sudo apt update

# Install Docker CE and containerd
sudo apt install -y docker-ce docker-ce-cli containerd.io

# Add user to the docker group
sudo usermod -aG docker $USER

# Install Python pip and docker-compose
# Install Python and PIP.
sudo apt-get install -y python python-pip

# Install Docker Compose into your user's home directory.
sudo apt-get install -y python python-pip && pip install --user docker-compose

# Export dockerhost
echo "export DOCKER_HOST=tcp://localhost:2375" >> ~/.bashrc && source ~/.bashrc
```

