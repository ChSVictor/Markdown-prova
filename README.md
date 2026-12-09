# PROVA 
>[!WARNING]
> - ESTA COPIA E APENAS A FIM DE ESTUDOS 
> - Qualquer plagio não e culpa Minha.
> - ChSVictor
------

# LINUX ALPINE VM
>[!NOTE]
>A iso sera Baixada via C3SL 
> - [C3SL](https://www.c3sl.ufpr.br/)
> - [Espelhos](https://www.c3sl.ufpr.br/espelhos/)

## ORACLE VIRTUAL BOX
Usaremos o VMBox da Oracle 

[ORACLE VMBOX](https://www.virtualbox.org/)

As configurações deixaremos no padrão

>[!TIP]
> - 1 CPU
> - 2048 RAM
> - 8GB
> - Adaptador 1 : NAT
> - Adaptador 2 : R2A261204
> - 15GB HDD\SSD



# INSTALAÇÃO DO LINUX ALPINE


Apos inciciar faça login como root sendo a senha root e digite :
``` 
setup-alpine
```
<img src="1.png">

-------

Depois ele pedira para selecionar o layout do teclado :

-  layout:br 🇧🇷
<img src="2.png">

-------

Depois ele perguntara :

<img src="3.png">

- qual nome você quer dar para o computador : RAZVM1
- qual interface de rede você quer selecionar : eth0
- qual o ipv4 que quer utilizar : DHCP
- qual o ipv6 que quer utilizar : [AUTO]
- se quer fazer uma configuração da rede manual : N

-------

<img src="4.png">

Pedira a zona de horario UTC :

-  Time Zone Brazil\West

-------
Terminando a configuração da rede e espelhos do apk :
<img src="5.png">
- se quer usar proxy : none
- qual horário de protocolo quer utilizar : busybox
- se quer usar ou buscar repositórios do apk : 1

-------
Finalizando as configurações :
<img src="6.png">
- quer criar usuario : victor
- pede Chave SSH para servers : None
- Pergunta qual server de ssh usar : openssh
- ira pedir para selecionar um disco : sda
- para que voce quer instalar : sys

--------
Por fim :
<img src="7.png">
- se quer limpar o disco e instalar : yes
- começa a instalar o Alpine de fato

<img src="8.png">

Por fim apenas pede para reiniciar o sistema :

```
reboot
```

# POS INSTALAÇÃO DO ALPINE

##### Repositorios

Repositorios Communitarios estao desativados apenas o do alpine use este comando para fazer a configurações automáticas :

```
setup-apkrepos -c

```

[Repositorios](https://wiki.alpinelinux.org/wiki/Repositories)

##### Dependências do Pi-Hole

>[!WARNING]
>Para o PiHole e necessario instalar o curl & git e bash
> - [Curl](https://github.com/curl/curl)
> - [Git](https://git-scm.com/install/linux)

Para instalar o curl Usamos esse comando :

```
apk add curl
```

Para instalar o git usamos este comando  :


```
apk add git
```
Para instalar o bash usamos este comando  :


```
apk add bash
```
Todos juntos ficam assim : 

<img src="9.png">

```
apk add curl && apk add git && apk add bash
```

-----

## Instalação do Pi Hole 

[PI-Hole](https://github.com/pi-hole/pi-hole)

Para instalar usando o curl este e o comando :

<img src="10.png">

```
curl -sSL https://install.pi-hole.net | bash
```

Então começara a instalar o Pi-Hole : 

<img src="p1.png">

------

# Configurando o Pi-Hole

Ele te da Boas vindas falando que seu computador virou um bloqueador de anuncio na internet :

<img src="p2.png">

------

Explica que o Pi-Hole **PRECISA** do IP statico para funcionar

<img src="p3.png">

------

Pede para você selecionar o provedor de rede :

<img src="p4.png">

- Cloudflare 1.1.1.1

------
>[!NOTE]
>
>Pergunta se quer abilitar o querry login :
>
> - Confirm
------

Pergunta o quanto de privacidade voce quer :

<img src="p5.png">

------

>[!CAUTION]
>O Pi-hole por si mesmo não configura a **REDE**

>[!NOTE]
>No meu caso não consegui fazer funcionar por motivos de configuração

# LINUX MINT

Para esta versão do Linux Mint usaremos: Cinnamon Edition 2.9Gb.

[LINUX MINT](https://linuxmint.com/download.php)

## ORACLE VIRTUAL BOX

Usaremos o Virtual Box para rodar nossa Máquina Virtual.

[ORACLE VMBOX](https://www.virtualbox.org/)

>[!IMPORTANT]
> - 1 CPU
> - 2048 RAM
> - 8GB
> - Adaptador 1 : NAT
> - Adaptador 2 : R2A261204
> - 15GB HDD\SSD

-------

# Pre-Instalação

Aberto o Virtual Box, você criará uma nova Máquina Virtual e irá inicializar o Linux Mint.

Nessa parte, pode acontecer de o computador pedir qual pasta é desse programa, pois não foi encontrado o programa baixado

assim, selecionamos o arquivo Linux Mint e rodamos novamente para abri a parte da configuração.

Após inicializar, ele nos da opções, e nessas opções escolhemos *Start Linux Mint 22.3 Cinnamon 64-bit.

No menu do grub usaremos o próprio teclado como resposta, ou seja, sem o uso de um mouse para movimentar na tela e selecionar a opção Linux Mint Zena 22.3 apos isso a logo do Linux Mint aparecera :

<img width="1000" height="762" alt="image" src="https://github.com/user-attachments/assets/2408b87a-b7e2-4bda-b145-4da71485d1e5" /> 

>[!TIP]
>Aparecerá está imagem quando inicializar *ou desligar e reiniciar*
>

--------

Para continuarmos, precisamos configurar ele, após carregar aparecerá a seguinte tela: 

<img src="11.png">

--------

Nota-se na tela um ícone chamado: *Install Linux Mint* no canto superior esquerdo :

<img src="A1.png">

Você deve clicar duas vezes nesse ícone para abri-lo.

# INSTALAÇÃO DO LINUX MINT

Ele perguntará qual linguagem você gostaria de usar seu Linux Mint.

<img width="865" height="663" alt="image" src="https://github.com/user-attachments/assets/d5675baa-0d4a-4d83-8c5a-8ef0992a2ed1" /> 

Selecione Inglês / English.

Clique em continuar.

--------

Em seguida aparecerá qual linguagem de teclado você gostaria de usar:

<img width="863" height="670" alt="image" src="https://github.com/user-attachments/assets/24727de1-ee19-47d4-9ad5-8ade0769e764" />

Ele pergunta que linguagem você gostaria de usar no seu teclado, escolha Português do Brasil por enquanto. 

**(OBS: professor pediu que por enquanto seja Português, mas é recomendável o Inglês)**

Clique em Continuar.

--------

Logo em seguida aparece:

<img width="1063" height="659" alt="image" src="https://github.com/user-attachments/assets/d8faa4c3-a32b-42d1-a115-8706aa5ccec8" />

Clique em Install multimedia codecs.

Crie uma senha que você lembre, e confirme sua senha logo abaixo.

Clique em Continuar.

--------

Aparecerá Instalation Type

<img width="1072" height="660" alt="image" src="https://github.com/user-attachments/assets/5a1e2243-4d37-4030-afc8-168d99199f0d" />

Aperte em continuar, nessa parte o disco será deletado para instalar o nosso Linux Mint.

Em seguida clique em Install Now.

Se pedir mais algo, apenas clique em Continuar.

Para continuar ele vai pedir Where are you ?

<img width="1080" height="662" alt="image" src="https://github.com/user-attachments/assets/58285ac3-c0ed-465a-8650-f9e13437446a" />

Selecione onde você mora, no nosso caso é o Brasil, e o horário de Brasília / São Paulo ( como descrito no mapa ).

Clique em Continuar.

-------

Aparecerá o seguinte:

<img width="1063" height="653" alt="image" src="https://github.com/user-attachments/assets/6656cb4c-4fc0-4c8a-b004-fe6a0e8d0c23" />

Em seu nome, coloque seu nome.

No nome da máquina coloque: RAZVM2

Escolha seu nome de usuário.

crie uma senha.

Confirme sua senha.

Após criar, clique em Continuar. 

-------

<img width="764" height="571" alt="image" src="https://github.com/user-attachments/assets/2b825209-4479-440e-abf6-f9001b7dffc3" />

Essa tela irá aparecer, apenas espere instalar.

> [!NOTE]
> - E está pronto para uso!
