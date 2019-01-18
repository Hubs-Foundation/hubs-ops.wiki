```
as root
# for now, you ened to run habitat 0.59 due to a regression in switches
# curl -L "https://api.bintray.com/content/habitat/stable/linux/x86_64/hab-0.59.0-20180712155441-x86_64-linux.tar.gz?bt_package=hab-x86_64-linux" | tar xv
/usr/bin/hab svc load mozillareality/jenkins-war --strategy at-once --url https://bldr.habitat.sh --channel stable

apt install python3-pip 
pip3 install boto3
pip3 install termcolor

vim /hab/cache/keys/mozillareality-github.token

cd /hab/pkgs/mozillareality/jenkins-war/<path>
mkdir -p /var/lib/jenkins
python3 bin/backup-s3 --bucket <bucket> --bucket-region us-west-1 --bucket-prefix ci/jenkins-backups restore 2018-07-13_12:02:59.034753
hab svc stop mozillareality/jenkins-war
rm -rf /hab/svc/jenkins-war/data
mv /var/lib/jenkins /hab/svc/jenkins-war/data
chown -R hab:hab /hab/svc/jenkins-war/data
hab svc start mozillareality/jenkins-war

# - move key files for mozillareality out of /hab/cache/keys
# - pipe each of them into hab origin key import
```
