To deploy do the following:

```bash
# Your PC, deploy master branch
$ git push origin origin/master:prod

$ ssh ubuntu@itdagene.abakus.no # You must be on eduroam/VPN
$ sudo su
$ cd /home/itdagene/NEXT
$ docker pull odinuge/itdagene-webapp:prod
$ docker-compose up -d --force-recreate
```