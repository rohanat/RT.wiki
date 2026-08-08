# Python
## Create a Virtual Environment for PIP
sudo apt update
sudo apt install python3-venv -y

mkdir myproject
cd myproject

python3 -m venv .venv
source .venv/bin/activate

pip install <package-name>

