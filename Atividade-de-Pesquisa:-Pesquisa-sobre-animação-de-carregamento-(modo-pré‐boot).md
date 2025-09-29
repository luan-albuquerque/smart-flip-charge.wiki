## Documentações oficiais

### Android “system health” (Health HAL / charger)
Página oficial que explica o conceito e como o sistema “health” lida com o charger, transição entre HAL HIDL → AIDL etc.

https://source.android.com/docs/core/perf/health?utm_source=chatgpt.com&hl=pt-br

### Repositório AOSP — charger / healthd
Código-fonte oficial do módulo charger em system/core/healthd/charger.cpp, que mostra a lógica usada no modo charger e como o binário é organizado.

https://android.googlesource.com/platform/system/core/%2B/pie-dev/healthd/charger.cpp?utm_source=chatgpt.com


## Conceito: Charger Mode no Emulador

- O charger mode roda fora do Android, iniciado pelo init.
- Ele chama diretamente o binário /system/bin/charger em vez de iniciar o Zygote/SystemServer.
- No emulador, você pode “enganar” o init.rc para rodar só o charger, acelerando o ciclo de teste.


### Binário charger

Código: system/core/healthd/charger/
Para compilar só ele:
`m charger`
Resultado: out/target/product/<emulador>/system/bin/charger

### Assets da animação

Normalmente ficam em:

`system/core/healthd/images/`

ou overlays do device tree `(device/<vendor>/<codename>/charger/res/images/)`

Você pode trocar os PNGs e rebuildar só o charger.

###c Limitações no emulador

O emulador pode não emular carga real (bateria fixa).
Mas você pode simular nível de bateria

`adb shell dumpsys battery set level 50`

`adb shell dumpsys battery set status 2   # charging`



##Arquivos principais do charger mode
### Binário charger

- Local do código:
`system/core/healthd/charger/`

- Principais arquivos:

 - charger.cpp → lógica principal
 - healthd_mode_charger.cpp → loop e integração com minui
 - animation.cpp / animation.h → tratamento da sequência de imagens

- Build resultante:
`out/target/product/<device>/system/bin/charger`

### Biblioteca gráfica minui

- Local: system/core/minui/
- Usada para desenhar imagens no framebuffer (/dev/graphics/fb0).
- Trabalha com bitmaps simples (.png ou .raw).

### Imagens da animação

Dependem do device (AOSP puro ou vendor):

- AOSP base (genérico/emulador):
`system/core/healthd/images/`

- Device tree (vendor específico):
`device/<vendor>/<codename>/charger/res/images/`
Exemplo no Moto G100 seria algo como:
`device/motorola/nio/charger/res/images/`

Nomes comuns:

- battery_0.png, battery_10.png, ... battery_100.png → níveis da bateria
- charging.png ou frames charging_anim_0.png, charging_anim_1.png...

### Init scripts

- Arquivo principal: system/core/rootdir/init.rc
- Pode ter variantes: init.<device>.rc
- Ele é quem define se o sistema inicia o Android normal ou o charger:

on charger
    class_start charger

## Overlay

Overlay = substituir recursos sem mexer no código-fonte original.
Funciona igual a overlays de framework-res.

### Estrutura do overlay
No device tree:
`device/<vendor>/<codename>/overlay/frameworks/base/core/res/res/drawable/`
ou, no caso do charger:
`device/<vendor>/<codename>/charger/res/images/`

### Exemplo de substituição

Se você quiser mudar os PNGs de bateria:

- Crie device/<vendor>/<codename>/charger/res/images/
- Coloque seus arquivos lá, com mesmos nomes dos originais (battery_10.png, battery_20.png…).
- O build system vai usar os do overlay em vez dos do system/core/healthd/images/.

***

## O que é o Charger Mode

O Charger Mode é um modo especial de operação do Android que acontece quando o dispositivo está desligado e você conecta o carregador.
* O Android completo não é iniciado (nada de Zygote, SystemServer, serviços de apps).
* Apenas um ambiente mínimo de kernel + init + charger é carregado.
* A única função é mostrar a animação de carregamento da bateria e controlar energia básica.

### Como funciona o fluxo

1. Bootloader → Kernel
> * O bootloader detecta o carregador conectado.
> * Kernel Linux é iniciado.
1. Init
> * O processo init do Android sobe e executa scripts (init.rc).
> * Ele detecta que o device está em charger mode.
> * Em vez de iniciar o Android completo, chama:

> `/system/bin/charger`

### Binário charger

> * Local do código-fonte: system/core/healthd/charger/
> * Compilado em /system/bin/charger
> * Escrito em C/C++, usa:
   > * minui → biblioteca mínima para desenhar imagens no framebuffer.  
   > * healthd → serviço que lê dados de bateria via sysfs (/sys/class/power_supply/*).

### O que o charger faz

Lê:
  * battery/capacity → % da bateria
  * battery/status → Charging, Full, etc.

Desenha imagens no framebuffer:

  * Ícones de bateria (battery_10.png, battery_20.png…)
  * Ou uma animação customizada.

Atualiza periodicamente até o device ser ligado ou o cabo removido.


O Charger Mode é um mini-sistema dentro do Android, controlado pelo binário /system/bin/charger, que roda antes do Android completo subir e serve apenas para exibir a animação de carregamento enquanto o telefone está desligado.













