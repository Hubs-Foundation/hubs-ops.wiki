```
# as root:

# for now, you need to run habitat 0.59 due to a regression in switches
curl -L "https://api.bintray.com/content/habitat/stable/linux/x86_64/hab-0.59.0-20180712155441-x86_64-linux.tar.gz?bt_package=hab-x86_64-linux" | tar xvz ; mv hab-0.59.0-20180712155441-x86_64-linux/hab /usr/bin
/usr/bin/hab svc unload mozillareality/jenkins-war
/usr/bin/hab svc load mozillareality/jenkins-war --strategy at-once --url https://bldr.habitat.sh --channel stable

apt install python3-pip nodejs
pip3 install boto3
pip3 install termcolor

# Update the token in these files with a habitat builder token for habitat builder + reticulum builder
# from https://bldr.habitat.sh/#/profile
vim /hab/cache/keys/mozillareality-github.token
vim /hab/cache/keys/mozillareality-reticulum.token

# Update the token in this file with a reticulum builder token
# from https://bldr.reticulum.io
vim /hab/cache/keys/mozillareality-reticulum.token

cd /hab/pkgs/mozillareality/jenkins-war/<path>
mkdir -p /var/lib/jenkins

# Get <bucket> and <latest-backup> from the AWS S3 management console
python3 bin/backup-s3 --bucket <bucket> --bucket-region us-west-1 \
  --bucket-prefix ci/jenkins-backups restore <latest-backup-with-no__jenkings-backup.tar.gz extension>

hab svc stop mozillareality/jenkins-war

rm -rf /hab/svc/jenkins-war/data
mv /var/lib/jenkins /hab/svc/jenkins-war/data
chown -R hab:hab /hab/svc/jenkins-war/data

mkdir -p /hab/svc/hubs/var
mkdir -p /hab/svc/spoke/var
chown hab:hab /hab/svc/hubs/var
chown hab:hab /hab/svc/spoke/var

hab svc start mozillareality/jenkins-war
```