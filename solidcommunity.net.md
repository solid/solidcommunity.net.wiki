The server was created in December 2021 and was running [NSS (nodesolidserver)](https://github.com/nodesolidserver/nodesolidserver)
On February 16, 2025 IDP and user data have been migrated from NSS to CSSv7 structure. https://github.com/nodesolidserver/NSS2CSS

https://solidcommunity.net is now running with [PIVOT](https://github.com/solid-contrib/pivot).
This is a flavour of [CSS](https://github.com/communitysolidserver/communitysolidserver)
- run on filesystem
- using [SolidOS](https://github.com/solidos/mashlib) databrowser
- subdomain accounts
- and some user friendliness

This is an experimental server with no garantie as from inception in 2021.

## HowTo

- if pod returns 400 trying to login to https://solidcommunity.net, this is usually a browser issue. (incorrect login/logout, corrupted browser authentification, ...) 
  You could try to clear all local browser server data
  - first try login in private mode. If it works:
  - clear all server browser data

- if pod login error/seems invalid : this is usually a network or certificates issue. It may also be a clock sync issue.
  - DNS Resolving issue after server restart. Soln: to run this command `sudo systemctl restart systemd-resolved.service` 
  - [check certs](#lets-encrypt-certificates-issue18) : `etc/letsencrypt/live`
  - check clock synchronization

- [Pivot implementation summary from git clone](#run-pivot-from-git-clone) : `# cd /home/solid/test-pivot`
  - run new instance of pivot : `pm2 start --pivot ./pivot-subdomain.sh`
  - pm2 logs are located at `# /root/.pm2` pm2 logs are rotated
    `# cat /root/.pm2/logs/pivot-error.log` show all restart of pivot instance
    `# cat /root/.pm2/logs/pivot-out.log` depends on debug level
- if Pivot issue, this may come from 
  - dependencies : `npm ls`
  - running job :
    - `pm2 show pivot`
    - bash script : `cat /home/solid/pivot-test/pivot-subdomain.sh`
    - components loaded :
      - `cat /home/solid/test-pivot/config/prod.json`
      - `cat /home/solid/test-pivot/config-override-solidcommunity.net.json`
- [pm2](#pm2) commands
  - to list pm2 instances : `pm2 ls`
  - to delete pm2 pivot instance : `# pm2 stop pivot` and `pm2 del pivot`
  - to create a new instance : `# pm2 start --name pivot ./pivot-subd.sh`
  - to stop/restart pm2 instances : `# pm2 stop pivot`, `pm2 restart pivot`
  - to list current logs : `# pm2 logs pivot`
- pm2 logs are located at `# /root/.pm2` pm2 logs are rotated
- `cron logs` `/var/log/solid`

## Data structure
- some language definitions
  - a pod is https://podName.domain URL (sudomain configuration) and a pod folder
  - access is with OIDC
  - Container/Resource are mapped to folders/files with ACL Access Control List)
- file structure at `/mnt/volume_lon1_01`
```
solidcommunity.net
  |-- pod folders (podName, each user account has one/many pod folders)
  |-- .internal (used for suffix configuration)
  |-- www (subdomain configuration)
     |-- index.html
     |-- .acl
     |-- .internal
           |-- accounts (accounts and indexes to accounts)
           |-- idp (server cookies and locks)
           |-- setup (server keys and version)
```     
## Server Host
solidcommunity.net is hosted on a paid plan on DigitalOcean (droplet with 8GB RAM and 65GB disk)
There are 2 volumes : 
- /mnt/volume_lon1_01 (100GB) and 75% utilized in May 2024 (50% in June 2021)
- /mnt/volume_lon1_03 (100GB) is used for backup.

solidcommunity.net accounts statistics :

| date | accounts nb. |
|----------|-------|
| 20250216 | 16713 |
| 20260202 | 18419 |

### server host lock-out
If it appears that servers are not at all accessible.
- ping for a solidcommunity.net droplet server restart by solid DigitalOcean administrators
- there is no clear identification of the issue that appeared with ubuntu 20
  Clearing the buffer/cache regularly seems to avoid the pb
```
# echo 3 | tee /proc/sys/vm/drop_caches
```
### various
- Open a new port :
  - Open new port in linux Ubuntu https://www.digitalocean.com/community/tutorials/opening-a-port-on-linux with `ufw`
  - The port must also be open on Digital Ocean console
- Add a newuser with ssh key : `newuser@solidcommunity.net`
  - set the `/home/newuser` directory.  Do not create the password.

    https://www.digitalocean.com/community/questions/setting-up-a-new-user-using-ssh.
  - copy/paste the newuser `ssh public key` in the `/home/newuser/.ssh/authorized_keys`
## Servers administration
### let's encrypt certificates [issue#18](https://github.com/solid/solidcommunity.net/issues/18)
- solidcommunity.net is delivered by gandi
- certificate for solidcommunity.net are created with the gandi plugin.
  - /etc/letsencrypt/renewal/solidcommunity.net.conf
  - /etc/letsencrypt/gandi.ini
- certificate update
  - letsencrypt certs are automatically renewed on this Digital Ocean droplet.
  - A cronjob restart all pm2 instances once a week on monday 1am to update certs on running instances

```
MANUAL
   # certbot renew --dry-run # and after that run : certbot renew
   # pm2 restart all         # both servers (solidcommunity.net and solidcommunity.net:8443)

AUTO
 - `systemd` certs renewal every 2 months
   /lib/systemd/system/certbot.timer
 
 - cron
   # restart on monday every 3 weeks at 1am to eventually update the certs that are renewed with systemd every 2 months
   0 1 * * 6 [[ $(("( $(date +%s) - $(date +%s --date=20220606) ) / 86400 % 21")) -eq  0 ]] && pm2 restart all
```

### nginx 
- redirect http to https [issue#8](https://github.com/solid/solidcommunity.net/issues/8)
- enable http2 [issue#81](https://github.com/solid/solidcommunity.net/issues/81)
- nginx defaults parameter are limiting the unit file size

### email recovery

uses :
- no-reply@solidcommunity.net
- smtp.sengrid.net API key
### node.js
 `nvm`is used to set the node version
 https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-22-04#option-3-installing-node-using-the-node-version-manager

### pm2
node.js instances are managed using [pm2](https://pm2.keymetrics.io/docs/usage/quick-start/)

- upgrade node version needs a pm2 reinstall and update
  
  All pm2 instances are concerned and need to be reinstalled (improvement needed)
```
  # npm install pm2 -g && pm2 update
```
- pm2 commands # pm2 --help
```
  # pm2 ls  to list running pm2 instances
  # pm2 restart pivot after any change in pivot on git or parameters

  # pm2 show pivot to display pivot detail instance
  # pm2 stop pivot to stop pivot instance
  # pm2 del to delete pivot instance from pm2
```
- pm2 logs `# /root/.pm2`

  Logs are rotated [pm2 logrotate](https://www.npmjs.com/package/pm2-logrotate) : `pm2 install pm2-logrotate`

### run Pivot from git clone
```
# cd /home/solid
# git clone https://github.com/solid-contrib/pivot test-pivot
```
- pivot bash script
```
  # cd /home/solid/test-pivot
  # cat pivot-subdomain.sh
  npx community-solid-server \
   -c /home/solid/test-pivot/config/prod.json /home/solid/test-pivot/config-override-solidcommunity.net.json \
   -f /mnt/volume_lon1_01/solidcommunity.net \
   -p 443 -b https://solidcommunity.net:443 \
   --httpsKey /etc/letsencrypt/live/solidcommunity.net/privkey.pem \
   --httpsCert /etc/letsencrypt/live/solidcommunity.net/fullchain.pem \
   -m /home/solid/test-pivot
```
- create server from git
```
  # cd /home/solid/test-pivot
  # pm2 start --name pivot ./pivot-subdomain.sh.sh
```
### solidcommunity.net backup
- a root `cron job` every sunday at 1.00 am the server being CET - 2 hours it should be not heavily used worldwide.
```
  0 1 * * 0 # rsync -a --exclude=www/.internal/idp --exclude=www/.internal/locks --exclude=www/.internal/accounts/cookies /mnt/volume_lon1_01/solidcommunity.net/ /mnt/volume_lon1_03/solidcommunity.net.bak/ --stats > /var/log/solid/$(date +\%Y\%m\%d)-data.log
  
```
- Summary logs available at `/var/log/solid`
- `rsync` backup do not delete files for the time being. It shall be implemented someday with a backup rotation.

