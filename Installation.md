ialarm-mqtt can be used directly via nodejs/npx or via docker/docker-compose

## running with docker image
```
docker run --name ialarm-mqtt --restart always -v /path/to/my/config:/config maxill1/ialarm-mqtt:latest
```

or using docker-compose:
```
version: '3.3'
services:
  ialarm:
    image: maxill1/ialarm-mqtt:latest
    container_name: ialarm-mqtt
    volumes:
        - /path/to/my/config:/config
    restart: always
```

for testing version:
```
docker run --name ialarm-mqtt --restart always -v /path/to/my/config:/config maxill1/ialarm-mqtt:dev
```
or using docker-compose:
```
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

```
npx ialarm-mqtt

```
or 

```
npm install -g ialarm-mqtt 
ialarm-mqtt -c /path/to/my/config
```

