Step 1: Make sure you have Python 3

python3 --version

Step 2: Create a Virtual Environment

cd ~/my_project

python3 -m venv venv

Step 3: Activate the Virtual Environment

source venv/bin/activate

You’ll see (venv) appear in your terminal prompt → means it’s active.

Now any pip install ... will go only into this environment.

Step 4: Install Packages Inside

python3 -m pip install --upgrade pip

pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu

pip install mlagents --use-feature=2020-resolver

mlagents-learn --help

Fixes:

pip uninstall protobuf -y

pip install protobuf==3.20.*

pip install six
