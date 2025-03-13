The server was created in December 2021 and was running [NSS (nodesolidserver)](https://github.com/nodesolidserver/nodesolidserver)
On February 16, 2025 IDP and user data have been migrated to CSSv7 structure.

https://solidcommunity.net is now running with [PIVOT](https://github.com/solid-contrib/pivot).
This is a flavour of [CSS](https://github.com/communitysolidserver/communitysolidserver)
- based on filesystem
- using [SolidOS](https://github.com/solidos/mashlib) databrowser
- subdomain accounts
- and some user friendliness

This is an experimental server with no garantie as from inception in 2021.

## Server Host
solidcommunity.net is hosted on a paid plan on DigitalOcean
There are 2 volumes : 
- /mnt/volume_lon1_01. It’s 100G, and 75% utilized in May 2024 (50% in June 2021)
- /mnt/volume_lon1_03 is used for backup.

solidcommunity.net accounts statistics :

| date | accounts nb. |
|----------|-------|
| 20200117 | 55670 |
| 20210607 | 57341 |
| 20211229 | 58306 |
| 20220603 | 59030 |
| 20230910 | 59426 |
| 20230430 | 61023 |
| 20240226 | 61870 |
| 20240524 | 62209 |
| 20241019 | 62742 |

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

```
MANUAL
   # certbot renew --dry-run # and after that run : certbot renew
   # pm2 restart all         # both servers (solidcommunity.net and solidcommunity.net:8443)

AUTO
 - systemd certs renewal every 2 months
   /lib/systemd/system/certbot.timer
 
 - cron
   # restart on monday every 3 weeks at 1am to eventually update the certs that are renewed with systemd every 2 months
   0 1 * * 6 [[ $(("( $(date +%s) - $(date +%s --date=20220606) ) / 86400 % 21")) -eq  0 ]] && pm2 restart all
```

### nginx 
- redirect http to https [issue#8](https://github.com/solid/solidcommunity.net/issues/8)
- nginx defaults parameter are limiting the unit file size

### email recovery

uses :
- no-reply@solidcommunity.net
- smtp.sengrid.net API key

### pm2 : solid-server instances are managed using [pm2](https://pm2.keymetrics.io/docs/usage/quick-start/)
- nvm : nvm is used to set the node version
- upgrade node version needs a pm2 reinstall and update
  
  All pm2 instances are concerned and need to be reinstalled (improvement needed)
```
  # npm install pm2 -g && pm2 update
```
- create server from git
```
  # cd /home/solid/test-pivot
  # pm2 start --name pivot ./pivot.sh
```
- pm2 commands # pm2 --help
```
  # pm2 ls  to list running pm2 instances
  # pm2 restart pivot after any change in pivot on git or parameters

  # pm2 show pivot to display pivot detail instance
  # pm2 stop pivot to stop pivot instance
  # pm2 del to delete pivot instance from pm2
```
- pm2 logs
  Logs are located in `/root/.pm2`
  sever use `pm2 logrotate`

### solidcommunity.net backup
- a root cron job every sunday at 1.00 am the server being CET - 2 hours it should be not heavily used worldwide.
```
  0 1 * * 0 rsync -a /mnt/volume_lon1_01/solid.community/ /mnt/volume_lon1_03/solidcommunity.net/data --stats > /var/log/solid/$(date +\%Y\%m\%d)-data.log
  0 2 * * 0 rsync -a /mnt/volume_lon1_01/.db/oidc/users /mnt/volume_lon1_03/solidcommunity.net/.db/oidc/ --stats > /var/log/solid/$(date +\%Y\%m\%d)-.db-oidc-users.log
```
- Summary logs available at /var/log/solid
- rsync backup do not delete files for the time being. It shall be implemented someday with a backup rotation.

