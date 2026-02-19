# DEEP IN SYSTEM

This will serve as a guide with commands and comments (as much as possible).

### 1rst Step : Dowwload VirtiualBox (for linux - ubuntu 22.04)

Website : https://www.virtualbox.org/wiki/Linux_Downloads

sudo apt install ./virtualbox-7.2_7.2.4-170995~Ubuntu~jammy_amd64.deb

si marche pas :

chmod 644 ~/Téléchargements/virtualbox-7.2_7.2.4-170995~Ubuntu~jammy_amd64.deb

check version :
VBoxManage --version
ex d'affichage : 7.2.4r170995

lancer virtual box avec :
virtualbox

Une page Oracle Virtual Box s'affiche !

Avant d'ajouter une vm, il faut la version ubuntu server LTS (la dernière pour le projet) :
le site : https://ubuntu.com/download/server

Après faut téléchargé et attendre ...

METTRE CAPTURES ECRANS SET UP EN DIFF ETAPE

Une fois installation terminée : cliquer sur "Reboot now"

Fenêtre avec terminal : faut se log dessus et une fois cela fait, c'est bon.

---

### 2nd Step : Set up the IP address

Pour configurer une adresse IP, il va falloir créer un fichier de configuration yaml et l'assigner directement.

Pour ce faire, les étapes à suivre sont :

1. Vérifier l'adresse IP existante

```
    ip addr
```

Il faut regarder attentivement à l'endroit où est inscrit enp0s3 : ladresse IP actuelle est là. Dans mon cas c'était **10.0.2.15/24**
.

2. Éditer la configuation Netplan

Netplan est un outil de configuration

```
sudo nano /etc/netplan/00-installer-config.yaml
```

S'il y a un **problème de permission**, il faut faire :

```
sudo chmod 600 /etc/netplan/00-installer-config.yaml
sudo chown root:root /etc/netplan/00-installer-config.yaml
```

À partir de là, il faut écrire la configuration à la main (ctrl C - ctr V ne marche pas) :

```
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: no
      addresses:
        - <nouvelle_adresse>
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
```

Puis faire :

```
sudo netplan generate
```

(Si pas d'erreurs, cela veut dire que cela a été appliqué)

Il ne reste plus qu'à appliquer :

```
sudo netplan apply
```

3. Re-vérifier l'adresse IP (étape 1)

```
    ip addr
```

L'adresse a changé !

4. Tester

On peut vérifier cela avec un exemple simple :

```
ping -c 5 google.com
```

Le but : essayer d'avoir un retour du site sur 5 essais.

---

### 3rd Step : User cretation

Il va falloir créer des nouveaux utilisateurs avec les droits "**sudo**" avant de s'attaquer à tout ce qui s'approche du ssh, des ports et du rooting.

Beaucoup de lignes et beaucoup de commandes ... (A actualiser)


### 4th Step : Set up Firewall

``` 
sudo ufw default deny incoming
sudo ufw default allow outgoing

sudo ufw allow 2222/tcp
sudo ufw allow 80/tcp
sudo ufw allow 21/tcp

sudo ufw enable
sudo ufw status verbose
```

🎯 Audit justification :

    2222 → administration distante sécurisée

    80 → site WordPress

    21 → FTP restreint



### 5th Step : Configure nami user

ACL : Access Control Limit

Once user **nami** correctly configured, we have to test if it works : 
-  sudo setfacl -m u:nami:rx /backup
- If the user nami is presnet, try to connect to the server from the host pc


Installation of ftp : ```sudo apt install ftp```on the host pc.


### 6th Step : Install MySQL server

Before doing this, some points have to be checked

1. Check the Firewall(mandatory)

```
sudo ufw status verbose
```

Only ports needed, otherwise they have to be removed : 
- 2222 : SSH
- 21 : FTP
- 30000 : FTP passive
- 80 : HTTP (later for WordPress)

**WARNING** : the port 3306 should not be open, it is the default port to access to MySQL.

2. Check that MySQL is not already installed

```
mysql --version
```

If not found, it's good we'll install it later.


3. Check that the server isn't listening to port 3306

```
sudo ss -tlnp | grep 3306
```

Wanted result : **nothing**.


4. Check working without root

```
whoaim
```

Wanted result : **<you_hostname>** or **luffy**
It has to be sudo user.


5. Check local IP

```
hostname -I
```

Wanted result : **<ip_address>**.


6. Install MySQL

If everything is correct, then we can install MySQL server :

```
sudo apt update
```

```
sudo apt install mysql-server
```

**WARNING** : Errors in the installaion ! 

The reason : the network is set on Host Private Only annd it should be set on NAT !

Without NAT, no access to internet which is needed to install MySQL Server.

So in the configuration of VirtualBox, the network has to be NAT.
Once done, restart de vm and try again.

Problem with 21 port in host port (configuration of the vm) so change it to 2121 because otherwise you will not be able to connect with ftp.


7. Check if it has been installed 

```
sudo systemctl status mysql
```

You must see : 

```Active: active (running)```

8. Test MySQL connection 

```
sudo mysql
```

You should have : 

```mysql>```

If yes : it is correctly installed !


### 7th step : Check MySQL Server and configuration

1. Open mysqld.cnf file to check the bind-address

```
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

You must see something like this : **```bind-address = 127.0.0.1```**

2. Check the root account

```
sudo mysql
```

```
SELECT user, host FROM mysql.user WHERE user='root';
```

Result expected : 

``` root | localhost ```

### 8th step : Create WordPress database

What a figth to get it. It works when I launch http://127.0.0.1:8080 .
We had to change in the configuration of VirtualBox the host port because it wasn't working.

LAST BIG PART TO TREAT : Backup part


### 9th Step : Export the VM

You have to shutdown the VM and then :
- 1. Click on the VM (select it)
- 2. Go to files
- 3. Click on "Export a virtual device"
- 4. Change the format settings and appliance settings if needed
- 5. Click on "Finish"

Then check if you have a **.ova** file.

### 10th Step : Generate the SHA1 

To do :
```
sha1sum <file_name>.ova > <file_name>.sha1
```

Check if it has been created : 
```
cat DeepInSystem.sha1 | cat -e
```

Expected result : 

```
a1b2c3d4e5f6...255bfef9560... deep-.ova$
```

For the audit : 1 dynamic route for ipv6. It's norma, due to auto-config. IPv6(SLAAC)
IPv4 address is static.

**IMPORTANT** : problem with connection with ssh ! 
- I couldn't login with ssh access without using the password.
- My ssh key in the vm was wrong, I forget to add ssh-ed.. at the beginning and luffy@server at the end...

The command to edit the **ssh key** in the vm : 
```
sudo nano ~/.ssh/authorized_keys
```

**Now it works !**

Also, it was needed to modify the ```sshd_config``` file for luffy : 
```
 Port 2222
 PermitRootLogin no
 PubkeyAuthentication yes
```
