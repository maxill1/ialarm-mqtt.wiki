ialarm-mqtt can be used directly via nodejs/npx or via docker/docker-compose

## running with Home Assistant Add-on
1) Add https://github.com/maxill1/addons to your Home Assistant Add-on page (es. http://homeassistant.local:8123/hassio/store) following this guide: [installing-third-party-add-ons](https://www.home-assistant.io/common-tasks/os#installing-third-party-add-ons).
2) search and install **ialarm-mqtt**.
3) [configure the Add-on](https://github.com/maxill1/addons/tree/master/ialarm-mqtt)
3) run it!

#### development builds
1) Add https://github.com/maxill1/addons to your Home Assistant Add-on page (es. http://homeassistant.local:8123/hassio/store) following this guide: [installing-third-party-add-ons](https://www.home-assistant.io/common-tasks/os#installing-third-party-add-ons).
2) search and install **ialarm-mqtt-dev**.
3) [configure the Add-on](https://github.com/maxill1/addons/tree/master/ialarm-mqtt)
3) run it!

## running with docker image

_Note: in this example **/path/to/my/config** is the path to your config.yaml/config.json file, change it according to your needs. Examples:_
* /home/pi/ialarm/config.json:/config/config.json
* /home/user/ialarm/config.yaml:/config/config.yaml
* /opt/docker/ialarm/config.json:/config/config.json

### docker run
run this command in your container host:

```console
docker run --name ialarm-mqtt --restart always -v /path/to/my/config/config.yaml:/config/config.yaml maxill1/ialarm-mqtt:latest
```

### docker-compose

```yaml
version: '3.3'
services:
  ialarm:
    image: maxill1/ialarm-mqtt:latest
    container_name: ialarm-mqtt
    volumes:
        - /path/to/my/config/config.yaml:/config/config.yaml
      # - /path/to/my/config:/config #you can also point to a folder containing config.yaml
    restart: always
```


### development builds
docker images tagged as **dev** will expose development builds. You can test them with **docker run** or **docker-compose** just changing tag:

```console
docker run --name ialarm-mqtt --restart always -v /path/to/my/config/config.yaml:/config/config.yaml maxill1/ialarm-mqtt:dev
```

```yaml
version: '3.3'
services:
  ialarm:
    image: maxill1/ialarm-mqtt:dev
    container_name: ialarm-mqtt
    volumes:
        - /path/to/my/config/config.yaml:/config/config.yaml
      # - /path/to/my/config:/config #you can also point to a folder containing config.yaml
    restart: always
```

## running with nodejs

```console
npx ialarm-mqtt -c /path/to/my/config.yaml

```
or 

```console
npm install -g ialarm-mqtt 
ialarm-mqtt -c /path/to/my/config.yaml
```
or 

```console
git clone --branch dev https://github.com/maxill1/ialarm-mqtt.git
cd ialarm-mqtt
node bin/ialarm-mqtt.js -c /path/to/my/config.yaml
```
