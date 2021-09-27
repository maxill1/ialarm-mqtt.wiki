ialarm-mqtt can be used directly via nodejs/npx or via docker/docker-compose

## running with Home Assistant Add-on
1) Add https://github.com/maxill1/addons to your Home Assistant Add-on page (es. http://homeassistant.local:8123/hassio/store) following this guide: [installing-third-party-add-ons](https://www.home-assistant.io/common-tasks/os#installing-third-party-add-ons).
2) search and install "ialarm-mqtt".
3) [configure the Add-on](https://github.com/maxill1/addons/tree/master/ialarm-mqtt)
3) run it!

## running with docker image

_Note: in this example **/path/to/my/config** is the path to your config.json file, change it according to your needs. Examples:_
* /home/pi/ialarm/config.json:/config
* /home/user/ialarm/config.json:/config
* /opt/docker/ialarm/config.json:/config

run this command in your container host:

```console
docker run --name ialarm-mqtt --restart always -v /path/to/my/config:/config maxill1/ialarm-mqtt:latest
```

or using docker-compose:

```yaml
version: '3.3'
services:
  ialarm:
    image: maxill1/ialarm-mqtt:latest
    container_name: ialarm-mqtt
    volumes:
        - /path/to/my/config:/config
    restart: always
```

for testing version use the **dev** tag:

```console
docker run --name ialarm-mqtt --restart always -v /path/to/my/config:/config maxill1/ialarm-mqtt:dev
```

or using docker-compose:

```yaml
version: '3.3'
services:
  ialarm:
    image: maxill1/ialarm-mqtt:dev
    container_name: ialarm-mqtt
    volumes:
        - /path/to/my/config:/config
    restart: always
```

## running with nodejs

```console
npx ialarm-mqtt

```
or 

```console
npm install -g ialarm-mqtt 
ialarm-mqtt -c /path/to/my/config
```

