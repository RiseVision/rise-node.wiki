# Setup RISE node v2 on Ubuntu

This tutorial shows step-by-step instructions on how to setup and start a RISE node on the latest Ubuntu 18.04 LTS. It includes changing the NodeJS and PostgreSQL versions shipped with the OS to the ones required by RISE.

Following shows a **testnet** example. This can be easily be switched to **mainnet** or **devnet**, by simply replacing the network name.

There's an [asciinema recording of this tutorial](https://asciinema.org/a/FfifqG1nq3sDxjBVXxKxrs5Z7) available.

## Requirements

- Ubuntu 18.04 LTS
- Public IP

## Steps

### Create a new directory

```shell script
mkdir ~/testnet
cd ~/testnet
```

### Install dependencies

**Node.js v10**
```shell script
wget --quiet -O - https://deb.nodesource.com/setup_10.x | sudo bash; sudo apt install nodejs
```

**RISE CLI**
```shell script
wget --quiet -O rise https://github.com/RiseVision/rise-node/releases/latest/download/rise; chmod +x rise
```

**RISE source**
```shell script
./rise download
./rise update-cli
sudo ./rise node install-deps
```

### Install DB dependencies

**Install PostgreSQL (default version)**
```shell script
sudo ./rise db install
```

**Add PostgreSQL v11 repositories**
```shell script
sudo sh /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
```

**Install PostgreSQL v11**
```shell script
sudo apt install postgresql-11
```

### Create & start the DB

**Stop the default PostgreSQL service**
```shell script
sudo service postgresql stop
sudo systemctl disable postgresql
```

**Create a new DB (change YOUR_USERNAME to your username)**
```shell script
sudo su - postgres
/home/YOUR_USERNAME/testnet/rise db init --network testnet
```

You can start that DB later using `db start` instead of `db init`.

**Log out of "postgres" user**

`Press CTRL+D`

### Start RISE node
```shell script
./rise node start --network testnet
```

### Check the status
```shell script
./rise node status --network testnet
```

### Export DB
```shell script
./rise node export-db --network testnet
```

### Import DB
```shell script
./rise node import-db --network testnet
```
