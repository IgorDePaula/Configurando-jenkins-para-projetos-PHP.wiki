Aqui nos vamos usar o ubuntu 14.04, mas a distro é indiferente já que o Jenkins foi construído em Java.

Vamos primeiro atualizar os pacotes:

```
$ sudo apt-get update && sudo apt-get upgrade -y
```

Agora vamos instalar os pacotes necessários:

```
$ sudo apt-get install php5 php5-xdebug php5-gd php5-xsl imagemagick php5-imagick php5-curl php5-sqlite ant git git-core openjdk-7-jdk -y
```