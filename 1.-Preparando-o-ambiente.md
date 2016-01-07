Aqui nos vamos usar o ubuntu 14.04, mas a distro é indiferente já que o Jenkins foi construído em Java.

Vamos primeiro atualizar os pacotes:

```
$ sudo apt-get update && sudo apt-get upgrade -y
```

Agora vamos instalar os pacotes necessários:

```
$ sudo apt-get install php5 php5-xdebug php5-gd php5-xsl imagemagick php5-imagick php5-curl php5-sqlite ant git git-core openjdk-7-jdk -y
```

Por default o Jenkins usa a porta 8080, e o php acaba instalando o apache. Caso você se sinta a vontade, pode usar o apache para fazer um proxy reverse e usar o Jenkins na porta 80. Aqui para esta demonstração usarei duas regras iptables para fazer este proxy (regras estas que estarão na memória do servidor, portanto deve-se criar um script para tonar essas regras efetivas na inicialização do iptables ou usar o proxy reverse do apache).

Aqui estão as regras do iptables:

```
$ sudo iptables -A PREROUTING -t nat -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 8080
$ sudo iptables -t nat -I OUTPUT -p tcp -o lo --dport 80 -j REDIRECT --to-port 8080
```