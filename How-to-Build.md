# By Using Ubuntu 16.04

## Preparing
```
sudo apt-get install -y build-essential libtool autotools-dev autoconf pkg-config libssl-dev libboost-all-dev
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install -y libminiupnpc-dev libdb4.8++-dev libdb4.8-dev
sudo apt-get install qt4-dev-tools
sudo apt-get install pyqt4-dev-tools libqt4-dev-bin pyside-tools
sudo apt-get install protobuf-compiler libprotobuf-c-dev protobuf-c-compiler libprotobuf-dev
```

## Build

```
./autogen.sh
./configure
make
```

## Run
if using console, like server env.
```
./src/d7ucoind
```

it will ask you to create a config file.
```
rpcuser=<DEFAULT ONE IS OK>
rpcpassword=<DEFAULT ONE IS OK>
daemon=1
gen=1    #### Use it if you want to mining coin
genproclimit=-1   #### Use how many thread to do mining, -1 means unlimited.

```

OR run the GUI
```
./src/qt/d7ucoin-qt
```