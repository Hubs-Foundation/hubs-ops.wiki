```
as root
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

# last time I ran this, I needed to:
# - move key files for mozillareality out of /hab/cache/keys
# - pipe each of them into hab origin key import
# - run hab setup as root and set the origin to mozillareality
```
