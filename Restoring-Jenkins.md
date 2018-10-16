```
sudo /usr/bin/hab svc load mozillareality/jenkins-war --strategy at-once --url https://bldr.habitat.sh --channel stable

apt install python3-pip 
pip3 install boto3
pip3 install termcolor
cd /hab/pkgs/mozillareality/jenkins-war/<path>
hab svc stop mozillareality/jenkins-war

vim /hab/cache/keys/mozillareality-github.token
mkdir -p /var/lib/jenkins
python3 bin/backup-s3 --bucket <bucket> --bucket-region us-west-1 --bucket-prefix ci/jenkins-backups restore 2018-07-13_12:02:59.034753
rm -rf /hab/svc/jenkins-war/data
mv /var/lib/jenkins /hab/svc/jenkins-war/data
chown -R hab:hab /hab/svc/jenkins-war/data
```
