# Recommended reading
It’s beneficial to learn basics of both Ansible and Docker before running Kolla Ansible.
# Host machine requirements
The host machine must satisfy the following minimum requirements:
* 2 network interfaces
* 8GB main memory
* 40GB disk space
See the support matrix for details of supported host Operating Systems.
# Hands-on env
* CentOS 8 Stream
* kernel 4.18.0-338
* 8core 
* 16GB ram
* 50GB disk 
* 2 network interfaces ( ens32, ens35 )

# Install dependencies
Typically commands that use the system package manager in this section must be run with root privileges.

It is generally recommended to use a virtual environment to install Kolla Ansible and its dependencies, to avoid conflicts with the system site packages. Note that this is independent from the use of a virtual environment for remote execution, which is described in Virtual Environments.
1. Install Python build dependencies:
For CentOS or RHEL 8, run:
```
sudo dnf install python3-devel libffi-devel gcc openssl-devel python3-libselinux
```
## Install dependencies not using a virtual environment
If installing Kolla Ansible in a virtual environment, skip this section.
1. Install pip.
For CentOS or RHEL, run:
```
sudo dnf install python3-pip
```
2. Ensure the latest version of pip is installed:
```
sudo pip3 install -U pip
```
3. Install epel (for ansible)
```
dnf install epel-release.noarch 
```
4. Install Ansible. Kolla Ansible requires at least Ansible 2.10 and supports up to 4.
For CentOS or RHEL, run:
```
sudo dnf install ansible
``` 
> Note
> If the installed Ansible version does not meet the requirements, one can use pip: sudo pip install -U 'ansible<3.0'. Beware system package > upgrades might interfere with that so it is recommended to uninstall the system package first. One might be better off with the virtual > > environment method to avoid this pitfall.

5. Remove conflict packages
```
rpm -e --nodeps python3-pyyaml-3.12-12.el8.x86_64
rpm -e --nodeps runc-1.0.2-1.module_el8.6.0+926+8bef8ae7.x86_64
```
6. Install tools (not mandatory)
```
dnf install net-tools tmux
```

# Install Kolla-ansible
## Install Kolla for development
1. Clone kolla and kolla-ansible repositories from git. (kolla -> not mandatory for deploy)
```
dnf install git
git clone https://github.com/openstack/kolla
git clone https://github.com/openstack/kolla-ansible
```
2. Checkout "ussuri version" (If install specific verison)
```
git branch -r
git checkout stable/ussuri
cd ../
```
3. Install requirements of kolla and kolla-ansible:
If not using a virtual environment:
```
sudo pip3 install ./kolla
sudo pip3 install ./kolla-ansible
```
4. Create the /etc/kolla directory.
```
sudo mkdir -p /etc/kolla
sudo chown $USER:$USER /etc/kolla
```
5. Copy the configuration files to /etc/kolla directory. kolla-ansible holds the configuration files ( globals.yml and passwords.yml) in etc/kolla.
```
cp -r kolla-ansible/etc/kolla/* /etc/kolla
```
6. Copy the inventory files to the current directory. kolla-ansible holds inventory files ( all-in-one and multinode) in the ansible/inventory directory.
```
cp kolla-ansible/ansible/inventory/* .
```
# Configure Ansible
For best results, Ansible configuration should be tuned for your environment. For example, add the following options to the Ansible configuration file /etc/ansible/ansible.cfg:
```
[defaults]
host_key_checking=False
pipelining=True
forks=100
[persistent_connection]
#connect_timeout = 30
connect_timeout = 120
```
# Prepare initial configuration
## Inventory
The next step is to prepare our inventory file. An inventory is an Ansible file where we specify hosts and the groups that they belong to. We can use this to define node roles and access credentials.
Kolla Ansible comes with all-in-one and multinode example inventory files. The difference between them is that the former is ready for deploying single node OpenStack on localhost. If you need to use separate host or more than one node, edit multinode inventory:
1. Edit the first section of multinode with connection details of your environment, for example:
To learn more about inventory files, check Ansible documentation.
2. Check whether the configuration of inventory is correct or not, run:
ansible -i multinode all -m ping
 
> Note
> Distributions might not come with Python pre-installed. That will cause errors in the ping module. To quickly install Python with Ansible > you can run: for Debian or Ubuntu: ansible -i multinode all -m raw -a "apt -y install python3", and for CentOS or RHEL: ansible -i multinode all -m raw -a "dnf -y install python3".

## Kolla passwords
Passwords used in our deployment are stored in /etc/kolla/passwords.yml file. All passwords are blank in this file and have to be filled either manually or by running random password generator:
For deployment or evaluation, run:
```
kolla-genpwd
```
Change password
/etc/kolla/passwords.yml
```
keystone_admin_password: {ADMIN PASSWORD}
```
## Kolla globals.yml
globals.yml is the main configuration file for Kolla Ansible. There are a few options that are required to deploy Kolla Ansible:
### Image options
User has to specify images that are going to be used for our deployment. In this guide DockerHub provided pre-built images are going to be used. To learn more about building mechanism, please refer Building Container Images.
Kolla provides choice of several Linux distributions in containers:
* CentOS Stream (centos)
* Ubuntu (ubuntu)
* Debian (debian)
* RHEL (rhel, deprecated)
For newcomers, we recommend to use CentOS Stream 8 or Ubuntu 20.04.
kolla_base_distro: "centos"
Next “type” of installation needs to be configured. Choices are:
binary
using repositories like apt or dnf
source
using raw source archives, git repositories or local source directory
 
Note
This only affects OpenStack services. Infrastructure services are always “binary”.
 
Note
Source builds are proven to be slightly more reliable than binary.
```
kolla_install_type: "binary"
```
### Openstack version (if install "ussuri" version )
```
openstack_release: "ussuri"
```		
### Networking
Kolla Ansible requires a few networking options to be set. We need to set network interfaces used by OpenStack.
First interface to set is “network_interface”. This is the default interface for multiple management-type networks.
```
network_interface: "ens32"
```
Second interface required is dedicated for Neutron external (or public) networks, can be vlan or flat, depends on how the networks are created. This interface should be active without IP address. If not, instances won’t be able to access to the external networks.
```
neutron_external_interface: "ens35"
```
To learn more about network configuration, refer Network overview.
Next we need to provide floating IP for management traffic. This IP will be managed by keepalived to provide high availability, and should be set to be not used address in management network that is connected to our network_interface.
```
kolla_internal_vip_address: "{same as ens32 (first interface)}"
```
### Enable additional services
Kolla now supports many OpenStack services, there is a list of available services. For more information about service configuration, Please refer to the Services Reference Guide.
### Multiple globals files
For a more granular control, enabling any option from the main globals.yml file can now be done using multiple yml files. Simply, create a directory called globals.d under /etc/kolla/ and place all the relevant *.yml files in there. The kolla-ansible script will, automatically, add all of them as arguments to the ansible-playbook command.
An example use case for this would be if an operator wants to enable cinder and all its options, at a later stage than the initial deployment, without tampering with the existing globals.yml file. That can be achieved, using a separate cinder.yml file, placed under the /etc/kolla/globals.d/ directory and adding all the relevant options in there.
	
### If using all-in-one config
```
enable_haproxy: "no"
```

### If using nested virtual env
```
nova_compute_virt_type: "qemu"
```
### Custom docker registry settings
```
docker_registry: 192.168.1.211:5000
docker_registry_insecure: yes
```
	
# Deployment
After configuration is set, we can proceed to the deployment phase. First we need to setup basic host-level dependencies, like docker.
Kolla Ansible provides a playbook that will install all required services in the correct versions.
The following assumes the use of the multinode inventory. If using a different inventory, such as all-in-one, replace the -i argument accordingly.
* For deployment or evaluation, run:
0. Open second terminal window, watching
```
tail -f /var/log/messages /var/log/dnf*
watch "docker images;docker ps -a"
```
1. Bootstrap servers with kolla deploy dependencies:
```
kolla-ansible -i ./all-in-one bootstrap-servers
```
2. Do pre-deployment checks for hosts:
```
kolla-ansible -i ./all-in-one prechecks
```
3. Finally proceed to actual OpenStack deployment:
```
kolla-ansible -i ./all-in-one deploy
```
When this playbook finishes, OpenStack should be up, running and functional! If error occurs during execution, refer to troubleshooting guide.

# Using OpenStack
1. Install the OpenStack CLI client:
```
pip3 install python-openstackclient
```
2. OpenStack requires an openrc file where credentials for admin user are set. To generate this file:
* For deployment or evaluation, run:
```
kolla-ansible post-deploy
cp /etc/kolla/admin-openrc.sh ./
source ./admin-openrc.sh
```
3. Depending on how you installed Kolla Ansible, there is a script that will create example networks, images, and so on.
* For deployment or evaluation, run init-runonce script:
```
/usr/local/share/kolla-ansible/init-runonce
```

4. Running demo instance
```
openstack server create \
    --image cirros \
    --flavor m1.tiny \
    --key-name mykey \
    --network demo-net \
    demo1
```

5. Access horizon 

## Check instance running properly
```
[root@os-u ~]# docker exec -it nova_libvirt sh
(nova-libvirt)[root@os-u /]$ virsh list
```

# Kolla Ansible CLI
When running the kolla-ansible CLI, additional arguments may be passed to ansible-playbook via the EXTRA_OPTS environment variable.

kolla-ansible -i INVENTORY deploy  
 is used to deploy and start all Kolla containers.

kolla-ansible -i INVENTORY destroy  
 is used to clean up containers and volumes in the cluster.

kolla-ansible -i INVENTORY mariadb_recovery  
 is used to recover a completely stopped mariadb cluster.

kolla-ansible -i INVENTORY prechecks  
 is used to check if all requirements are meet before deploy for each of the OpenStack services.

kolla-ansible -i INVENTORY post-deploy  
 is used to do post deploy on deploy node to get the admin openrc file.

kolla-ansible -i INVENTORY pull  
 is used to pull all images for containers.

kolla-ansible -i INVENTORY reconfigure  
 is used to reconfigure OpenStack service.

kolla-ansible -i INVENTORY upgrade  
 is used to upgrades existing OpenStack Environment.

kolla-ansible -i INVENTORY check  
 is used to do post-deployment smoke tests.

kolla-ansible -i INVENTORY stop  
 is used to stop running containers.

kolla-ansible -i INVENTORY deploy-containers  
 is used to check and if necessary update containers, without generating configuration.

kolla-ansible -i INVENTORY prune-images  
 is used to prune orphaned Docker images on hosts.


### docker insecure custom option
/etc/docker/daemon.json
```
{
    "insecure-registries": [
        "192.168.1.211:5000"
    ],
    "log-opts": {
        "max-file": "5",
        "max-size": "50m"
    }
}
```
