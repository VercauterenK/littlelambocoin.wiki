sudo apt-get update
sudo apt-get upgrade -y

# Install Git
sudo apt install git -y

# Checkout the source and install
git clone https://github.com/VercauterenK/littlelambocoin.git -b latest --recurse-submodules
cd littlelambocoin

sh install.sh

. ./activate

# The GUI requires you have Ubuntu Desktop or a similar windowing system installed.
# You can not install and run the GUI as root

sh install-gui.sh

cd littlelambocoin-blockchain-gui
npm run electron &