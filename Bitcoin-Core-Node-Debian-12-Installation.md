```
 O   Greetings fellow orange pilled,
/T\  it is time for your self sovereignty
/ \  to have its heart
```

# Bitcoin Node - PC Debian 12 Installation

## Introduction

There are many guides available on the internet in video and text form for building your very own full node.  Many of those are fine for assisting you with achieving a running full node, this is just another option available to you.  This page will be updated over time to include more resources and optimizations.  There are multiple sources for this build, and as any bitcoiner should, verify, don't trust - try to understand the information presented to you.

Whilst many sources have been referenced for the installations, a large portion can be recognized as originating from the 402 Payment Required Youtube channel - thank you to the wonderful creator(s):

[https://www.youtube.com/@402PaymentRequired](https://www.youtube.com/@402PaymentRequired)

Tutorials in video form can be difficult to back reference, and over time many of the commands and requirements become deprecated.  Adding to this, many tutorials focus on Ubuntu so the installation procedure can significantly vary from a Debian 12 install which is the focus here.

This guide focuses on an intel PC install using a separate drive for the bitcoin blockchain which can simplify moving it to a new node build later.  For the purpose of the guide and for clarity, I will refer to this headless node with the name <code>debnode</code> but you are free to name your own node.


### A Short Note on Node and Wallet Security

#### Node

The first thing to mention is that the primary purpose of your node should be to validate your own transactions, and if desired to run associated services to maintain privacy.  The simplest method to track users to transactions is via online blockchain address enquiries after transactions.  By connecting to your node you deny these services of your private transactions details.  You also validate your transactions against your own node, you eliminate external attack vectors.

##### Pre-packaged vs Built

Why all this trouble to install a node when I can download a pre-packaged node?  Holding your own bitcoin is generally as secure as you make it, and generally it is very secure using a minimal set of tools and effort.  This changes somewhat when you trust a 3rd party to package your node, you cannot be certain what may lurk in your installation either by design, negligence, or malicious.  Building your node eliminates much of that doubt, enabling you to test each step against known security practises/knowledge bases.

#### Wallet

As with your node, the wallet you choose to store your bitcoin is a critical component, and once again can be made generally very secure without many steps or deep systems knowledge, but with some crucial awareness.  The crucial part is the ability to easily see that all aspects of the wallet build from hardware and software are open.  When considering higher security, as a minimum seek complete isolation from the internet or other communications for signing transactions.  Even QR codes can be intercepted without your knowledge.  One way (not the only way) isolated signing is achieved is via SD Card.  At the fundamental level, isolation is very secure.  While it can be easier to skip some of the security aspects when dealing with smaller value amounts, it can be easy to become complacent as you continue to accumulate sats on an unsecure platform.

#### Your Own Bank

As your own bank with your own validation node and bitcoin wallet(s), your level of security will be proportional to your loss tolerance and potentially spread into security layers from cold storage to hot spending.  The beauty of bitcoin is when done properly, it allows you to secure it to levels that it cannot even be taken under coercion.  It is not difficult or complicated to secure your bitcoin though it takes diligence to ensure it is done effectively.  Educate yourself around the various security options and threat vectors, and review accounts of others who have lost funds to avoid their mistakes - usually it is something that could have easily been avoided with little to no effort.

#### Entropy

This is a very short word on entropy and security for your wallet, this is loosely provided as a prompt for you to educate yourself to become aware of your level of bitcoin security.  The intent is to introduce concepts for further investigation to better understand your bitcoin security and how others have failed at it.  You decide your minimum tolerance for your bitcoin security.

Most consumer wallets will be based on BIP39, a 2048 word mnemonic word list that derives a 512bit seed (24 word phrase) number from 256 bits of entropy, or 256bit seed (12 word) number from 128 bits of entropy.  BIP39 exists for ease of use, though if poorly implemented can lead the bitcoiner into a false sense of security where a vulnerability may not come to light for years.

In the interests of keeping this particular discussion short, the critical part is how you choose either your BIP39 words or the 64/32 digits representing your 256/128bits of entropy.  A reliable method is using balanced 6 sided dice to create your high entropy seed, using this method is considered very secure as long as you complete enough rolls to provide enough entropy - 99 dice rolls for 256bits of entropy.  The critical factor you need to consider is the first point of attack on your bitcoin is not access to your wallet, computer, or even seed phrase, it is low-entropy "sweeps".  Bad actors exist who are very well resourced using powerful computing installations to constantly 'sweep' bitcoin addresses seeking low entropy wallets that can be broken at less cost than the gain.  As unlikely as this appears, new bitcoiners who understand entropy basics poorly but insist on implementing their own security commonly fall victim to these attacks, their funds simply disappear from their wallet to a possibly untraceable (or unreachable) actor.  With enough entropy this attack vector becomes mathematically infeasible on human timescales and does not take much work to implement.

While some wallets will generate a high entropy seed phrase for you as a simpler mechanism than having to source, then roll dice, you have to trust the algorithms/hardware the wallet manufacturer has implemented.


## Users

Before you start, nominate usernames and their associated passwords.  SSH login users will have passwords removed and will be replaced with public/private keys.

&lt;user> (nominated system user name)<br>
&lt;password>

_root_:<br>
&lt;password>

Lightning Wallet HSM Encryption<br>
&lt;password>


Mempool MariaDB root - mempool database root user - password is created in the mempool installation section of this document.

Mempool MariaDB mempool_usr - mempool database user - as per the above, password is created in the mempool installation section of this document.

Set in the .env file for Bitcoin RPC Explorer, user defaults to admin.  Password will be required when making requests to the Bitcoin RPC Explorer:

BTCEXP_BASIC_AUTH_PASSWORD

## Media and Installation


### Media

Obtain the installation media, select amd64 minimal for a _network install_:

[https://www.debian.org/distrib/netinst](https://www.debian.org/distrib/netinst)

Use Balena Etcher to write the image to a USB stick.


### Installation Options



* select graphical install (to make it visually simpler to select options)
* select the onboard wifi for delivery
* choose guided, entire disk
* deselect Debian Desktop Environment, deselect any preselected GUI
* select SSH server


### 


## General Notes on Debian 12

Currently, after rebooting, services may take several minutes to successfully initialize.  Checking service status in the meantime can report errors or not running.  Ensure sufficient time is given for startup before proceeding to try to troubleshoot.  An example error is access denied accessing .cookie in the bitcoin data root folder.  After startup services might not be able to read the .cookie until it has been recreated, then the service will resume as normal automatically.

### System Power Commands

```console
# power off
root@debnode:~# systemctl poweroff

# reboot
root@debnode:~# systemctl reboot
```

### Services Commands

```console
# reload the services configuration
root@debnode:~# systemctl daemon-reload

# stop/start/display status of services

# Note: When shutting down bitcoind.service, stop these other services first, otherwise their 
# dependency on bitcoind.service will cause it to keep restarting while you are attempting maintenance.

root@debnode:~# systemctl <stop/start/restart/status> bitcoind.service
root@debnode:~# systemctl <stop/start/restart/status> electrs.service
root@debnode:~# systemctl <stop/start/restart/status> lightningd.service
root@debnode:~# systemctl <stop/start/restart/status> btcrpcexplorer.service
root@debnode:~# systemctl <stop/start/restart/status> mempool.service
root@debnode:~# systemctl <stop/start/restart/status> tor.service
root@debnode:~# systemctl <stop/start/restart/status> i2pd.service
root@debnode:~# systemctl <stop/start/restart/status> nginx.service
```

### Force Wifi 5GHz

This is more a sideline configuration if your network and your computer supports it.  Devices such as microwave ovens can severely disrupt 2.4GHz wifi and this can be mitigated by configuring iwlwifi to disable 11ax.

```console
# check that your wifi device has the disable_11ax capability:
root@debnode:~# modinfo -p iwlwifi

# you should expect to see similar to the following at the end of the output, otherwise don't proceed further:
disable_11ax:Disable HE capabilities (default: false) (bool)

# edit the iwlwifi configuration to set disable_11ax to 1:
root@debnode:~# nano /etc/modprobe.d/iwlwifi.conf

# add this configuration and save the file:
options iwlwifi disable_11ax=1
```

## Data Drive

You will want a data drive for the blockchain data and indexes used for our available services.  This drive should have a 2TB EXT4 partition available for mounting later.

## General Dependencies


### Prepare the SSH Working Environment

On the host computer that will be used to remotely operate the node, open two instances of PuTTY and stack them vertically.  In the top one, login as &lt;user>, but switch to su once logged in.  Leave the lower instance, leave it logged in as &lt;user>.  From this point forward, commands will be prefixed referring to the su instance:


```console
user@debnode:~$ su -
root@debnode:~# <commands>
```


And the user instance:




```console
user@debnode:~$ user commands
```



#### 


## Debian Configuration


### Update and Upgrade

Your system will need to be kept up to date to continue installing packages and to keep your node secure.  If packages fail to install, as well as being a regular maintenance routine, perform and update and upgrade.

```console
root@debnode:~# apt update

# it is possible you may see a signature verification error from an expired signature, beginning with this:
# An error occurred during the signature verification
# you may need to update the expired key, see the relevant services section below relating to retrieving the current key, starting with the command:
# wget -qO- 

root@debnode:~# apt upgrade
```

### Install GPG



```console
root@debnode:~# apt install -y git \
  gpg \
  curl \
  software-properties-common \
  python3 \
  python3-launchpadlib
```



### Only allow SSH from the local network



```console
root@debnode:~# apt install -y ufw
root@debnode:~# # use your node subnet ip 1st 3 digit sets:
root@debnode:~# ufw allow from <ip1.ip2.ip3.0/24> to any port ssh comment 'Allow SSH for LAN'
root@debnode:~# ufw enable
root@debnode:~# ufw status
```



### Prevent brute force attack



```console
root@debnode:~# apt install -y fail2ban
root@debnode:~# cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
root@debnode:~# nano /etc/fail2ban/jail.local

#towards the end of the file is an uncommented [sshd] section
[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
backend=systemd

#save and exit

root@debnode:~# systemctl restart fail2ban

#observe this output for errors:
root@debnode:~# systemctl status fail2ban
```



### Disable tunneled clear text passwords

```console
root@debnode:~# nano /etc/ssh/sshd_config

#use ctrl-w to find PasswordAuthentication, uncomment it and change it to no:
PasswordAuthentication no

# save and exit sshd_config
```





## Install the TOR daemon



```console
# note the output
root@debnode:~# dpkg --print-architecture

root@debnode:~# nano /etc/apt/sources.list.d/tor.list
#change <architecture> to the output of print-architecture
deb     [arch=<architecture> signed-by=/usr/share/keyrings/tor-archive-keyring.gpg] https://deb.torproject.org/torproject.org bookworm main
deb-src [arch=<architecture> signed-by=/usr/share/keyrings/tor-archive-keyring.gpg] https://deb.torproject.org/torproject.org bookworm main

# save and exit tor.list

root@debnode:~# wget -qO- https://deb.torproject.org/torproject.org/A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89.asc | gpg --dearmor | tee /usr/share/keyrings/tor-archive-keyring.gpg >/dev/null

root@debnode:~# apt update
root@debnode:~# apt install -y tor deb.torproject.org-keyring
```



### Install the I2P daemon


```console
root@debnode:~# apt install -y python3-launchpadlib apt-transport-https i2pd
root@debnode:~# systemctl enable i2pd
```



#### 


### Install nginx



```console
root@debnode:~# apt install -y nginx-extras
root@debnode:~# nano /etc/nginx/nginx.conf

# remove all the existing config and replace it with the following:
user www-data;
worker_processes 1;
pid /run/nginx.pid;
error_log /var/log/nginx/error.log;
include /etc/nginx/modules-enabled/*.conf;

events {
        worker_connections 768;
}

stream {
        ssl_certificate /etc/ssl/certs/nginx.crt;
        ssl_certificate_key /etc/ssl/private/nginx.key;
        ssl_session_cache shared:SSL:1m;
        ssl_session_timeout 4h;
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_prefer_server_ciphers on;

        include /etc/nginx/streams-enabled/*.conf;
}
# save and exit nginx.conf

root@debnode:~# openssl req -x509 -newkey rsa:4096 -days 365 -keyout /etc/ssl/private/nginx.key -out /etc/ssl/certs/nginx.crt -nodes -subj "/CN=localhost"

root@debnode:~# nginx -s reload
root@debnode:~# service nginx restart

root@debnode:~# nginx -t
# output should be similar to the following:
  nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
  nginx: configuration file /etc/nginx/nginx.conf test is successful
```



#### 


### Check TOR



```console
root@debnode:~# systemctl status tor.service
# output should resemble the following:
 ● tor.service - Anonymizing overlay network for TCP (multi-instance-master)
     Loaded: loaded (/lib/systemd/system/tor.service; enabled; preset: enabled)
     Active: active (exited) since Sun 2024-03-17 20:43:34 AEST; 3 days ago
   Main PID: 11852 (code=exited, status=0/SUCCESS)
        CPU: 1ms
```


### Check i2PD



```console
root@debnode:~# systemctl status i2pd.service
# output should resemble the following:
● i2pd.service - I2P Router written in C++
     Loaded: loaded (/lib/systemd/system/i2pd.service; enabled; preset: enabled)
     Active: active (running) since Sun 2024-03-17 21:18:01 AEST; 3 days ago
       Docs: man:i2pd(1)
             https://i2pd.readthedocs.io/en/latest/
   Main PID: 	14856 (i2pd)
         Tasks: 	14 (limit: 9310)
     Memory: 	116.5M
          CPU: 	33min 809ms
     CGroup: /system.slice/i2pd.service
             └─14856 /usr/sbin/i2pd --conf=/etc/i2pd/i2pd.conf --tunconf=/etc/i2pd/tunnels.conf  --tunnelsdir=/etc/i2pd/tunnels.conf.d --pidfile=/run/i2pd/i2pd.pid --logfile=/var/log/conf --daemon --service

Mar 17 21:18:01 debnode systemd[1]: Starting i2pd.service - I2P Router written in C++...
Mar 17 21:18:01 debnode systemd[1]: Started i2pd.service - I2P Router written in C++.
lines 1-14/14 (END)
```





### Check nginx


```console
root@debnode:~# systemctl status nginx.service

# output should resemble the following:
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Thu 2024-03-21 19:09:16 AEST; 19min ago
       Docs: man:nginx(8)
    Process: 22125 ExecStartPre=/usr/sbin/nginx -t -q -g daemon on; master_process on; (code=exited, status=0/SUCCESS)
    Process: 22126 ExecStart=/usr/sbin/nginx -g daemon on; master_process on; (code=exited, status=0/SUCCESS)
   Main PID: 22127 (nginx)
      Tasks: 2 (limit: 9310)
     Memory: 3.7M
        CPU: 77ms
     CGroup: /system.slice/nginx.service
             ├─22127 "nginx: master process /usr/sbin/nginx -g daemon on; master_process on;"
             └─22128 "nginx: worker process"

Mar 21 19:09:16 debnode systemd[1]: Starting nginx.service - A high performance web server and a reverse proxy server...
Mar 21 19:09:16 debnode systemd[1]: Started nginx.service - A high performance web server and a reverse proxy server.
```





### Add Users



```console
root@debnode:~# adduser -disabled-password -gecos "" bitcoin
root@debnode:~# adduser -disabled-password -gecos "" electrs
root@debnode:~# adduser -disabled-password -gecos "" lightning
root@debnode:~# adduser -disabled-password -gecos "" rtl
root@debnode:~# adduser -disabled-password -gecos "" btcrpcexplorer
root@debnode:~# adduser -disabled-password -gecos "" mempool
```



#### Setup SSH Keys

At the host computer run PuTTY Keygen:

![](https://raw.githubusercontent.com/ascii-human/bitcoin/main/docs/images/debian12_btc_node/putty_keygen.png "PuTTY Keygen")

Click Generate, and follow the prompt to move your mouse over the grey area in PuTTY Key Generator.

Saving the public key first saves the file without an extension.  Subsequently saving the private key overwrites that file with the private key.  By saving the private key first it will save with the extension, thereby allowing the public key to be saved without an extension and without overwriting the private key.  Alternatively ensure you add the .ppk extension for the private key.


Save the private key after answering ‘Yes’ to whether you want to save it without a passphrase:


![](https://raw.githubusercontent.com/ascii-human/bitcoin/main/docs/images/debian12_btc_node/save_privkey.png "Save Private Key")


Save the resulting public key without any extension:


![](https://raw.githubusercontent.com/ascii-human/bitcoin/main/docs/images/debian12_btc_node/save_pubkey.png "Save Public Key")



In PuTTY Key Generator, copy the text produced in the Public Key text field, this will be pasted into a new file on the node.


Starting with the electrs user, in PuTTY, save a new profile for electrs and select the private key file created earlier:


![](https://raw.githubusercontent.com/ascii-human/bitcoin/main/docs/images/debian12_btc_node/putty_privkey.png "Save the private key to the PuTTY ssh profile")


On the client:


```console
root@debnode:~# cd /home/electrs
root@debnode:~/home/electrs# mkdir .ssh
root@debnode:~/home/electrs# cd .ssh
root@debnode:~/home/electrs/.ssh# nano authorized_keys
# paste the public key copied from the PuTTY key generator text field
# save and exit the authorized_keys file
```

Set the auto login username under Connection->Data:


![](https://raw.githubusercontent.com/ascii-human/bitcoin/main/docs/images/debian12_btc_node/putty_autologin_user.png "Set the auto login username in PuTTY")


Now when you open the connection it will be logged in as user electrs.  Repeat this for the other users **including the &lt;user> and root accounts**.  Later, we will login as those users via public/private keys in order to setup their respective services.


#### Set Root Terminal Colors

By default root terminal colors won't display in the shell for root, so change the root shell default config:

```console
root@debnode:~# nano ~/.bashrc
```

Uncomment the options under the instruction that looks like:

```console
# You may uncomment the following lines if you want `ls' to be colorized:
```

#### Set Other User Terminal Colors

Very similar to root, login as the user and edit ~/.bashrc and uncomment this line:

```console
force_color_prompt=yes
```

## Install Bitcoin Core

Go to here to find the latest binaries:

[Bitcoin Core Binaries](https://bitcoincore.org/bin/)

Worthy of its own separate study, as a bitcoiner you decide on the bitcoin core version that both meets your needs and what you are prepared to support consensus-wise.  Consensus of sovereign individuals is the deciding factor of the Bitcoin protocol so you should be prepared to educate yourself on the nuances of Core releases, any potential controversies, key talking points, potential vulnerabilities (and their fixes), and desirable or undesirable longer term consequences of these individual releases.  This is fundamental to being your own bank and defining your own rules of engagement with your bank.  This differs from most traditional software where often the best practise is to remain up to date.  To put this into perspective, there are live nodes still running Core 0.5.4, we can't know what their motivations are but all the same they contribute to Bitcoin's consensus mechanism and will still be an effective self-hosted bank.  While there are many opinions on this, the only opinion that matters is your own and your participation in the network relies on the fundamental consensus rules set out by the Bitcoin protocol itself and agreed upon by participants to create the longest chain.


### Download, Verify and Install, Assuming Bitcoin v26.0 For Example

Download the matching binary, e.g., for Bitcoin 26.0 installed on an Intel i5 Debian 12 pc, copy the link:

[https://bitcoincore.org/bin/bitcoin-core-26.0/bitcoin-26.0-x86_64-linux-gnu.tar.gz](https://bitcoincore.org/bin/bitcoin-core-26.0/bitcoin-26.0-x86_64-linux-gnu.tar.gz)



```console
user@debnode:~$ wget https://bitcoincore.org/bin/bitcoin-core-26.0/bitcoin-26.0-x86_64-linux-gnu.tar.gz
user@debnode:~$ wget https://bitcoincore.org/bin/bitcoin-core-26.0/SHA256SUMS
user@debnode:~$ wget https://bitcoincore.org/bin/bitcoin-core-26.0/SHA256SUMS.asc

user@debnode:~$ sha256sum --ignore-missing --check SHA256SUMS
# expected output:
	bitcoin-26.0-x86_64-linux-gnu.tar.gz: OK

user@debnode:~$ git clone https://github.com/bitcoin-core/guix.sigs
user@debnode:~$ gpg --import guix.sigs/builder-keys/*

user@debnode:~$ gpg --verify SHA256SUMS.asc
user@debnode:~$ sha256sum bitcoin-26.0-x86_64-linux-gnu.tar.gz
# expected output:
	23e5ab226d9e01ffaadef5ffabe8868d0db23db952b90b0593652993680bb8ab  	bitcoin-26.0-x86_64-linux-gnu.tar.gz

# take that output and find it in SHA256SUMS
user@debnode:~$ grep 23e5ab226d9e01ffaadef5ffabe8868d0db23db952b90b0593652993680bb8ab SHA256SUMS
# expected output:
	23e5ab226d9e01ffaadef5ffabe8868d0db23db952b90b0593652993680bb8ab
	bitcoin-26.0-x86_64-linux-gnu.tar.gz

user@debnode:~$ tar -xzf bitcoin-26.0-x86_64-linux-gnu.tar.gz
```



```console
root@debnode:~# cp /home/<user>/bitcoin-26.0/bin/* /usr/local/bin
```

```console
user@debnode:~$ rm -r *

user@debnode:~$ ls /usr/local/bin
user@debnode:~$ bitcoind --version
```


## Electrs


```console
root@debnode:~# apt install -y cargo clang cmake
```

```console
electrs@debnode:~$ git clone https://github.com/romanz/electrs.git
electrs@debnode:~$ curl https://romanzey.de/pgp.txt | gpg --import

electrs@debnode:~$ cd electrs
electrs@debnode:~/electrs$ git tag | sort -V

electrs@debnode:~/electrs$ git checkout v0.10.4 # or latest version
electrs@debnode:~/electrs$ git verify-tag v0.10.4

electrs@debnode:~/electrs$ cargo build --locked --release
```

```console
root@debnode:~# ln -s /home/electrs/electrs/target/release/electrs /usr/local/bin/electrs

root@debnode:~# apt install -y \
  autoconf \
  automake \
  build-essential \
  git \
  libtool \
  libgmp-dev \
  libsqlite3-dev \
  python3 \
  python3-pip \
  net-tools \
  zlib1g-dev \
  libsodium-dev \
  gettext \
  python3-venv
```


### 


## Lightning



```console
lightning@debnode:~$ pip3 install --upgrade pip --break-system-packages

lightning@debnode:~$ curl -sSL https://install.python-poetry.org | python3 -

lightning@debnode:~$ git clone https://github.com/ElementsProject/lightning.git

lightning@debnode:~$ curl https://raw.githubusercontent.com/ElementsProject/lightning/master/contrib/keys/rustyrussell.txt | gpg --import

lightning@debnode:~$ cd lightning

lightning@debnode:~/lightning$ git tag | sort -V
lightning@debnode:~/lightning$ git checkout v24.02.1 # replace with latest version

lightning@debnode:~/lightning$ git verify-tag v24.02.1
lightning@debnode:~/lightning$ gpg --receive-keys <RSA key from previous command>

lightning@debnode:~/lightning$ curl -sSL https://install.python-poetry.org | python3 -
lightning@debnode:~/lightning$ . .profile
lightning@debnode:~/lightning$ poetry -version

lightning@debnode:~/lightning$ poetry install
lightning@debnode:~/lightning$ ./configure
lightning@debnode:~/lightning$ poetry run make
```

```console
root@debnode:~$ ln -s /home/lightning/lightning/lightningd/lightningd /usr/local/bin/lightningd
root@debnode:~$ ln -s /home/lightning/lightning/cli/lightning-cli /usr/local/bin/lightning-cli
root@debnode:~$ ln -s /home/lightning/lightning/tools/hsmtool /usr/local/bin/hsmtools

root@debnode:~$ curl -sL https://deb.nodesource.com/setup_18.x | bash -
root@debnode:~$ apt install -y nodejs
```


```console
user@debnode:~$ mkdir ~/.npm-global
user@debnode:~$ npm config set prefix '~/.npm-global'
user@debnode:~$ export PATH="$HOME/.pm-global/bin:$PATH"
```


Re-open the PuTTY lightning session.


```console
lightning@debnode:~$ git clone https://github.com/Ride-The-Lightning/c-lightning-REST.git
lightning@debnode:~$ curl https://keybase.io/suheb/pgp_keys.asc | gpg --import
lightning@debnode:~$ cd c-lightning-REST

lightning@debnode:~/c-lightning-REST$ git tag | sort -V

# substitute with latest version
lightning@debnode:~/c-lightning-REST$ git checkout v0.10.7
lightning@debnode:~/c-lightning-REST$ git verify-tag v0.10.7

lightning@debnode:~/c-lightning-REST$ npm install
```


```console
rtl@debnode:~$ git clone https://github.com/Ride-The-Lightning/RTL.git
rtl@debnode:~$ curl https://keybase.io/suheb/pgp_keys.asc | gpg --import

rtl@debnode:~$ cd RTL
rtl@debnode:~/RTL$ git tag | sort -V

# substitute with latest version
rtl@debnode:~/RTL$ git checkout v0.15.0
rtl@debnode:~/RTL$ git verify-tag v0.15.0

rtl@debnode:~/RTL$ npm install --only-prod --legacy-peer-deps
```

```console
user@debnode:~$ ls -l /usr/local/bin
# expected output:
  -rwxr-xr-x 1 root root  2306248 Mar 23 16:12 bitcoin-cli
  -rwxr-xr-x 1 root root 15685808 Mar 23 16:12 bitcoind
  -rwxr-xr-x 1 root root 41906912 Mar 23 16:12 bitcoin-qt
  -rwxr-xr-x 1 root root  4190456 Mar 23 16:12 bitcoin-tx
  -rwxr-xr-x 1 root root  2064096 Mar 23 16:12 bitcoin-util
  -rwxr-xr-x 1 root root  9663096 Mar 23 16:12 bitcoin-wallet
  lrwxrwxrwx 1 root root       44 Mar 23 19:08 electrs -> /home/electrs/electrs/target/release/electrs
  lrwxrwxrwx 1 root root       29 Mar 24 08:57 hsmtools -> /home/lightning/tools/hsmtool
  lrwxrwxrwx 1 root root       33 Mar 24 08:56 lightning-cli -> /home/lightning/cli/lightning-cli
  lrwxrwxrwx 1 root root       37 Mar 24 08:55 lightningd -> /home/lightning/lightningd/lightningd
  -rwxr-xr-x 1 root root 26316408 Mar 23 16:12 test_bitcoin
```



### 


## Services


### Allow the bitcoin user to access tor

```console
root@debnode:~# nano /etc/tor/torrc

# add the following lines to the end of torrc:
ControlPort 9051
CookieAuthentication 1
CookieAuthFileGroupReadable 1

# save and exit torrc

root@debnode:~# adduser bitcoin debian-tor
root@debnode:~# systemctl restart tor@default

# using a separate drive for the blockchain with a 2TB partition available (for example) at sda1
root@debnode:~# fdisk -l
# in this case our blockchain drive is listed as /dev/sda1
# for consistency with documentation, place the blockchain in
# /home/bitcoin/.bitcoin
root@debnode:~# mkdir /home/bitcoin/.bitcoin
root@debnode:~# mount /dev/sda1 /home/bitcoin/.bitcoin

# persist the mount for future reboots
root@debnode:~# nano /etc/fstab
# add these lines to the end, substitute sda1 with the drive you mounted
#device        mountpoint             fstype    options  dump   fsck
/dev/sda1    /home/bitcoin/.bitcoin    ext4    defaults    0    1

# save and exit fstab

# set ownership to the bitcoin group
root@debnode:~# chown -R bitcoin:bitcoin /home/bitcoin/.bitcoin
```





### Setup RPC Authentication



```console
# restrict access to the bitcoin group
bitcoin@debnode:~$ chmod 750 .bitcoin/
bitcoin@debnode:~$ cd .bitcoin

bitcoin@debnode:~/.bitcoin$ wget https://raw.githubusercontent.com/bitcoin/bitcoin/master/share/rpcauth/rpcauth.py

bitcoin@debnode:~/.bitcoin$ python3 rpcauth.py bitcoin
# copy all the output to the clipboard, including the line 'String to be appended to bitcoin.conf'

bitcoin@debnode:~/.bitcoin$ nano rpcauth.passwd
# paste the contents of the clipboard
# save and close rpcauth.passwd

bitcoin@debnode:~/.bitcoin$ rm rpcauth.py

bitcoin@debnode:~/.bitcoin$ chmod 400 rpcauth.passwd

bitcoin@debnode:~/.bitcoin$ ls -la
# rpcauth.passwd should now look like:
  -r-------- 1 bitcoin bitcoin      153 Mar 24 13:30 rpcauth.passwd
```



### Setup Bitcoin Config


```console
bitcoin@debnode:~/.bitcoin$ nano bitcoin.conf
# paste the following:
server=1
daemon=1

txindex=1
coinstatsindex=1
blockfilterindex=1
# uncomment if installing kibo
# reindex if setting this after blocks have been synced
#blocksxor=0

# filter spam
permitbaremultisig=0
datacarriersize=0

dns=0
dnsseed=0

#debug=tor
listen=1
onlynet=onion
bind=127.0.0.1
proxy=127.0.0.1:9050

#debug=i2p
onlynet=i2p
i2psam=127.0.0.1:7656
i2pacceptincoming=1

# add the rpcauth= line from the rpcauth.py output

# persist .cookie so permissions are retained
startupnotify=chmod g+r /home/bitcoin/.bitcoin/.cookie


# save and exit bitcoin.conf

bitcoin@debnode:~/.bitcoin$ chmod 640 bitcoin.conf
```


### Check TOR, I2PD and Bitcoin Status

```console
# final check that the services are running as expected
bitcoin@debnode:~$ systemctl status tor.service
bitcoin@debnode:~$ systemctl status i2pd.service
bitcoin@debnode:~$ bitcoind
bitcoin@debnode:~$ tail -f debug.log
# look for any errors, observe the blockchain sync progress
# stop the tail output after everything looks okay

bitcoin@debnode:~$ bitcoin-cli -getinfo
# output should resemble the following:
    Chain: main
    Blocks: 825530
    Headers: 836047
    Verification progress: ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒░ 96.5457%
    Difficulty: 73197634206448.34

    Network: in 0, out 8, total 8
    Version: 260000
    Time offset (s): -1
    Proxies: 127.0.0.1:9050 (ipv4, ipv6, onion, cjdns), 127.0.0.1:7656
     (i2p)
    Min tx relay fee rate (BTC/kvB): 0.00001000
    Warnings: (none)

bitcoin@debnode:~$ bitcoin-cli -netinfo
# output should resemble the following:
    Bitcoin Core client v26.0.0 - server 70016/Satoshi:26.0.0/
            onion     i2p   total   block  manual
    in          0       0       0
    out         8       0       8       0       3
    total       8       0       8

    Local addresses
    <your local address>.onion     	port   8333    score      4
    <your local address>.b32.i2p	port      0    score      4

bitcoin@debnode:~$ watch -t bitcoin-cli -getinfo
# wait for completion before proceeding

# set execute permissions so other bitcoin group members can traverse into /home/bitcoin/.bitcoin
bitcoin@debnode:~$ chmod g+rx /home/bitcoin
```



### Create the Bitcoin Service



```console
root@debnode:~# bitcoin-cli stop
root@debnode:~# nano /etc/systemd/system/bitcoind.service

# paste contents from here:
# bitcoind.service

[Unit]
Description=Bitcoin daemon
After=network.target tor.service i2p.service

[Service]

# Service execution
###################

ExecStart=/usr/local/bin/bitcoind -daemon \
                                  -pid=/run/bitcoind/bitcoind.pid \
                                  -conf=/home/bitcoin/.bitcoin/bitcoin.conf \
                                  -datadir=/home/bitcoin/.bitcoin \

# Process management
####################
Type=forking
PIDFile=/run/bitcoind/bitcoind.pid
Restart=on-failure
TimeoutSec=300
RestartSec=30

# Directory creation and permissions
####################################
User=bitcoin
UMask=0027

# /run/bitcoind
RuntimeDirectory=bitcoind
RuntimeDirectoryMode=0710

# Hardening measures
####################
# Provide a private /tmp and /var/tmp.
PrivateTmp=true

# Mount /usr, /boot/ and /etc read-only for the process.
ProtectSystem=full

# Disallow the process and all of its children to gain
# new privileges through execve().
NoNewPrivileges=true

# Use a new /dev namespace only populated with API pseudo devices
# such as /dev/null, /dev/zero and /dev/random.
PrivateDevices=true

# Deny the creation of writable and executable memory mappings.
MemoryDenyWriteExecute=true

[Install]
WantedBy=multi-user.target


# save and exit bitcoind.service

root@debnode:~# systemctl start bitcoind.service
root@debnode:~# systemctl status bitcoind.service
# expected output should resemble the following:
  ● bitcoind.service - Bitcoin daemon
     Loaded: loaded (/etc/systemd/system/bitcoind.service; disabled; preset: enabled)
     Active: active (running) since Mon 2024-03-25 19:51:57 AEST; 13s ago
    Process: 51622 ExecStart=/usr/local/bin/bitcoind -daemon -pid=/run/bitcoind/bitcoind.pid -conf=/home/bitcoin/.bitcoin/bitcoin.conf -datadir=/home/bitcoin/.bitcoin (code=>
    Main PID: 51623 (bitcoind)
      Tasks: 18 (limit: 9310)
    Memory: 1002.5M
        CPU: 17.118s
    CGroup: /system.slice/bitcoind.service
             └─51623 /usr/local/bin/bitcoind -daemon -pid=/run/bitcoind/bitcoind.pid -conf=/home/bitcoin/.bitcoin/bitcoin.conf -datadir=/home/bitcoin/.bitcoin

root@debnode:~# journalctl -fu bitcoind

# you can also verify the service is running as user bitcoin:
root@debnode:~# systemctl show -pUser,UID bitcoind.service
# add <user> to group bitcoin
root@debnode:~# adduser <user> bitcoin
```





### Authorise &lt;user> Permission for RPC Server



```console
user@debnode:~$ tail /etc/group
# expected output should contain:
	bitcoin:x:1001:<user>
```


```console
# allow <user> to read bitcoin.conf
root@debnode:~# chmod 660 /home/bitcoin/.bitcoin/bitcoin.conf
```



```console
user@debnode:~$ bitcoin-cli -getinfo
# expected output should resemble the following:
  error: Could not locate RPC credentials. No authentication cookie could be found, and
  RPC password is not set.  See -rpcpassword and -stdinrpcpass.  Configuration file:
  (/home/<user>/.bitcoin/bitcoin.conf)

# remove the .bitcoin folder that was created when we ran bitcoind earlier.
user@debnode:~$ rm -rf .bitcoin

# create a symbolic link to the .bitcoin folder
user@debnode:~$ ln -s /home/bitcoin/.bitcoin ./.bitcoin

# show that we can now read .bitcoin/.cookie
user@debnode:~$ bitcoin-cli -getinfo
# expected output should resemble the following:
  Chain: main
  Blocks: 836502
  Headers: 836502
  Verification progress: 100.0000%
  Difficulty: 83947913181361.55

  Network: in 1, out 13, total 14
  Version: 260000
  Time offset (s): -1
  Proxies: 127.0.0.1:9050 (ipv4, ipv6, onion, cjdns), 127.0.0.1:7656 (i2p)
  Min tx relay fee rate (BTC/kvB): 0.00001000

  Warnings: (none)
```



### Electrum Server


#### Add the electrs User to Group bitcoin


```console
root@debnode:~# adduser electrs bitcoin
```

```console
user@debnode:~$ id electrs
#output should resemble the following:
    uid=1002(electrs) gid=1002(electrs)
    groups=1002(electrs),100(users),1001(bitcoin)
```



#### Setup electrs Configuration

As the bitcoin user, create the electrsdb directory before we create the symbolic link further down:
```console
bitcoin@debnode:~$ mkdir .bitcoin/electrsdb
```

electrs configuration as electrs user:
```console
electrs@debnode:~$ mkdir .electrs
electrs@debnode:~$ nano electrs.conf

# add the configuration
network = "bitcoin"
daemon_dir = "/home/bitcoin/.bitcoin"
daemon_rpc_addr = "127.0.0.1:8332"
daemon_p2p_addr = "127.0.0.1:8333"

electrum_rpc_addr = "127.0.0.1:50001"
db_dir = "/home/electrs/.electrs/db"
index_lookup_limit = 1000

log_filters = "INFO"

# save and exit electrs.conf

# assuming we will use the mounted bitcoin data drive which will hold the electrum database in electrumdb
electrs@debnode:~$ ln -s /home/bitcoin/.bitcoin/electrsdb ./.electrs/db
```





#### Allow the Electrum User to Write to the Symbolically Linked db Directory


```console
root@debnode:~# chown -R :bitcoin /home/bitcoin/.bitcoin/electrsdb
root@debnode:~# chmod -R 770 /home/bitcoin/.bitcoin/electrsdb
```



#### Run electrs

```console
electrs@debnode:~$ electrs --conf .electrs/electrs.conf
# wait for indexing to catch up
```



#### Electrum Server Reverse Proxy Configuration for Nginx

```console
root@debnode:~# cd /etc/nginx
root@debnode:/etc/nginx# mkdir streams-enabled
root@debnode:/etc/nginx# nano streams-enabled/electrs.conf

# add this to electrs.conf
upstream electrs {
        server 127.0.0.1:50001;
}

server {
        listen 50002 ssl;
        proxy_pass electrs;
}
# save and exit electrs.conf

root@debnode:/etc/nginx# nginx -t
# output should resemble the following:
    nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
    nginx: configuration file /etc/nginx/nginx.conf test is successful

root@debnode:/etc/nginx# systemctl restart nginx.service

root@debnode:/etc/nginx# cd

root@debnode:~# nano /etc/systemd/system/electrs.service

# copy the content from here

[Unit]
Description=Electrs daemon
Wants=bitcoind.service
After=bitcoind.service

[Service]

# Service execution
###################
ExecStart=/usr/local/bin/electrs --conf /home/electrs/.electrs/electrs.conf

# Process management
####################
Type=simple
Restart=always
TimeoutSec=120
RestartSec=30
KillMode=process

# Directory creation and permissions
####################################
User=electrs

# /run/electrs
RuntimeDirectory=electrs
RuntimeDirectoryMode=0710

# Hardening measures
####################
# Provide a private /tmp and /var/tmp.
PrivateTmp=true

# Use a new /dev namespace only populated with API pseudo devices
# such as /dev/null, /dev/zero and /dev/random.
PrivateDevices=true

# Deny the creation of writable and executable memory mappings.
MemoryDenyWriteExecute=true

[Install]
WantedBy=multi-user.target

# save and exit electrs.service
```



#### Enable and Start Electrum Server Service

```console
root@debnode:~# systemctl enable electrs.service
root@debnode:~# systemctl start electrs.service
root@debnode:~# systemctl status electrs.service
# output should resemble the following:
    ● electrs.service - Electrs daemon
     Loaded: loaded (/etc/systemd/system/electrs.service; enabled; preset: 
      enabled)
     Active: active (running) since Wed 2024-03-27 21:28:01 AEST; 1min 15s 
      ago
     Main PID: 55477 (electrs)
      Tasks: 19 (limit: 9310)
     Memory: 2.8G
      CPU: 1min 20.488s
     CGroup: /system.slice/electrs.service
             └─55477 /usr/local/bin/electrs --conf     
             /home/electrs/.electrs/electrs.conf

  Mar 27 21:28:06 <pc name> electrs[55477]: [2024-03-27T11:28:06.534Z INFO 
    electrs::index] indexing 1 blocks: [836511..836511]
  Mar 27 21:28:06 <pc name> electrs[55477]: [2024-03-27T11:28:06.614Z INFO 
    electrs::chain] chain updated:
            
  tip=000000000000000000033f57508f1dbe99ac84382acf463ac72118a70bc1d9d3,
    height=8365>
```

```console
# check the Electrum Server Listening Port
electrs@debnode:~$ lsof -i -P -n | grep LISTEN
# output should resemble the following
  electrs 55477 electrs    3u  IPv4 273261      0t0  TCP 127.0.0.1:4224 (LISTEN)
  electrs 55477 electrs    4u  IPv4 273262      0t0  TCP 127.0.0.1:50001 (LISTEN)
```

```console
root@debnode:~# # use your node subnet ip 1st 3 digit sets:
root@debnode:~# ufw allow from <your node subnet.0 - e.g. 192.168.1.0>/24 to any port 50002 comment 'Allow electrs from LAN'
root@debnode:~# ufw status
# output should resemble the following
  Status: active
  To                         Action      From
  --                         ------      ----
  22/tcp                     ALLOW       <local network>/24              # Allow SSH for LAN
  50002                      ALLOW       <local netowrk>/24              # Allow electrs from LAN
```

### Lightning


```console
root@debnode:~# adduser lightning bitcoin
root@debnode:~# adduser lightning debian-tor
root@debnode:~# ln -s /home/bitcoin/.bitcoin/ /home/lightning/.bitcoin

# install rust
root@bitcorn:~# apt update
root@bitcorn:~# apt install -y cargo rustc protobuf-compiler pkg-config libssl-dev
```




```console
lightning@bitcorn:~$ curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
lightning@bitcorn:~$ source "$HOME/.cargo/env"
lightning@bitcorn:~$ echo 'source "$HOME/.cargo/env"' >> ~/.bashrc

# update rustup
lightning@bitcorn:~$ rustup --version
lightning@bitcorn:~$ which rustup

lightning@bitcorn:~$ rustup update stable
lightning@bitcorn:~$ rustup default stable

# lightning
lightning@debnode:~$ mkdir .lightning
lightning@debnode:~$ nano .lightning/config

# verify the installs
lightning@bitcorn:~$ rustc --version
lightning@bitcorn:~$ cargo --version
```

Paste the config, replacing my_alias with up to 32 bytes of UTF-8 characters avoiding personal identifiers:

```console
alias=<my_alias>
rgb=000000

daemon
network=bitcoin
log-file=/home/lightning/.lightning/lightning.log
log-level=debug

fee-base=1000
fee-per-satoshi=1
min-capacity-sat=5000000

large-channels
funding-confirms=2
autocleaninvoice-cycle=86400
autocleaninvoice-expired-by=86400

proxy=127.0.0.1:9050
bind-addr=0.0.0.0:9736
addr=statictor:127.0.0.1:9051/torport=9736
always-use-proxy=true

# backup
wallet=sqlite3:///home/lightning/.lightning/bitcoin/lightningd.sqlite3:/home/lightning/cln-backup/lightningd.sqlite3

# plugins
plugin-dir=/home/lightning/.lightning/plugins-enabled

# REST Server
rest-port=3001
rest-docport=4001
rest-protocol=https

# save and close config

lightning@debnode:~$ mkdir cln-backup
lightning@debnode:~$ mkdir -p .lightning/plugins-enabled
lightning@debnode:~$ mkdir -p .lightning/plugins-available

# run the REST server as a plugin
lightning@debnode:~$ mv c-lightning-REST/ .lightning/plugins-available/

lightning@debnode:~$ ln -s /home/lightning/.lightning/plugins-available/c-lightning-REST/clrest.js /home/lightning/.lightning/plugins-enabled/cln-rest.js

lightning@bitcorn:~$ cd ~/lightning

# cleanup & dependency update
lightning@bitcorn:~/lightning$ rm -rf target/ Cargo.lock
lightning@bitcorn:~/lightning$ rm -rf ~/.cargo/registry/index ~/.cargo/registry/cache ~/.cargo/git/db
lightning@bitcorn:~/lightning$ cargo update

lightning@bitcorn:~/lightning$ ./configure --disable-rust
lightning@bitcorn:~/lightning$ uv sync --all-extras --all-groups --frozen
lightning@bitcorn:~/lightning$ uv run make -j$(nproc)

lightning@debnode:~$ nano .cln-passwd
# enter your hsm_secret passphrase

# save and exit the file

lightning@bitcorn:~$ chmod 400 .cln-passwd

# update symlinks
root@bitcorn:~# ln -sf /home/lightning/lightning/lightningd/lightningd /usr/local/bin/lightningd
root@bitcorn:~# ln -sf /home/lightning/lightning/cli/lightning-cli /usr/local/bin/lightning-cli

# stop any existing install
root@bitcorn:~# systemctl stop lightningd.service 2>/dev/null || true

lightning@debnode:~$ lightningd

# wait around a minute
lightning@bitcorn:~$ lightning-cli getinfo

lightning@debnode:~$ tail -f .lightning/lightning.log

# encrypt the wallet
lightning@debnode:~$ lightning-cli stop
lightning@debnode:~$ cd .lightning/bitcoin

lightning@debnode:~/.lightning/bitcoin$ hsmtools encrypt hsm_secret

lightning@debnode:~/.lightning/bitcoin$ cd ..
lightning@debnode:~/.lightning$ nano config


lightningd
# enter the passphrase used to encrypt hsm_secret

tail -f lightning.log
lightning-cli getinfo

lightning-cli stop
```




#### Run Core Lightning as a Service


```console
lightning@debnode:~/.lightning$ cd ~
lightning@debnode:~$ nano .cln-passwd
# enter the hsm_secret passphrase
# save and exit .cln-passwd

lightning@debnode:~$ chmod 400 .cln-passwd
```



```console
root@debnode:~# nano /etc/systemd/system/lightningd.service

# copy and paste the sample configuration:
[Unit]
Description=CLN daemon
Requires=bitcoind.service
After=bitcoind.service
Wants=network-online.target
After=network-online.target

[Service]
ExecStart=/bin/sh -c ' (cat /home/lightning/.cln-passwd;echo;cat /home/lightning/.cln-passwd) | \
                       /usr/local/bin/lightningd \
                       --conf=/home/lightning/.lightning/config \
                       --hsm-passphrase \
                       --daemon \
                       --pid-file=/run/lightningd/lightningd.pid'

ExecStop=/bin/sh -c '/usr/local/bin/lightning-cli stop'

RuntimeDirectory=lightningd

User=lightning

# process management
Type=simple
PIDFile=/run/lightningd/lightningd.pid
Restart=on-failure
TimeoutSec=240
RestartSec=30

# hardening measures
PrivateTmp=true
ProtectSystem=full
NoNewPrivileges=true
PrivateDevices=true

[Install]
WantedBy=multi-user.target

# save and exit lightningd.service

# this first phase of setting up the service demonstrates a failure due to no encryption password provided

root@debnode:~# systemctl enable lightningd.service
root@debnode:~# systemctl start lightningd.service
root@debnode:~# systemctl status lightningd.service
# output should resemble the following:
● lightningd.service - CLN daemon
     Loaded: loaded (/etc/systemd/system/lightningd.service; enabled; preset: enabled)
     Active: active (running) since Sun 2024-03-31 09:46:40 AEST; 9s ago
   Main PID: 63302 (lightningd)
      Tasks: 26 (limit: 9310)
     Memory: 117.2M
        CPU: 8.664s
     CGroup: /system.slice/lightningd.service
             ├─63302 /usr/local/bin/lightningd --conf=/home/lightning/.lightning/config --daemon --pid-file=/run/lightningd/lightningd.pid
             ├─63303 /home/lightning/lightning/plugins/autoclean
             ├─63304 /home/lightning/lightning/plugins/chanbackup
             ├─63305 /home/lightning/lightning/plugins/bcli
             ├─63306 /home/lightning/lightning/plugins/commando
             ├─63308 /home/lightning/lightning/plugins/funder
             ├─63309 /home/lightning/lightning/plugins/topology
             ├─63310 /home/lightning/lightning/plugins/keysend
             ├─63311 /home/lightning/lightning/plugins/offers
             ├─63312 /home/lightning/lightning/plugins/pay
             ├─63313 /home/lightning/lightning/plugins/recover
             ├─63314 /home/lightning/lightning/plugins/txprepare
             ├─63315 /home/lightning/lightning/plugins/cln-renepay
             ├─63316 /home/lightning/lightning/plugins/spenderp
             ├─63317 /home/lightning/lightning/plugins/sql


root@debnode:~# journalctl -fu lightningd
```

```console
lightning@debnode:~$ lightning-cli getinfo
```



#### Allow &lt;user> to Access Lightning


```console
root@debnode:~# adduser <user> lightning
root@debnode:~# ln -s /home/lightning/.lightning /home/<user>/.lightning
```

```console
user@debnode:~$ lightning-cli --help
```

#### Give the lightning user access to lightning-rpc


```console
root@debnode:~# systemctl stop lightningd.service
root@debnode:~# nano /etc/systemd/system/lightningd.service
```

Modify ExecStart to allow access for group members to /home/lightning/lightning/lightning-rpc:

```console
ExecStart=/bin/sh -c ' (cat /home/lightning/.cln-passwd;echo;cat /home/lightning/.cln-passwd) | \
                       /usr/local/bin/lightningd \
                       --conf=/home/lightning/.lightning/config \
                       --daemon \
                       --pid-file=/run/lightningd/lightningd.pid \
                       --rpc-file-mode=0660'

# save and exit lightningd.service

root@debnode:~# systemctl daemon-reload
root@debnode:~# systemctl start lightningd.service

# give group users access to /home/lightning/.lightning/bitcoin
root@debnode:~# chmod g+rx /home/lightning/.lightning/bitcoin
```

Test access:


```console
user@debnode:~$ lightning-cli getinfo

# json should output showing details of the lightning node
```


Restrict access to the config and the logs:


```console
lightning@debnode:~$ cd ~/.lightning
lightning@debnode:~/.lightning$ chmod 660 config
lightning@debnode:~/.lightning$ chmod 660 lightning.log
```


#### Run Ride The Lightning (RTL) as a Service


```console
rtl@debnode:~$ cd RTL
rtl@debnode:~/RTL$ nano RTL-Config.json
```

Enter the RTL config, nominating your own password for multiPass and save & exit the file:

```console
{
  "multiPass": "<password>",
  "port": "3000",
  "defaultNodeIndex": 1,
  "SSO": {
    "rtlSSO": 0,
    "rtlCookiePath": "",
    "logoutRedirectLink": ""
  },
  "nodes": [
    {
      "index": 1,
      "lnNode": "Core_Lightning",
      "lnImplementation": "CLN",
      "Authentication": {
        "macaroonPath": "/home/rtl",
        "configPath": "/home/lightning/.lightning/config"
      },
      "Settings": {
        "userPersona": "OPERATOR",
        "themeMode": "NIGHT",
        "themeColor": "PURPLE",
        "channelBackupPath": "/home/rtl/backup-rtl",
        "logLevel": "ERROR",
        "lnServerUrl": "https://localhost:3001",
        "fiatConversion": false
      }
    }
  ]
}
```

Setup the backup directory:

```console
rtl@debnode:~/RTL$ cd
rtl@debnode:~$ mkdir backup-rtl
```

Copy the REST server macaroon to avoid permissions to that location:

```console
root@debnode:~# cp /home/lightning/.lightning/plugins-available/c-lightning-REST/certs/access.macaroon /home/rtl
root@debnode:~# cd /home/rtl
root@debnode:/home/rtl# chown rtl:rtl access.macaroon
```

Restrict macaroon file access to the owner:

```console
root@debnode:/home/rtl# chmod 400 /home/lightning/.lightning/plugins-available/c-lightning-REST/certs/access.macaroon
root@debnode:/home/rtl# chmod 400 /home/rtl/access.macaroon
```

Install the CLNRest plugin to core lightning:

```console
# installing the plugin with --break-system-packages is less than ideal but is a placeholder for now
lightning@debnode:~/.lightning$ pip install -r ./lightning/plugins/clnrest/requirements.txt --break-system-packages
```

```console
root@debnode:~/home/rtl# systemctl stop lightningd
root@debnode:~/home/rtl# systemctl daemon-reload
root@debnode:~/home/rtl# systemctl start lightningd
```


### BTC RPC Explorer

#### Add btcrpcexplorer User to the bitcoin Group

```console
root@debnode:~/home/rtl# adduser btcrpcexplorer bitcoin
```

#### Symbolically Link the .bitcoin Directory

```console
btcrpcexplorer@debnode:~$ ln -s /home/bitcoin/.bitcoin ./.bitcoin
```

#### Clone the Github Repository and Install

Temporarily set the version to the latest github release (https://github.com/janoside/btc-rpc-explorer), download the code and install:

```console
btcrpcexplorer@debnode:~$ VERSION=3.4.0
btcrpcexplorer@debnode:~$ cd btc-rpc-explorer
btcrpcexplorer@debnode:~/btc-rpc-explorer$ npm install
```

#### Create the .env Configuration File

```console
btcrpcexplorer@debnode:~/btc-rpc-explorer$ cp .env-sample .env
btcrpcexplorer@debnode:~/btc-rpc-explorer$ nano .env
```

Uncomment and modify these lines as required:

```console
BTCEXP_BITCOIND_HOST=127.0.0.1
BTCEXP_BITCOIND_PORT=8332

# set the path to .cookie which is contained in the .bitcoin directory we symbolically linked earlier
BTCEXP_BITCOIND_COOKIE=/home/btcrpcexplorer/.bitcoin/.cookie
BTCEXP_BITCOIND_RPC_TIMEOUT=5000

# btcrpcexplorer needs an address api for address lookup, so we link it to our electrum server
BTCEXP_ADDRESS_API=electrum
BTCEXP_ELECTRUM_SERVERS=tcp://127.0.0.1:50001
BTCEXP_ELECTRUM_TXINDEX=true

# required only for slow devices
BTCEXP_SLOW_DEVICE_MODE=false

BTCEXP_PRIVACY_MODE=true

# accessing the RPC Browser and RPC Terminal will require a password, set it here (user is defaulted to admin):
BTCEXP_BASIC_AUTH_PASSWORD=my_secure_password
```

#### Setup NGINX Reverse Proxy

Setup the NGINX reverse proxy configuration for routing encrypted HTTPS traffic external to the node internally to BTC RPC Explorer:

```console
root@debnode:~# nano /etc/nginx/streams-enabled/btcrpcexplorer-reverse-proxy.conf

# add the following to the config and save it:
upstream btcrpcexplorer {
  server 127.0.0.1:3002;
}

server {
  listen 4000 ssl;
  proxy_pass btcrpcexplorer;
}
```

Test the configuration and reload NGINX:

```console
root@debnode:~# nginx -t
root@debnode:~# systemctl reload nginx
```

Allow HTTPS requests through the firewall:

```console
root@debnode:~# ufw allow 4000/tcp comment 'allow BTC RPC Explorer SSL'
root@debnode:~# ufw status
```

#### Test and Run

```console
btcrpcexplorer@debnode:~/btc-rpc-explorer$ npm run start
```

Access BTC RPC Explorer from a browser using the assigned NGINX port and accessing via https:

https://\<node-ip\>:4000

#### Create the Service

```console
root@debnode:~# nano /etc/systemd/system/btcrpcexplorer.service

# add the service configuration and save the service file:

[Unit]
Description=BTC RPC Explorer
After=bitcoind.service electrs.service
PartOf=bitcoind.service

[Service]
WorkingDirectory=/home/btcrpcexplorer/btc-rpc-explorer
ExecStart=/usr/bin/npm start
User=btcrpcexplorer

Restart=always
RestartSec=30

[Install]
WantedBy=multi-user.target
```

### Mempool Explorer

#### Add mempool User to the bitcoin Group

```console
root@debnode:~# adduser mempool bitcoin
```

#### Symbolically Link the .bitcoin Directory

```console
mempool@debnode:~$ ln -s /home/bitcoin/.bitcoin ./.bitcoin
```

#### Install MariaDB

```console
root@debnode:~# apt install -y mariadb-server mariadb-client
```

##### Secure the Database

```console
root@debnode:~# mariadb-secure-installation
```

For this new install, press Enter for the current root password.  For this installation you will then receive the message that root is already protected, so enter 'n' for switch to unix socket authentication.

Enter Y to change the root password.

In a separate ssh session logged in as mempool, generate a random password:

```console
mempool@debnode:~$ openssl rand -base64 36
```

Copy the resulting password to the clipboard and record it along with your other stored credentials that you began with at the start of this document.

Back in the root terminal, answer 'Y' to change the root password and paste the generated password from the clipboard.

For the remaining questions, press enter to accept the default for each one through to completion.

##### Create the Database

Run the MariaDB cli:

```console
root@debnode:~# mariadb
```

```console
MariaDB [(none)]> CREATE DATABASE mempool;
# expected output:
Query OK, 1 row affected (0.000 sec)
```

As per the MariaDB root user password, in the separate ssh session logged in as mempool, generate a random password for mempool_usr:

```console
mempool@debnode:~$ openssl rand -base64 36
```

Copy the generated password to the clipboard and store it along with the other credentials created at the beginning of this document.

```console
MariaDB [(none)]> CREATE DATABASE mempool;
GRANT ALL PRIVILEGES ON mempool.* TO 'mempool_usr'@'localhost' IDENTIFIED BY '\<paste mempool_usr generated password here\>';
# expected output:
Query OK, 1 row affected (0.000 sec)
```

Press CTRL-D to exit the MariaDB cli.

#### Clone the Github Repository and Install

From [https://github.com/mempool/mempool](https://github.com/mempool/mempool) click on the Code dropdown and copy the .git address to the clipboard.  Take note of the latest release version, at the time of writing this is v3.0.0 and will be used for illustration purposes moving forward.

```console
# use the .git address you copied to the clipboard:
mempool@debnode:~$ git clone https://github.com/mempool/mempool.git
mempool@debnode:~$ cd mempool
# change the version number you identified as the latest release above:
mempool@debnode:~/mempool$ git checkout v3.0.0
```

##### Signature Verification

###### Verification Prior to Key Import

```console
mempool@debnode:~/mempool$ git verify v3.0.0
# expected output should be similar to the following, in particular the RSA key:
gpg: directory '/home/mempool/.gnupg' created
gpg: keybox '/home/mempool/.gnupg/pubring.kbx' created
gpg: Signature made Sat 24 Aug 2024 20:07:33 AEST
gpg:                using RSA key 913C5FF1F579B66CA10378DBA394E332255A6173
gpg: Can't check signature: No public key
```

###### Import the Key and Verify

In the contributors section of the mempool github page, locate user 'wiz' who is the project maintainer and click their profile.  Click on their pinned PGP Key.  Click the RAW button on the resulting page to get to the raw PGP Key file.  Copy the URL to the clipboard.

Import the key:

```console
# use the .git address you copied to the clipboard:
mempool@debnode:~/mempool$ curl \<paste raw PGP Key URL here\> | gpg --import
# expected output should resemble the following:
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  4608  100  4608    0     0   8914      0 --:--:-- --:--:-- --:--:--  8912
gpg: /home/mempool/.gnupg/trustdb.gpg: trustdb created
gpg: key A394E332255A6173: public key "J. Maurice (wiz) <j@wiz.biz>" imported
gpg: Total number processed: 1
gpg:               imported: 1
```

Run the verification again:

```console
mempool@debnode:~/mempool$ git verify v3.0.0
# expected output should be similar to the following, in particular the RSA key:
gpg: Signature made Sat 24 Aug 2024 20:07:33 AEST
gpg:                using RSA key 913C5FF1F579B66CA10378DBA394E332255A6173
gpg: Good signature from "J. Maurice (wiz) <j@wiz.biz>" [unknown]
gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
Primary key fingerprint: 913C 5FF1 F579 B66C A103  78DB A394 E332 255A 6173
```

This time we should see 'Good signature' in the verification output.

##### Install the Backend

###### Update rustc

For this install, as a result of the previous installations, we likely ended up with an old version of rustc which breaks the npm installation down further.  Before resorting to these steps, attempt the npm install under the Install Backend heading below.  If an error indicates that we can't build regex because of the rustc version requirement, then proceed to follow these steps.

```console
root@debnode:~# apt remove rustc
root@debnode:~# curl --proto '=https' --tlsv1.3 https://sh.rustup.rs -sSf | sh
# press Enter to accept the default installation method

# add .cargo to the path
root@debnode:~# source "$HOME/.cargo/env"

# copy the install to the mempool user
root@debnode:~# cp -r .cargo /home/mempool
root@debnode:~# cp .profile /home/mempool
```

Now, in the mempool ssh instance, run rustup to complete the install:

```console
# first, add it to the mempool user's path
mempool@debnode:~/mempool$ source "$HOME/.cargo/env"
mempool@debnode:~/mempool$ rustup default stable
mempool@debnode:~/mempool$ rustc --version

# expected output should resemble the following (with the latest stable version):
rustc 1.80.1 (3f5fd8dd4 2024-08-06)
```

###### Install Backend

```console
mempool@debnode:~/mempool$ cd backend
mempool@debnode:~/mempool/backend$ npm install
mempool@debnode:~/mempool/backend$ npm run build
```

Symbolically link the .bitcoin directory:

```console
mempool@debnode:~$ ln -s /home/bitcoin/.bitcoin ~/.bitcoin
```

Now create the config:

```console
mempool@debnode:~/mempool/backend$ nano mempool-config.json
```

We will use the sample configuration provided by 402 Payment Required:

```console
{
  "MEMPOOL": {
    "NETWORK": "mainnet",
    "BACKEND": "electrum",
    "HTTP_PORT": 8999,
    "SPAWN_CLUSTER_PROCS": 0,
    "API_URL_PREFIX": "/api/v1/",
    "POLL_RATE_MS": 2000,
    "CACHE_DIR": "./cache",
    "CLEAR_PROTECTION_MINUTES": 20,
    "RECOMMENDED_FEE_PERCENTILE": 50,
    "BLOCK_WEIGHT_UNITS": 4000000,
    "INITIAL_BLOCKS_AMOUNT": 8,
    "MEMPOOL_BLOCKS_AMOUNT": 8,
    "PRICE_FEED_UPDATE_INTERVAL": 3600,
    "USE_SECOND_NODE_FOR_MINFEE": false,
    "EXTERNAL_ASSETS": []
  },
  "CORE_RPC": {
    "HOST": "127.0.0.1",
    "PORT": 8332,
    "COOKIE": true,
    "COOKIE_PATH": "/home/mempool/.bitcoin/.cookie"
  },
  "ELECTRUM": {
    "HOST": "127.0.0.1",
    "PORT": 50002,
    "TLS_ENABLED": true
  },
  "DATABASE": {
    "ENABLED": true,
    "HOST": "127.0.0.1",
    "PORT": 3306,
    "USERNAME": "mempool_usr",
    "PASSWORD": "\<use the password you generated for MariaDB mempool_usr earlier\>",
    "DATABASE": "mempool"
  },
  "SOCKS5PROXY": {
    "ENABLED": true,
    "USE_ONION": true,
    "HOST": "127.0.0.1",
    "PORT": 9050
  },
  "PRICE_DATA_SERVER": {
    "TOR_URL": "http://wizpriceje6q5tdrxkyiazsgu7irquiqjy2dptezqhrtu7l2qelqktid.onion/getAllMarketPrices"
  }
}
```

Make the config only accessible to the mempool user:

```console
mempool@debnode:~/mempool/backend$ chmod 600 mempool-config.json
```

###### Install Frontend

```console
mempool@debnode:~/mempool/backend$ cd ~/mempool/frontend
mempool@debnode:~/mempool/frontend$ npm install
mempool@debnode:~/mempool/frontend$ npm run build
```

If this fails with Error: getaddrinfo EAI_AGAIN, try running npm run build again.  You may have to attempt this at a later time if it persists.

###### Configure nginx Web Server

```console
# copy the built mempool frontend to the nginx web root directory
root@debnode:~# cp -r /home/mempool/mempool/frontend/dist/mempool /var/www/mempool
```

Change the ownership of that directory to the nginx www-data user:

```console
root@debnode:~# chown -R www-data:www-data /var/www/mempool/
```

Write the nginx configuration for sites available:

```console
root@debnode:~# nano /etc/nginx/sites-available/mempool-ssl.conf

# use the '402 Payment Required' sample configuration:

        proxy_read_timeout 300;
        proxy_connect_timeout 300;
        proxy_send_timeout 300;
  
        map $http_accept_language $header_lang {
                default en-US;
                ~*^en-US en-US;
                ~*^en en-US;
                ~*^ar ar;
                ~*^ca ca;
                ~*^cs cs;
                ~*^de de;
                ~*^es es;
                ~*^fa fa;
                ~*^fr fr;
                ~*^ko ko;
                ~*^it it;
                ~*^he he;
                ~*^ka ka;
                ~*^hu hu;
                ~*^mk mk;
                ~*^nl nl;
                ~*^ja ja;
                ~*^nb nb;
                ~*^pl pl;
                ~*^pt pt;
                ~*^ro ro;
                ~*^ru ru;
                ~*^sl sl;
                ~*^fi fi;
                ~*^sv sv;
                ~*^th th;
                ~*^tr tr;
                ~*^uk uk;
                ~*^vi vi;
                ~*^zh zh;
                ~*^hi hi;
        }
  
        map $cookie_lang $lang {
                default $header_lang;
                ~*^en-US en-US;
                ~*^en en-US;
                ~*^ar ar;
                ~*^ca ca;
                ~*^cs cs;
                ~*^de de;
                ~*^es es;
                ~*^fa fa;
                ~*^fr fr;
                ~*^ko ko;
                ~*^it it;
                ~*^he he;
                ~*^ka ka;
                ~*^hu hu;
                ~*^mk mk;
                ~*^nl nl;
                ~*^ja ja;
                ~*^nb nb;
                ~*^pl pl;
                ~*^pt pt;
                ~*^ro ro;
                ~*^ru ru;
                ~*^sl sl;
                ~*^fi fi;
                ~*^sv sv;
                ~*^th th;
                ~*^tr tr;
                ~*^uk uk;
                ~*^vi vi;
                ~*^zh zh;
                ~*^hi hi;
        }
  
server {
    listen 4081 ssl;
    listen [::]:4081 ssl;
    server_name _;
    ssl_certificate /etc/ssl/certs/nginx.crt;
    ssl_certificate_key /etc/ssl/private/nginx.key;
    ssl_session_timeout 4h;
    ssl_protocols TLSv1.3;
    ssl_prefer_server_ciphers on;
  
    include /etc/nginx/snippets/nginx-mempool.conf;
}

# save and exit the config
```

Copy the snippets configuration file:

```console
root@debnode:~# cp /home/mempool/mempool/nginx-mempool.conf /etc/nginx/snippets
```

Create a symbolic link to that file in the sites-enabled directory:

```console
root@debnode:~# ln -s /etc/nginx/sites-available/mempool-ssl.conf /etc/nginx/sites-enabled
```

Edit the nginx configuration and add a http section:

```console
root@debnode:~# nano /etc/nginx/nginx.conf

# add this http section after the events section:

http {
        sendfile on;
        tcp_nopush on;
        tcp_nodelay on;
        keepalive_timeout 65;
        types_hash_max_size 2048;
        server_tokens off;
        include /etc/nginx/mime.types;
        default_type application/octet-stream;
        ssl_protocols TLSv1.3;
        ssl_prefer_server_ciphers on;
        access_log /var/log/nginx/access.log;
        error_log /var/log/nginx/error.log;
        gzip on;
        include /etc/nginx/conf.d/*.conf;
        include /etc/nginx/sites-enabled/*;
}

# save and exit the file

# test the configuration:
root@debnode:~# nginx -t

# this is the output we are interested in:
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful

# restart the nginx service:
root@debnode:~# systemctl restart nginx.service
root@debnode:~# systemctl status nginx.service
```

###### Create the Mempool Service

```console
root@debnode:~# nano /etc/systemd/system/mempool.service

# use the '402 Payment Required' example configuration:

[Unit]
Description=mempool
After=bitcoind.service

[Service]
WorkingDirectory=/home/mempool/mempool/backend
ExecStart=/usr/bin/node --max-old-space-size=2048 dist/index.js
User=mempool

Restart=on-failure
RestartSec=600

PrivateTmp=true
ProtectSystem=full
NoNewPrivileges=true
PrivateDevices=true

[Install]
WantedBy=multi-user.target

# save and exit the file

# enable and start the service
root@debnode:~# systemctl enable --now mempool.service
root@debnode:~# systemctl status mempool.service

# allow connections from the local network to port 4081 that we configured via nginx
root@debnode:~# # use your node subnet ip 1st 3 digit sets:
root@debnode:~# ufw allow from \<ip1.ip2.ip3.0\>/24 to any port 4081 comment 'Allow MEMPOOL from local network'
```

Now test mempool explorer access from a browser on the same network, enter this address in the browser:

https://\<node ip\>:4081

The mempool explorer should now be loaded into the browser and working.

#### Updating

Follow these steps for updating Mempool Explorer, open two ssh sessions, one logged in as root, the other as user mempool:

```console
# stop the service
root@debnode:~# systemctl stop mempool.service
root@debnode:~# systemctl stop nginx.service

# retrieve the latest mempool release
mempool@debnode:~$ cd ~/mempool

# revert the package-lock.json file which may be modified during build
mempool@debnode:~/mempool$ git restore backend/package-lock.json

mempool@debnode:~/mempool$ git checkout master
mempool@debnode:~/mempool$ git pull origin master
mempool@debnode:~/mempool$ git checkout tags/v<latest release version>

# build the backend
mempool@debnode:~/mempool$ cd backend
mempool@debnode:~/mempool/backend$ npm install
mempool@debnode:~/mempool/backend$ npm audit

# the audit may highlight packages with vulnerabilities
# some of those will have a recommended action of npm audit fix, and others may recommend
# adding the --force switch.
# packages reporting breaking changes should be left as-is, although you should be
# aware of remaining vulnerabilities.
# run the audit fix first:
mempool@debnode:~/mempool/backend$ npm audit fix

# npm should now report any remaining vulnerabilities.  If there are any listed with a
# recommended action of using the --force switch, and there are not breaking changes,
# then you can evaluate whether the package needs updating, and whether it will cause
# any adverse effects to the mempool installation.
# if you choose to update individual packages, then use the following methodology:
# find the currently installed package version
mempool@debnode:~/mempool/backend$ grep <package-name> package.json
mempool@debnode:~/mempool/backend$ npm install <package-name>@<package-version>

# repeat that for each of the identified packages
# if issues arise later, then the noted package versions can be reinstalled with npm install

# complete building the backend
mempool@debnode:~/mempool/backend$ npm run build

# build the frontend
mempool@debnode:~/mempool/backend$ cd ~/mempool/frontend
mempool@debnode:~/mempool/frontend$ npm install

# repeat the steps above for the backend npm install, the same procedure must be followed for the frontend

# complete building the frontend
mempool@debnode:~/mempool/frontend$ npm run build

# as the root user copy the built mempool frontend to the nginx web root directory
root@debnode:~# cp -r /home/mempool/mempool/frontend/dist/mempool/* /var/www/mempool

Change the ownership of that directory to the nginx www-data user:

root@debnode:~# chown -R www-data:www-data /var/www/mempool/

# start the services
root@debnode:~# systemctl start mempool.service
root@debnode:~# systemctl start nginx.service
```

## Find Your Electrum Server TOR Address

Your TOR address can be used later to access services on your node remotely.

```console
root@debnode:~# cat /var/lib/tor/electrs/hostname
# output should resemble the following:
<tor address>.onion
```



# Clients - WSL 2 and Debian WSL v2 with WSLg

While the focus is on Debian 12, we can also extend this to WSL V2 on Windows 10 or Windows 11.  With Debian on WSL 2 or a standalone Debian install the installation steps can remain consistent as well as the experience.  WSLg is Microsoft's Linux GUI integration with WSL which allows these applications to run like any Windows program with some copy/paste support across the system.  Although some software is natively available on Windows, Linux generally has better support and security in terms of bitcoin, and the documentation is simplified back to a single operating system.  To maintain security, the best practise is to sign on-chain transactions on a completely offline device rather than attempting to secure a connected device.


## Setting up Debian on Windows

In the Windows Store, install Debian:

![](https://raw.githubusercontent.com/ascii-human/bitcoin/main/docs/images/debian12_btc_node/store_debian_search.png "Windows Store Debian Install")

If you have not used WSL previously you will get an error which simply indicates you need to press a key to continue installing WSL:

![](https://raw.githubusercontent.com/ascii-human/bitcoin/main/docs/images/debian12_btc_node/wsl_not_installed.png "WSL Not Installed")

After that there is a requirement to reboot before continuing.

Run the Debian application from your Start menu and let it complete the install.  Now you need to complete the username and password for your Debian Linux install:

![](https://raw.githubusercontent.com/ascii-human/bitcoin/main/docs/images/debian12_btc_node/wsl_not_installed.png "WSL Not Installed")

For terminal commands for this documentation, we will use user <code>@debuser</code>

You can verify you are running Debian on WSL 2 via an elevated command prompt:

![](https://raw.githubusercontent.com/ascii-human/bitcoin/main/docs/images/debian12_btc_node/WSL-Update.png "WSL Update and Status")

## Install Nautilus

All being well, in your Debian WSL terminal you can install Nautilus file explorer to test that WSLg integration is working as expected:

```console
# update and upgrade before we start
debuser@debianwsl:~$ sudo apt update
debuser@debianwsl:~$ sudo apt upgrade

# install Nautilus
debuser@debianwsl:~$ sudo apt install -y nautilus
```

After some time installation will complete.  Now, with the WSL integration in Windows there will be a new application called Files (Debian):

![](https://raw.githubusercontent.com/ascii-human/bitcoin/main/docs/images/debian12_btc_node/files_debian.png "Files (Debian)")

When you run it, it will run within Debian WSL 2 as a GUI application in Windows with copy/paste capability with the system.

![](https://raw.githubusercontent.com/ascii-human/bitcoin/main/docs/images/debian12_btc_node/nautilus.png "Nautilus")

## Install Electrum Bitcoin Wallet

We will follow the installation guidelines and download files from electrum.org as advised to ensure the integrity of the files:

[https://electrum.org/#download](https://electrum.org/#download)

```console
# install usbutils to assist connecting the hardware wallet
debuser@debianwsl:~$ sudo apt install -y usbutils
```

Now if you have a USB hardware device, we will share this to WSL from Windows:

Elevated Windows Console:
```console
C:\Windows\System32>winget install --interactive --exact dorssel.usbipd-win
C:\Windows\System32>usbipd list
# note the BUSID of the hardware device.

C:\Windows\System32>usbipd bind --busid <your device bus id>

# attach the device to the running WSL instance
C:\Windows\System32>usbipd attach --wsl --busid <your device bus id>

# output should resemble the following:

  usbipd: info: Using WSL distribution 'Debian' to attach; the device will be available in all WSL 2 distributions.
  usbipd: info: Loading vhci_hcd module.
  usbipd: info: Detected networking mode 'nat'.
  usbipd: info: Using IP address <ip> to reach the host.
```




On the debian terminal:
```console
# install usbutils to assist connecting the hardware wallet
debuser@debianwsl:~$ sudo apt install -y usbutils

# list the usb devices
debuser@debianwsl:~$ lsusb

# you should see your hardware device listed

# install our installation helpers
debuser@debianwsl:~$ sudo apt install -y git pipx
debuser@debianwsl:~$ pipx install poetry
```

### Allow Connection to Core from LAN
Wallets such as sparrow require access to core RPC via port 8332:

```console
root@debnode:~# # use your node subnet ip 1st 3 digit sets:
root@debnode:~$ ufw allow from <ip1.ip2.ip3.0>/24 to any port 8332 comment 'Allow to connect to Core from LAN'
```



### Trezor
```console
debuser@debianwsl:~$ wget https://data.trezor.io/udev/51-trezor.rules
debuser@debianwsl:~$ sudo cp 51-trezor.rules /etc/udev/rules.d/
debuser@debianwsl:~$ sudo udevadm control --reload-rules
debuser@debianwsl:~$ sudo udevadm trigger
debuser@debianwsl:~$ sudo adduser $USER plugdev
```




### Ledger
```console
debuser@debianwsl:~$ wget -q -O - https://raw.githubusercontent.com/LedgerHQ/udev-rules/master/add_udev_rules.sh | sudo bash
```

```console
# ensure ./local/bin is in the PATH environment variable, automatically add it if it is not
debuser@debianwsl:~$ pipx ensurepath
# close and re-open the terminal to make the path active

debuser@debianwsl:~$ git clone https://github.com/trezor/trezor-firmware
debuser@debianwsl:~$ cd trezor-firmware

# populate the submodule
debuser@debianwsl:~/trezor-firmware$ git submodule update --init --recursive

# install the trezor libraries
debuser@debianwsl:~/trezor-firmware$ poetry install

debuser@debianwsl:~/trezor-firmware$ cd ~
```



### Electrum

``` console
# create an electrum virtual environment
debuser@debianwsl:~$ python3 -m venv --system-site-packages ~/electrum-venv

# use this to activate the virtual environment first before running electrum in the future
debuser@debianwsl:~$ source ~/electrum-venv/bin/activate

# look on electrum.org for the latest version
(electrum-venv) debuser@debianwsl:~$ wget https://download.electrum.org/4.6.0/Electrum-x.x.x.tar.gz
(electrum-venv) debuser@debianwsl:~$ wget https://download.electrum.org/4.6.0/Electrum-4.6.0.tar.gz.asc
(electrum-venv) debuser@debianwsl:~$ wget https://raw.githubusercontent.com/spesmilo/electrum/master/pubkeys/ThomasV.asc && gpg --import ThomasV.asc)
(electrum-venv) debuser@debianwsl:~$ gpg --verify Electrum-4.6.0.tar.gz.asc Electrum-4.6.0.tar.gz

# now have a look at the fingerprint for Thomas Voegtlin and ensure it matches his published fingerprint here, pausing at the given timestamp:
# https://youtu.be/hjYCXOyDy7Y?t=11

# install dependencies
(electrum-venv) debuser@debianwsl:~$ sudo apt install -y libsecp256k1-dev build-essential autoconf automake libtool python3-cryptography python3-pyqt6

# install electrum
(electrum-venv) debuser@debianwsl:~$ pip install Electrum-4.6.0.tar.gz

# extract so we can install the requirements
(electrum-venv) debuser@debianwsl:~$ tar -xvf Electrum-4.6.0.tar.gz

# install requirements
(electrum-venv) debuser@debianwsl:~$ cd Electrum-4.6.0
# general dependencies
(electrum-venv) debuser@debianwsl:~/Electrum-4.6.0$ pip install -r contrib/requirements/requirements.txt
# hardware dependencies (install libraries for various hardware wallets)
(electrum-venv) debuser@debianwsl:~/Electrum-4.6.0$ pip install -r contrib/requirements/requirements-hw.txt
(electrum-venv) debuser@debianwsl:~/Electrum-4.6.0$ cd ~
(electrum-venv) debuser@debianwsl:~$ pip install Electrum-4.6.0.tar.gz

# now finally run electrum
# remember to run 'source ~/electrum-venv/bin/activate' before running electrum from the terminal in future
(electrum-venv) debuser@debianwsl:~$ electrum

# the electrum GUI is now running from the virtual environment as a GUI application on Windows
```
