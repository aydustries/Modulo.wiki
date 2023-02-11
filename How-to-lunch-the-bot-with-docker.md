You will need to install [docker](https://docs.docker.com/desktop/) and [docker-compose](https://docs.docker.com/compose/install/).

You can launch the bot with a docker compose. By creating a `docker-compose.yml` file and filling it like this:

```yml
version: '3'
services:
  app:
    container_name: Modulo
    image: aytronn/modulo:latest
    build: .
    ports:
      - "8080:8080"
    environment:
      - BOT_TOKEN=YourToken
    volumes:
      - ./Module:/home/app/ModuloCore/modules/
```

Then you create a `Module` folder.

![](./img/build.png)

And in this folder you put your modules.

![](./img/module.png)

To launch the bot you return in the folder where there is the file `docker-compose.yml` and you make:

```sh
docker-compose up -d
```

### How to lunch the bot without docker

You will have to pull the project.

```sh
git clone https://github.com/aytronnn/Modulo.git
```

Then the build with gradle.

```sh
./gradlew clean shadowJar
```

Then you go to the `build/libs` folder and launch the jar.
And you copy the `.jar` file to a folder.

![](./img/build1.png)

Then you will have to create a `start.sh` file and fill it like this:

```sh
#!/bin/bash
while true; do
    java -jar ModuloCore.jar
    echo "Restarting app in 5s..."
    sleep 5s
done
```

Now you should have a file like this:

![](./img/build2.png)

You can now launch the bot with the command:

```sh
./start.sh
```

If you have this error:

![](./img/error_java.png)

Your java version is not the right one. You must have version 19 of [java](https://www.oracle.com/java/technologies/javase/jdk19-archive-downloads.html).

Once launched you should have this error:

![](./img/error2.png)

This is normal you should also have created a `ModuloCore` folder and in this folder a `configuration.json` file like this:

```json
{
  "mongoUri": "",
  "botToken": ""
}
```

You will have to fill in the `botToken` field with your bot token. And if you need to use the database you will have to fill in the `mongoUri` field with your mongo uri.

Now you can launch the bot with the command:

```sh
./start.sh
```

And that's it, the bot is launched. You can now create your modules. And put them in the `modules` folder which is in the `ModuloCore` folder.