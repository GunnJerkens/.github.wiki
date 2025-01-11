Update PHP to 8.1

Install MySQL 8

set up vhosts and hosts:
- https://wpbeaches.com/set-up-virtual-hosts-on-macos-big-sur-11-in-apache/

sudo nano .bash_profile - add the following helpful aliases:

`alias vhosts="sudo nano /etc/apache2/extra/httpd-vhosts.conf"`

`alias hosts="sudo nano /etc/hosts"`

`alias apr="sudo apachectl restart"`

`alias modowner="sudo chown -R samrichardson:_www ."`

`alias modfolders="sudo find . -type d -exec chmod g+ws {} \;"`

`alias modfiles="sudo find . -type f -exec chmod 664 {} \;"`

`alias gitmod="git config core.fileMode false && git submodule foreach git config core.filemode false"`

`alias uploads_sync="bin/uploads_sync.sh go"`

`alias db_fetch="bin/db_fetch.sh"`

`alias logadog="git log --all --decorate --oneline --graph"`

`alias landsea_staging="ssh -i .ssh/landsea-wp.pem ubuntu@ec2-54-80-247-175.compute-1.amazonaws.com"`

`alias landsea_production="ssh -i .ssh/landsea-wp.pem ubuntu@ec2-54-211-42-39.compute-1.amazonaws.com"`

`alias landsea_offers="ssh -i .ssh/landsea-wp.pem ubuntu@ec2-3-213-66-185.compute-1.amazonaws.com"`

Download Sequel Pro for local database access

Install nvm and then node ~10.15.3:
https://github.com/nvm-sh/nvm

Older Projects Using Grunt:
- sudo npm install -g grunt-cli
- sudo gem install compass
- sudo gem install compass-normalize
- sudo gem install compass-rgbpng