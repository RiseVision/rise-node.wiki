This tutorial shows the step-by-step instructions on how to setup and start a RISE Node on the latest Ubuntu 18.04 LTS.

## Requirements

- Ubuntu 18.04 LTS
- Public IP

## Preparations

```shell script
# create a directory
mkdir ~/rise-v2
cd ~/rise-v2

# install nodejs v10
wget --quiet -O - https://deb.nodesource.com/setup_10.x | sudo bash; sudo apt install nodejs

# install the latest RISE CLI
wget --quiet -O rise https://github.com/RiseVision/rise-node/releases/latest/download/rise; chmod +x rise

# copy your `node_config.json` to this dir
```

## Set up a node

Use one of the below to setup a node. It'll pick up your `node_config.json` from the current dir, set up the crontab and import the latest snapshot.

```shell script
# mainnet
sudo ./rise node setup

# testnet
sudo ./rise node setup --network testnet
```

## Useful commands
```shell script
# check the status
./rise node status
./rise node status --network testnet

# manually start a node
./rise node start
./rise node start --network testnet

# stop a node
./rise node stop

# import a DB file
./rise node import-db --file XYZ
./rise node import-db --file XYZ --network testnet

# export a DB file
./rise node export-db --file XYZ
./rise node export-db --file XYZ --network testnet

# update an existing v2 node
./rise update-cli
sudo ./rise node setup # for mainnet
sudo ./rise node setup --network testnet # for testnet
```
