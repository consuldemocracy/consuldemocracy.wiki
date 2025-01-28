We usually have a staging server to test whether [the installer](https://github.com/consuldemocracy/installer/) works properly. To undo everything the installer does, run these commands as the deploy user.

## For Ubuntu 24.04 (Noble)

```bash
cp ~/consul/shared/config/secrets.yml ~
cd ~/consul/current/
systemctl --user stop puma_consul_staging.socket
systemctl --user disable puma_consul_staging.socket
systemctl --user stop puma_consul_staging
systemctl --user disable puma_consul_staging
RAILS_ENV=staging EXECJS_RUNTIME=Disabled bundle exec bin/delayed_job -n 2 stop
killall ruby
killall fnm
sudo -u postgres dropdb consul_staging
sudo -u postgres dropuser deploy
sudo apt-get clean
sudo apt remove --yes --purge autoconf automake autotools-dev bison build-essential cpp-13 dpkg-dev fakeroot g++ g++-13 git git-man libalgorithm-diff-perl libalgorithm-diff-xs-perl libalgorithm-merge-perl libasan8 libatomic1 liberror-perl libfakeroot libffi-dev libgcc-13-dev libgdbm-dev libitm1 liblsan0 libncurses-dev libpq5 libpq-dev libquadmath0 libreadline-dev libtsan2 libubsan1 libyaml-dev m4 nginx nginx-common patch postgresql postgresql-16 postgresql-client-16 postgresql-client-common postgresql-common postgresql-contrib sysstat
sudo apt --yes autoremove
cd ~
rm -rf ~/.rvm ~/.bundle ~/.gem ~/.config/systemd/ ~/.fnm
rm -rf ~/consul
crontab -r
```

### Remove the SSL certificate (optional)

If we also want to remove the SSL certificate (**don't do this often**; once per new release at most), run:

```bash
sudo apt remove --yes --purge binutils gcc gcc-11-base gcc-12-base libc6-dev libc-dev-bin libssl-dev linux-libc-dev libssl-doc make python-certbot-nginx software-properties-common zlib1g-dev
```

### Remove Errbit

To remove Errbit (optional):

```bash
lsof -i tcp:8080 # Then kill the process returned by this command
mongo --eval "db.dropDatabase()" --quiet errbit_staging
sudo service mongodb stop
sudo apt remove --yes --purge mongodb mongodb-server
sudo apt --yes autoremove
rm -rf ~/errbit
sudo rm /etc/nginx/sites-enabled/errbit
sudo rm /etc/systemd/system/consul_errbit.service
```

### Removing the deploy user (dangerous!)

Finally, if we want to remove the deploy user, we need to run the following commands as root. **Make sure you have SSH access as root before deleting the deploy user**.

```bash
mv /home/deploy/secrets.yml /home/
deluser deploy
rm -rf /home/deploy
delgroup wheel
```

### Before running the installer (important!)

If you want to keep the existing SSL certificate, in the installer's code, comment the lines that execute `certbot`.

### After running the installer

If you already had an SSL certificate (we currently do on our staging server), you might also need to edit the `/etc/nginx/sites-enabled/default` file so it contains the following lines:

```
    ssl_certificate /etc/letsencrypt/live/staging.consuldemocracy.org-0001/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/staging.consuldemocracy.org-0001/privkey.pem;
```

Then run:

```bash
cp ~/secrets.yml ~/consul/shared/config/
```

And restart nginx and the application.