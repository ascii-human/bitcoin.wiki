# Bitcoin Node


## PC - Debian 12

This tutorial focuses on an intel PC install using a separate drive for the bitcoin blockchain which can simplify moving it to a new node build later.  For the purpose of the tutorial and for clarity, we will name this headless node <code>debnode</code>.

### Source

This tutorial has been heavily referenced for the installation procedure, it is well produced, however is fast-paced and videos are never easy to reference.  I have also translated the procedure to Debian 12 which could be confounding for newer users without some clarity.

[Bitcoin & Lightning Server](https://www.youtube.com/watch?v=_Hrnls92TxQ)

Thank you to the creator(s) of that video '402 Payment Required'.


### Users

Before you start, nominate usernames and their associated passwords.

&lt;user><br>
&lt;password>

_root_ (always use <code>su -</code> to go into root):</em><br>
&lt;password>

Lightning Wallet HSM Encryption<br>
&lt;password>


### Media and Installation


#### Media

Obtain the installation media, select amd64 minimal for a _network install_:

[https://www.debian.org/distrib/netinst](https://www.debian.org/distrib/netinst)

Use Balena Etcher to write the image to a USB stick.


#### During the install:



* select graphical install (to make it visually simpler to select options)
* select the onboard wifi for delivery
* choose guided, entire disk
* deselect Debian Desktop Environment, deselect any preselected GUI
* select SSH server


### 


### General Notes on Debian 12


```console
# system power commands

# power off
root@debnode:~$ systemctl poweroff

# reboot
root@debnode:~$ systemctl reboot
```

### General Dependencies


#### Prepare the SSH Working Environment

On the host computer that will be used to remotely operate the node, open two instances of putty and stack them vertically.  In the top one, login as &lt;user>, but switch to su once logged in.  Leave the lower instance, leave it logged in as &lt;user>.  From this point forward, commands will be prefixed referring to the su instance: \




<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image2.png "image_tooltip")
.su -. 


```
su -
<commands>
```


And the user instance:



<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image3.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image3.png "image_tooltip")
.user. 


```
user commands
```



#### Install GPG



<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image4.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image4.png "image_tooltip")
.su -. 


```
apt update
apt install git
apt install gpg
apt install curl
apt install software-properties-common
apt install pthon3
apt install python3-launchpadlib
```



#### 


### Debian Configuration


#### Only allow SSH from the local network



<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image5.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image5.png "image_tooltip")
.su -. 


```
apt install ufw
# use your ip 1st 3 digit sets:
ufw allow from <ip1.ip2.ip3.0/24> to any port ssh comment 'Allow SSH for LAN'
ufw enable
ufw status
```



#### Prevent brute force attack



<p id="gdcalert6" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image6.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert7">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image6.png "image_tooltip")
.su -. 


```
apt install fail2ban
cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
nano /etc/fail2ban/jail.local

#towards the end of the file is an uncommented [sshd] section
[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
backend=systemd

#save and exit

systemctl restart fail2ban

#observe this output for errors:
systemctl status fail2ban
```



#### Disable tunneled clear text passwords

nano /etc/ssh/sshd_config



<p id="gdcalert7" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image7.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert8">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image7.png "image_tooltip")
.su -. 


```
#use ctrl-w to find PasswordAuthentication, uncomment it and change it to no:
PasswordAuthentication no
```





#### Install the TOR daemon



<p id="gdcalert8" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image8.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert9">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image8.png "image_tooltip")
.su -. 


```
# note the output
dpkg -print-architecture

nano /etc/apt/sources.list.d/tor.list
#change <architecture> to the output of print-architecture
deb     [arch=<architecture> signed-by=/usr/share/keyrings/tor-archive-keyring.gpg] https://deb.torproject.org/torproject.org jammy main
deb-src [arch=<architecture> signed-by=/usr/share/keyrings/tor-archive-keyring.gpg] https://deb.torproject.org/torproject.org jammy main

# save and exit

wget -qO- https://deb.torproject.org/torproject.org/A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89.asc | gpg --dearmor | tee /usr/share/keyrings/tor-archive-keyring.gpg >/dev/null

apt update
apt install tor deb.torproject.org-keyring
```



#### Install the I2P daemon



<p id="gdcalert9" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image9.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert10">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image9.png "image_tooltip")
.su -. 


```
apt install python3-launchpadlib
apt-get install apt-transport-https
apt-get update
apt install i2pd
systemctl enable i2pd
```



#### 


#### Install nginx



<p id="gdcalert10" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image10.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert11">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image10.png "image_tooltip")
.su -. 


```
apt install nginx-extras
nano /etc/nginx/nginx.conf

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
# exit and save nginx.conf

openssl req -x509 -newkey rsa:4096 -days 365 -keyout /etc/ssl/private/nginx.key -out /etc/ssl/certs/nginx.crt -nodes -subj "/CN=localhost"

nginx -s reload
service nginx restart

nginx -t
# output should be similar to the following:
  nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
  nginx: configuration file /etc/nginx/nginx.conf test is successful
```



#### 


#### Check TOR



<p id="gdcalert11" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image11.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert12">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image11.png "image_tooltip")
.su -. 


```
systemctl status tor
# output should be similar to the following:
 ● tor.service - Anonymizing overlay network for TCP (multi-instance-master)
     Loaded: loaded (/lib/systemd/system/tor.service; enabled; preset: enabled)
     Active: active (exited) since Sun 2024-03-17 20:43:34 AEST; 3 days ago
   Main PID: 11852 (code=exited, status=0/SUCCESS)
        CPU: 1ms
```



#### Check i2PD



<p id="gdcalert12" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image12.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert13">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image12.png "image_tooltip")
.su -. 


```
systemctl status i2pd.service
# output should be similar to the following:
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

Mar 17 21:18:01 bitcorn systemd[1]: Starting i2pd.service - I2P Router written in C++...
Mar 17 21:18:01 bitcorn systemd[1]: Started i2pd.service - I2P Router written in C++.
lines 1-14/14 (END)
```





#### Check nginx



<p id="gdcalert13" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image13.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert14">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image13.png "image_tooltip")
.su -. 


```
systemctl status nginx.service

# output should be similar to the following:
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

Mar 21 19:09:16 bitcorn systemd[1]: Starting nginx.service - A high performance web server and a reverse proxy server...
Mar 21 19:09:16 bitcorn systemd[1]: Started nginx.service - A high performance web server and a reverse proxy server.
```





#### Add Users



<p id="gdcalert14" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image14.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert15">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image14.png "image_tooltip")
.su -. 


```
adduser -disabled-password -gecos "" bitcoin
adduser -disabled-password -gecos "" electrs
adduser -disabled-password -gecos "" lightning
adduser -disabled-password -gecos "" rtl
```



##### Setup SSH Keys



<p id="gdcalert15" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image15.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert16">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image15.png "image_tooltip")




Save the resulting public key without any extension:



<p id="gdcalert16" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image16.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert17">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image16.png "image_tooltip")


Save the private key after answering ‘Yes’ to whether you want to save it without a passphrase:



<p id="gdcalert17" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image17.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert18">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image17.png "image_tooltip")


In Putty Key Generator, copy the text produced in the Key text field.



<p id="gdcalert18" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image18.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert19">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image18.png "image_tooltip")
.su -. 


```
cd /home/electrs
mkdir .ssh
```




In putty, save a new profile for electrs and select the private key file created earlier:



<p id="gdcalert19" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image19.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert20">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image19.png "image_tooltip")


On the client:



<p id="gdcalert20" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image20.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert21">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image20.png "image_tooltip")
.su -. 


```
cd /home/electrs
mkdir .ssh
cd .ssh
nano authorized_keys
# paste the public key copied from the putty key generator text field
# save and exit the authorized_keys file
```




Set the auto login username:



<p id="gdcalert21" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image21.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert22">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image21.png "image_tooltip")


Done, when you open the connection it will be logged in as user electrs.  Repeat this for the other users **including the &lt;user> and root accounts**.  Later, we will login as those users via public/private keys in order to setup their respective services.




### Install Core

Go to here to find the latest binaries:

[https://bitcoincore.org/bin/](https://bitcoincore.org/bin/)


#### Download, Verify and Install, Assuming Bitcoin v26.0 For Example

Download the matching binary, e.g., for Bitcoin 26.0 installed on an Intel i5 Debian 12 pc, copy the link:

[https://bitcoincore.org/bin/bitcoin-core-26.0/bitcoin-26.0-x86_64-linux-gnu.tar.gz](https://bitcoincore.org/bin/bitcoin-core-26.0/bitcoin-26.0-x86_64-linux-gnu.tar.gz)



<p id="gdcalert22" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image22.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert23">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image22.png "image_tooltip")
.user. 


```
wget https://bitcoincore.org/bin/bitcoin-core-26.0/bitcoin-26.0-x86_64-linux-gnu.tar.gz
wget https://bitcoincore.org/bin/bitcoin-core-26.0/SHA256SUMS
wget https://bitcoincore.org/bin/bitcoin-core-26.0/SHA256SUMS.asc

sha256sum --ignore-missing --check SHA256SUMS
# expected output:
	bitcoin-26.0-x86_64-linux-gnu.tar.gz: OK

git clone https://github.com/bitcoin-core/guix.sigs
gpg --import guix.sigs/builder-keys/*

gpg --verify SHA256SUMS.asc
sha256sum bitcoin-26.0-x86_64-linux-gnu.tar.gz
# expected output:
	23e5ab226d9e01ffaadef5ffabe8868d0db23db952b90b0593652993680bb8ab  	bitcoin-26.0-x86_64-linux-gnu.tar.gz

# take that output and find it in SHA256SUMS
grep 23e5ab226d9e01ffaadef5ffabe8868d0db23db952b90b0593652993680bb8ab SHA256SUMS
# expected output:
	23e5ab226d9e01ffaadef5ffabe8868d0db23db952b90b0593652993680bb8ab
	bitcoin-26.0-x86_64-linux-gnu.tar.gz

tar -xzf bitcoin-26.0-x86_64-linux-gnu.tar.gz
```






<p id="gdcalert23" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image23.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert24">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image23.png "image_tooltip")
.su -.


```
cp /home/<user>/bitcoin-26.0/bin/* /usr/local/bin
```




<p id="gdcalert24" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image24.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert25">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image24.png "image_tooltip")
.user. 


```
rm -r *

ls /usr/local/bin
bitcoind --version
```



### Electrs



<p id="gdcalert25" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image25.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert26">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image25.png "image_tooltip")
.electrs.


```
apt install cargo clang cmake

git clone https://github.com/romanz/electrs.git
curl https://romanzey.de/pgp.txt | gpg --import

cd electrs
git tag | sort -V

git checkout v0.10.4 #or latest version
git verify-tag v0.10.4

cargo build --locked --release
```




<p id="gdcalert26" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image26.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert27">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image26.png "image_tooltip")
.su -.


```
ln -s /home/electrs/electrs/target/release/electrs /usr/local/bin/electrs

apt install -y autoconf automake build-essential git libtool libgmp-dev libsqlite3-dev python3 python3-pip net-tools zlib1g-dev libsodium-dev gettext python3-venv
```



### 


### Lightning



<p id="gdcalert27" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image27.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert28">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image27.png "image_tooltip")
.lightning.


```
pip3 install --upgrade pip --break-system-packages

curl -sSL https://install.python-poetry.org | python3 -

git clone https://github.com/ElementsProject/lightning.git

curl https://raw.githubusercontent.com/ElementsProject/lightning/master/contrib/keys/rustyrussell.txt | gpg --import

cd lightning

git tag | sort -V
git checkout v24.02.1 # replace with latest version

git verify-tag v24.02.1
gpg --receive-keys <RSA key from previous command>

curl -sSL https://install.python-poetry.org | python3 -
. .profile
poetry -version

poetry install
./configure
poetry run make
```




<p id="gdcalert28" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image28.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert29">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image28.png "image_tooltip")
.su -.


```
ln -s /home/lightning/lightning/lightningd/lightningd /usr/local/bin/lightningd
ln -s /home/lightning/lightning/cli/lightning-cli /usr/local/bin/lightning-cli
ln -s /home/lightning/lightning/tools/hsmtool /usr/local/bin/hsmtools

curl -sL https://deb.nodesource.com/setup_18.x | bash -
apt install nodejs
```






<p id="gdcalert29" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image29.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert30">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image29.png "image_tooltip")
.user. 


```
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH="$HOME/.pm-global/bin:$PATH"
```


Re-open the putty lightning session.



<p id="gdcalert30" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image30.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert31">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image30.png "image_tooltip")
.lightning.


```
git clone https://github.com/Ride-The-Lightning/c-lightning-REST.git
curl https://keybase.io/suheb/pgp_keys.asc | gpg --import
cd c-lightning-REST/

git tag | sort -V

# substitute with latest version
git checkout v0.10.7
git verify-tag v0.10.7

npm install
```




<p id="gdcalert31" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image31.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert32">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image31.png "image_tooltip")
.lightning.


```
git clone https://github.com/Ride-The-Lightning/RTL.git
curl https://keybase.io/suheb/pgp_keys.asc | gpg --import

cd RTL
git tag | sort -V

# substitute with latest version
git checkout v0.15.0
git verify-tag v0.15.0

npm install --only-prod --legacy-peer-deps
```






<p id="gdcalert32" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image32.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert33">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image32.png "image_tooltip")
.user. 


```
ls -l /usr/local/bin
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


### Services


#### Allow the bitcoin user to access tor



<p id="gdcalert33" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image33.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert34">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image33.png "image_tooltip")
.su -.


```
nano /etc/tor/torrc

# add the following lines to the end of torrc:
ControlPort 9051
CookieAuthentication 1
CookieAuthFileGroupReadable 1

# save and exit torrc

adduser bitcoin debian-tor
systemctl restart tor@default

# using a separate drive for the blockchain
fdisk -l
# in this case our blockchain drive is listed as /dev/sda1
# for consistency with documentation, place the blockchain in
# /home/bitcoin/.bitcoin
mkdir /home/bitcoin/.bitcoin
mount /dev/sda1 /home/bitcoin/.bitcoin

chown -R bitcoin:bitcoin /home/bitcoin/.bitcoin
```





#### Setup RPC Authentication



<p id="gdcalert34" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image34.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert35">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image34.png "image_tooltip")
.bitcoin. 


```
# restrict access to the bitcoin group
chmod 750 .bitcoin/
cd .bitcoin

wget https://raw.githubusercontent.com/bitcoin/bitcoin/master/share/rpcauth/rpcauth.py

python3 rpcauth.py bitcoin
# copy all the output to the clipboard, including the line 'String to be appended to bitcoin.conf'

nano rpcauth.passwd
# paste the contents of the clipboard
# save and close rpcauth.passwd

rm rpcauth.py

chmod 400 rpcauth.passwd

ls -la
# rpcauth.passwd should now look like:
-r-------- 1 bitcoin bitcoin      153 Mar 24 13:30 rpcauth.passwd
```





#### Setup Bitcoin Config



<p id="gdcalert35" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image35.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert36">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image35.png "image_tooltip")
.bitcoin. 


```
nano bitcoin.conf
# paste the following:
server=1
daemon=1

txindex=1
blockfilterindex=1

dns=0
dnsseed=0

debug=tor
listen=1
onlynet=onion
bind=127.0.0.1
proxy=127.0.0.1:9050

debug=i2p
onlynet=i2p
i2psam=127.0.0.1:7656
i2pacceptincoming=1

# add the rpcauth= line from the rpcauth.py output

# persist .cookie so permissions are retained
startupnotify=chmod g+r /home/bitcoin/.bitcoin/.cookie

addnode=qymtyb3jr5dcdfxrollomfc47m6d26zb6fimch2vquu57ohmnm4bggqd.onion
addnode=ibl4vd3oroohjnqbfifnvzmqe3wx4ndvbt6rwrjlq5dnw5gfrox7diid.onion
addnode=tyj6766rt52lg55vgckovncqixix2ks4hozkmxzao3gs7o34pzogzfad.onion
addnode=3gel4s6h7hvdcedmgcccgn2cf4stiujh3pad74oc2xawq3h6anygfdad.onion
addnode=7whfpvckeujkakxitpl3hupxjwbzvktwlbkcfux3ofkj3ia4tgtggzyd.onion
addnode=fztze67r6sq4eysnyx5oam6i35s4iwg4ffqx57jucrjjgppj4wqx3yid.onion
addnode=lasdk54cwhyzwyykl3giuiqqwfzx7jc3opr7b3ysokvoz3tmrffcldid.onion
addnode=xzoyoujmunmbf53zlruufdkcq7lvm35zf22zqpgfwjt3gl5hexrq.b32.i2p
addnode=dbm4jht7uyxgy5h4kpp4t65dwqjykv5kltitbzuhtjm4ccqnrpha.b32.i2p
addnode=pri25k5fagjnwhceb4io6sl2oio4ssw7juhpt2iebwnkkuuc2ihq.b32.i2p
addnode=liu75cvktv4icbctg72w7nxbk4eibt7wamizfdii4omz7gcke5vq.b32.i2p

# save and exit bitcoin.conf

chmod 640 bitcoin.conf
```





#### Check TOR, I2PD and Bitcoin Status



<p id="gdcalert36" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image36.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert37">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image36.png "image_tooltip")
.bitcoin. 


```
# final check that the services are running as expected
systemctl status tor
systemctl status i2pd
bitcoind
tail -f debug.log
# look for any errors, observe the blockchain sync progress
# stop the tail output after everything looks okay

bitcoin-cli -getinfo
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

bitcoin-cli -netinfo
# output should resemble the following:
    Bitcoin Core client v26.0.0 - server 70016/Satoshi:26.0.0/
            onion     i2p   total   block  manual
    in          0       0       0
    out         8       0       8       0       3
    total       8       0       8

    Local addresses
    <your local address>.onion     	port   8333    score      4
    <your local address>.b32.i2p	port      0    score      4

watch -t bitcoin-cli -getinfo
# wait for completion before proceeding

# set execute permissions so other users can traverse into /home/bitcoin/.bitcoin
chmod g+rx /home/bitcoin
```



#### Create the Bitcoin Service



<p id="gdcalert37" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image37.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert38">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image37.png "image_tooltip")
.su -. 


```
bitcoin-cli stop
sudo nano /etc/systemd/system/bitcoind.service

# paste contents from here:
# bitcoind.service

# save and exit bitcoind.service

systemctl start bitcoind.service
systemctl status bitcoind.service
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

journalctl -fu bitcoind

# you can also verify the service is running as user bitcoin:
systemctl show -pUser,UID bitcoind.service
# add <user> to group bitcoin
adduser <user> bitcoin
```





#### Authorise &lt;user> Permission for RPC Server



<p id="gdcalert38" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image38.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert39">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image38.png "image_tooltip")
.user. 


```
tail /etc/group
# expected output should contain:
	bitcoin:x:1001:<user>
```




<p id="gdcalert39" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image39.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert40">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image39.png "image_tooltip")
.su -. 


```
# allow <user> to read bitcoin.conf
chmod 660 /home/bitcoin/.bitcoin/bitcoin.conf
```




<p id="gdcalert40" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image40.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert41">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image40.png "image_tooltip")
.user. 


```
cd ~
bitcoin-cli -getinfo
# expected output should resemble the following:
error: Could not locate RPC credentials. No authentication cookie could be found, and
RPC password is not set.  See -rpcpassword and -stdinrpcpass.  Configuration file:
(/home/<user>/.bitcoin/bitcoin.conf)

# remove the .bitcoin folder that was created when we ran bitcoind earlier.
rm -rf .bitcoin

# create a symbolic link to the .bitcoin folder
ln -s /home/bitcoin/.bitcoin ./.bitcoin

# show that we can now read .bitcoin/.cookie
bitcoin-cli -getinfo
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





#### Electrum Server


##### Add the electrs User to Group bitcoin



<p id="gdcalert41" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image41.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert42">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image41.png "image_tooltip")
.su -. 


```
adduser electrs bitcoin
```




<p id="gdcalert42" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image42.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert43">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image42.png "image_tooltip")
.user. 


```
id electrs
#output should resemble the following:
    uid=1002(electrs) gid=1002(electrs)
    groups=1002(electrs),100(users),1001(bitcoin)
```



##### Setup electrs Configuration



<p id="gdcalert43" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image43.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert44">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image43.png "image_tooltip")
.electrs. 


```
mkdir .electrs
nano .electrs/electrs.conf

# add the configuration
network = "bitcoin"
daemon_dir = "/home/bitcoin/.bitcoin"
daemon_rpc_addr = "127.0.0.1:8332"
daemon_p2p_addr = "127.0.0.1:8333"

electrum_rpc_addr = "127.0.0.1:50001"
db_dir = "/home/electrs/.electrs/db"
index_lookup_limit = 1000

log_filters = "INFO"
timestamp = true

# save and exit electrs.conf

# assuming we will use the mounted bitcoin data drive which will hold the electrum database in electrumdb
ln -s /home/bitcoin/.bitcoin/electrsdb ./.electrs/db
```





##### Allow the Electrum User to Write to the Symbolically Linked db Directory



<p id="gdcalert44" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image44.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert45">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image44.png "image_tooltip")
.su -. 


```
chown -R :bitcoin /home/bitcoin/.bitcoin/electrsdb
chmod -R 770 /home/bitcoin/.bitcoin/electrsdb
```



##### Run electrs



<p id="gdcalert45" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image45.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert46">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image45.png "image_tooltip")
.electrs. 


```
electrs --conf .electrs/electrs.conf
# wait for indexing to catch up
```



##### Electrum Server Reverse Proxy Configuration for Nginx



<p id="gdcalert46" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image46.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert47">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image46.png "image_tooltip")
.su -. 


```
cd /etc/nginx
mkdir streams-enabled
nano streams-enabled/electrs.conf

# add this to electrs.conf
upstream electrs {
        server 127.0.0.1:50001;
}

server {
        listen 50002 ssl;
        proxy_pass electrs;
}
# save and exit electrs.conf

nginx -t
# output should resemble the following:
    nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
    nginx: configuration file /etc/nginx/nginx.conf test is successful

systemctl restart nginx.service

cd

nano /etc/systemd/system/electrs.service

# copy the content from here
# save and exit electrs.service
```



##### Enable and Start Electrum Server Service



<p id="gdcalert47" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image47.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert48">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image47.png "image_tooltip")
.su -. 


```
systemctl enable electrs.service
systemctl start electrs.service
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




<p id="gdcalert48" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image48.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert49">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image48.png "image_tooltip")
.electrs. 


```
# check the Electrum Server Listening Port
lsof -i -P -n | grep LISTEN
# output should resemble the following
electrs 55477 electrs    3u  IPv4 273261      0t0  TCP 127.0.0.1:4224 (LISTEN)
electrs 55477 electrs    4u  IPv4 273262      0t0  TCP 127.0.0.1:50001 (LISTEN)
ufw allow from 172.16.0.0/24 to any port 50002 comment 'Allow electrs from LAN'
ufw status
Status: active
To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       172.16.0.0/24              # Allow SSH for LAN
50002                      ALLOW       172.16.0.0/24              # Allow electrs from LAN
```



#### Electrum on Windows

Configure Electrum on Windows:



1. Connect your wallet
2. From the Tools menu select Network.  Enter &lt;your node ip>:50003
3. Un-tick Select server automatically
4. Close the network settings

You should now be able to see the details of your wallet


#### 


#### Lightning



<p id="gdcalert49" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image49.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert50">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image49.png "image_tooltip")
.su -. 


```
adduser lightning bitcoin
adduser lightning debian-tor
ln -s /home/bitcoin/.bitcoin/ /home/lightning/.bitcoin
```




<p id="gdcalert50" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image50.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert51">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image50.png "image_tooltip")
.lightning. 


```
mkdir .lightning
nano .lightning/config
# paste the config:
alias=my_alias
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
```




<p id="gdcalert51" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image51.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert52">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image51.png "image_tooltip")
.lightning. 


```
mkdir cln-backup
mkdir -p .lightning/plugins-enabled
mkdir -p .lightning/plugins-available

# run the REST server as a plugin
mv c-lightning-REST/ .lightning/plugins-available/

ln -s /home/lightning/.lightning/plugins-available/c-lightning-REST/clrest.js /home/lightning/.lightning/plugins-enabled/cln-rest.js

lightningd
# output should be a stream of ...+++ ending with 'writing RSA key'

tail -f .lightning/lightning.log

lightning-cli getinfo

# encrypt the wallet
lightning-cli stop
cd .lightning/bitcoin

hsmtools encrypt hsm_secret

cd ..
nano config

# add the following to the end of config:
# wallet
encrypted-hsm
# save and exit config

lightningd
# enter the passphrase used to encrypt hsm_secret

tail -f lightning.log
lightning-cli getinfo

lightning-cli stop
```





##### Run Core Lightning as a Service



<p id="gdcalert52" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image52.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert53">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image52.png "image_tooltip")
.lightning. 


```
cd ~
nano .cln-passwd
# enter the hsm_secret passphrase
# save and exit .cln-passwd

chmod 400 .cln-passwd
```






<p id="gdcalert53" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image53.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert54">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image53.png "image_tooltip")
.su -. 


```
nano /etc/systemd/system/lightningd.service

# paste the contents of lightningd.service from here

# save and exit lightningd.service

# this first phase of setting up the service demonstrates a failure due to no encryption password provided

systemctl enable lightningd.service
systemctl start lightningd.service
systemctl status lightningd.service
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


journalctl -fu lightningd
```






<p id="gdcalert54" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image54.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert55">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image54.png "image_tooltip")
.lightning. 


```
lightning-cli getinfo
```



##### Allow &lt;user> to Access Lightning



<p id="gdcalert55" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image55.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert56">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image55.png "image_tooltip")
.su -. 


```
adduser <user> lightning
ln -s /home/lightning/.lightning /home/<user>/.lightning
```




<p id="gdcalert56" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image56.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert57">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image56.png "image_tooltip")
.user. 

lightning-cli --help
