Vamos inserir uma chave do servidor do Jenkins no nosso para tornar seu pacote como confiável para instalação:

```
$ wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -
```

Vamos inserir seu repositório no nosso canal de software:

```
$ echo deb http://pkg.jenkins-ci.org/debian binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list
```

Vamos agora atualizar o apt e instalar o Jenkins:

```
$ sudo apt-get update && sudo apt-get install jenkins -y
```