---
title: Sonoff Zbridge Pro com Firmware Tasmota
description: Guia de instalação do Tasmota e configuração do Sonoff Zbridge Pro como coordenador Zigbee.
layout: default
---

Na minha casa automatizada utilizo o Home Assistant e prezo por não expor meus dispositivos publicamente opto por equipamentos Zigbee, Matter, e dispositivos feitos com esp com firmware Esphome ou tasmota.

Na minha residencia não consigo usar apenas um gateway Zigbee pela disposição da planta, resolvi usando 3 gateways, usei um SMHUB Nano Mg24 mas não funcionou como esperado durante os 6 meses que testei o produto e acabei removendo ele do meu setup.

Uso há 5 anos o Sonoff Zbridge com firmware modificado para Tasmota em modo coordinator com Zigbee2 Mqtt e me atende muito bem e resolvi expandir a malha com  mais 2 Sonoff Zbridge Pro com firmware Tasmota dividos por zonas.

Não encontrei tutoriais em Português sobre o tema e que poderiam ser reproduzidos por qualquer um.

## Neste guia

  - [Requisitos](#requisitos)
  - [Como fazer](#como-fazer)
  - [Troca do firmware](#troca-do-firmware)
  - [Backup do firmware Sonoff](#backup-do-firmware-sonoff)
  - [Apagar a memória flash](#apagar-a-memoria-flash)
  - [Gravar o firmware Tasmota](#gravar-o-firmware-tasmota)
  - [Configurar como coordenador Zigbee](#configurar-como-coordenador-zigbee)

## Requisitos {#requisitos}
-  Sonoff Zbridge Pro.
- Adaptador conversor usb serial CH340.
- cabos de conexão.
- soquete de 5 pinos.
- esptool.
- firmware tasmota32-zbbrdgpro.factory.bin

## Como fazer {#como-fazer}

Preparar o Sonoff Zbridge Pro  para troca do firmware oficial para Tasmota.
Virar o dispositivo e remover as borrachas marcadas em vermelho com ajuda de uma chave de fenda.

![Parte inferior do dispositivo com as borrachas de proteção](assets/file-20261216110003344.png)

Remover os 4 parafusos philips marcados pelas setas em vermelho

![Parafusos para abertura do dispositivo](assets/file-20261216110349274.png)

Abrir  o case e remover a placa identificar o local de atualização de firmware via conversor USB TTL.

![Placa do Sonoff Zbridge Pro](assets/file-20261216110541542.png)

Solde na placa o soquete de 5 vias no local  dos pinos para atualização de firmware.

![Soquete de cinco vias soldado na placa](assets/file-20261216111011757.png)

Conectar os cabos no adaptador usei uma pequena proto board para auxiliar a conexão dos cabos.

**Riscos:**

**Não usar o adaptador em 5V queima do dispositivo!**

**use adaptador sempre em 3V e seletor 3V.** 

Conecte os cabos nesta sequencia:

| USB TTL | Sonoff Zbridge Pro |
| ------- | ------------------ |
| 3V      | 3V                 |
| TX      | RX                 |
| RX      | TX                 |
| GND     | GND                |
| 5V      | ----               |
| ----    | GP0 ligada no GND  |

![Conexões do adaptador USB TTL](assets/file-20261216111138999.png)

GP0 e GND ligados em conjunto e 5V desligado no conversor USB Total

![Pinos GP0 e GND conectados e alimentação de 5 V desconectada](assets/file-20261216112653545.png)

### Troca do firmware {#troca-do-firmware}

Encontrar o dispositivo no terminal após pluga-lo na porta usb o meu foi identificado como `cu.usbserial-1430` pode identificar o seu com o comando no terminal no Linux e Mac:

```sh
ls /dev | grep serial
```

verificar se encontra o chip via conexão serial:

```sh
python3 -m esptool --port /dev/cu.usbserial-1430 chip_id
```

Resposta:

```sh
esptool.py v4.6.2
Serial port /dev/cu.usbserial-1430
Connecting.....
Detecting chip type... Unsupported detection protocol, switching and trying again...
Connecting...
Detecting chip type... ESP32
Chip is ESP32-D0WD-V3 (revision v3.1)
Features: WiFi, BT, Dual Core, 240MHz, VRef calibration in efuse, Coding Scheme None
Crystal is 40MHz
MAC: xx:xx:xx:xx:xx:xx
Uploading stub...
Running stub...
Stub running...
Warning: ESP32 has no Chip ID. Reading MAC instead.
MAC: xx:xx:xx:xx:xx:xx
Hard resetting via RTS pin...
```

verificar se encontra o flash via conexão serial:

```sh
python3 -m esptool --port /dev/cu.usbserial-1430 flash_id   
```

Resposta:

```sh
esptool.py v4.6.2
Serial port /dev/cu.usbserial-1430
Connecting...
Detecting chip type... Unsupported detection protocol, switching and trying again...
Connecting...
Detecting chip type... ESP32
Chip is ESP32-D0WD-V3 (revision v3.1)
Features: WiFi, BT, Dual Core, 240MHz, VRef calibration in efuse, Coding Scheme None
Crystal is 40MHz
MAC: xx:xx:xx:xx:xx:xx
Stub is already running. No upload is necessary.
Manufacturer: c8
Device: 4016
Detected flash size: 4MB
Hard resetting via RTS pin...
```

### Backup do firmware Sonoff {#backup-do-firmware-sonoff}

```sh
python3 -m esptool --chip esp32 --port /dev/cu.usbserial-1430 --baud 115200 read_flash 0x0 0x400000 backup-sonoff.bin 
```

Resposta:
```sh
esptool.py v4.6.2
Serial port /dev/cu.usbserial-1430
Connecting...
Chip is ESP32-D0WD-V3 (revision v3.1)
Features: WiFi, BT, Dual Core, 240MHz, VRef calibration in efuse, Coding Scheme None
Crystal is 40MHz
MAC: xx:xx:xx:xx:xx:xx
Stub is already running. No upload is necessary.
458752 (10 %)
```

Deve gerar o arquivo `backup-sonnof.bin`

```
ls
```

Resposta:

```
backup-sonoff.bin
```

### Apagar a memória flash {#apagar-a-memoria-flash}

```sh
python3 -m esptool --chip esp32 --port /dev/cu.usbserial-1430 erase_flash 
```

Resposta:

```sh
esptool.py v4.6.2
Serial port /dev/cu.usbserial-1430
Connecting...
Chip is ESP32-D0WD-V3 (revision v3.1)
Features: WiFi, BT, Dual Core, 240MHz, VRef calibration in efuse, Coding Scheme None
Crystal is 40MHz
MAC: xx:xx:xx:xx:xx:xx
Stub is already running. No upload is necessary.
Erasing flash (this may take a while)...
Chip erase completed successfully in 5.6s
Hard resetting via RTS pin...
```

Tasmota Firmware:

```
ls
tasmota32-zbbrdgpro.factory.bin
```

### Gravar o firmware Tasmota {#gravar-o-firmware-tasmota}

```sh
python3 -m esptool --chip esp32 --port /dev/cu.usbserial-1430 --baud 115200 write_flash 0x0 tasmota32-zbbrdgpro.factory.bin 
```

Resposta:

```sh
esptool.py v4.6.2
Serial port /dev/cu.usbserial-1430
Connecting...
Chip is ESP32-D0WD-V3 (revision v3.1)
Features: WiFi, BT, Dual Core, 240MHz, VRef calibration in efuse, Coding Scheme None
Crystal is 40MHz
MAC: xx:xx:xx:xx:xx:xx
Stub is already running. No upload is necessary.
Configuring flash size...
Flash will be erased from 0x00000000 to 0x003fffff...
Compressed 4194304 bytes to 1825858...
Wrote 4194304 bytes (1825858 compressed) at 0x00000000 in 163.6 seconds (effective 205.1 kbit/s)...
Hash of data verified.


Leaving...
Hard resetting via RTS pin...
```

após gravar o firmware vai aparecer uma rede sem fio com  nome `tasmota-xxxxxxxx` conecte nesta rede.
![Rede Wi-Fi criada pelo Tasmota](assets/file-20261216162955306.png)

após conectar  será aberta esta pagina escolha sua rede sem fio e informe a senha e clique em salvar.
após reiniciar vai informar o IP que foi atribuído na rede.

![Configuração da rede Wi-Fi no Tasmota](assets/file-20261216163127656.png)

acesse a pagina do Tasmota deve parecer como a imagem abaixo:

![Página inicial do Tasmota](assets/file-20261213233727673.png)

### Configurar como coordenador Zigbee {#configurar-como-coordenador-zigbee}

No menu navegue ate `tools > Manage File System` e valide se existe o arquivo `SonoffZBPro_coord_20220219.hex` .
Retorne ao menu navegue ate `tools > Berry Scripting Console` e cole o código abaixo:

```sh
import sonoff_zb_pro_flasher as cc
cc.load("SonoffZBPro_coord_20220219.hex")
cc.check()
```

![Console Berry do Tasmota](assets/file-20261213234655095.png)

e clique em `Run code (or press 'Enter' twice)` se tudo estiver correto deverá aparecer o resultado abaixo:

![Resultado da verificação do firmware Zigbee](assets/file-20261213234913116.png)

Grave o com o comando abaixo:

```
cc.flash()
```

clique em `Run code (or press 'Enter' twice)`.
Este processo leva uns 5 minutos aproximadamente para concluir, deve escrever que o processo foi executado com sucesso.
A tela ficou congelada sem escrever o resultado mas na console marcou que o flash obteve exito.

![Resultado da gravação do firmware Zigbee](assets/file-20261216164540827.png)

Após o restart  já vai estar funcionando como um gateway zigbee aceitando qualquer tipo de dispositivo Zigbee independente da plataforma Tuya ou Sonoff. 

![Gateway Zigbee funcionando no Tasmota](assets/file-20261216164954912.png)

Clique no botão `Zigbee Permit Join`  e coloque o dispositivo Zigbee em modo de pareamento e aguarde o interview e adição do dispositivo na rede.

Va até o menu `tools > console` e cole o bloco abaixo:

```
Template {"NAME":"TCP ZBBridge Pro","GPIO":[0,0,576,0,480,0,0,0,0,1,1,224,0,0,0,5472,0,320,5793,5504,0,640,608,32,0,0,0,0,0,1,0,0,0,0,0,0],"FLAG":0,"BASE":1}
Module 0
Backlog Template; Module; GPIO 255
PowerOnState 5
PulseTime1 10
Rule1 ON System#Boot DO TCPStart 8888 ENDON ON System#Boot DO Power1 Toggle ENDON
Rule1 1
Backlog LedPower 0; SetOption31 1
```

Configure o adaptador no zigbee2mqtt configure como:

```
serial:
  adapter: zstack
  port: tcp://IP:8888
  baudrate: 115200
  rtscts: true
  disable_led: true
```

No Home Assistant  ative  e configure o plugin de MQTT todos os seus dispositivos Zigbee que estiverem pareados no zigbee2mqtt irão aparecer e serão controlados localmente sem uso de internet!

E seja livre das plataformas Tuya e Sonoff!
