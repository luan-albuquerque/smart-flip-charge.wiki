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
