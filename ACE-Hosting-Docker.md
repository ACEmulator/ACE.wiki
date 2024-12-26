**This guide assumes that you're familiar with Docker its concepts and its usage.**

For your convenience, we have in our repo a simple [docker-compose.yml](https://raw.githubusercontent.com/ACEmulator/ACE/master/docker-compose.yml) to make use of our docker container build.

Using the docker-compose.yml along with the below instructions are not sufficient on its own.  Environment variables config file and DAT files must also be setup before starting the container.  Even for non-Raspberry PI instructions, these additional details necessary for any instance running in docker can be found in the [Raspberry Pi](https://github.com/ACEmulator/ACE/wiki/ACE-Hosting-Raspberry-Pi) instructions for an example of standing up a dockerized version of ACEmulator.

# Start ACE
```
docker compose up -d
```
# To access the ACE console
```
docker container attach --sig-proxy=false ace-server
```
# To access the docker compose logs
```
docker compose logs -f
```
# Restart ACE
```
docker compose restart
```
# Stop ACE
```
docker compose down
```
# Update ACE to latest released master
```
docker compose down
docker compose pull
docker compose up -d
```