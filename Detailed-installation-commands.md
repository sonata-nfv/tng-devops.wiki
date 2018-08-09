## Recomended specs for the virtual machines
SP VM
* cpu: 4 cores
* ram: 8 GB
* hdd: 80 GB

VnV VM
* cpu: 1 cores
* ram: 4 GB
* hdd: 60 GB


## Create tango user
* sudo adduser tango
* sudo usermod -a -G sudo tango

## Packages installation
* sudo apt-get install -y software-properties-common
* sudo apt-add-repository -y ppa:ansible/ansible
* sudo apt-get update
* sudo apt-get install -y ansible
* sudo apt-get install -y git
* sudo apt-get install python3
* sudo apt install python-pip
* alias python=python3
* pip install docker-py

## Docker-ce
* sudo apt-get update
* sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common
	
* curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

* sudo apt-key fingerprint 0EBFCD88

* sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
	
* sudo apt-get update
* sudo apt-get install docker-ce


## Create docker network
* sudo docker network create tango	

## Repository cloning
* git clone https://github.com/sonata-nfv/tng-devops.git
* cd tng-devops


## Execute installation
* For SP: sudo ansible-playbook roles/sp.yml -i environments -e target=localhost --ask-vault-pass
* For VnV: sudo ansible-playbook roles/vnv.yml -i environments -e target=localhost --ask-vault-pass

password is 'sonata'

After these steps, the installation is finished.