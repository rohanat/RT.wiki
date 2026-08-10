# Python
## Create a Virtual Environment for PIP
sudo apt update
sudo apt install python3-venv -y

mkdir myproject
cd myproject

python3 -m venv .venv
source .venv/bin/activate

pip install <package-name>

## Install PAN-OS Python packages
pip install -r https://raw.githubusercontent.com/PaloAltoNetworks/pan-os-ansible/develop/requirements.txt

pip list | grep pan

pan-os-python                 1.7.3
pan-python                    0.17.0

## Install the PAN-OS collection of Ansible modules
ansible-galaxy collection install paloaltonetworks.panos

ansible-galaxy collection list | grep panos

paloaltonetworks.panos 2.11.0

https://pan.dev/ansible/docs/panos/tutorials/operations-checkready/


