# Customizando a Rotação de Tela no AOSP via Gatilho Externo

Este documento detalha o processo de modificação do Android Open Source Project (AOSP) para permitir que a rotação da tela seja controlada por um gatilho externo (um comando `adb`), independentemente da configuração de "Rotação automática" do usuário.

## 1\. Objetivo

O objetivo principal é criar um mecanismo no AOSP que possa forçar a tela a rotacionar para uma orientação específica (0, 90, 180, ou 270 graus) e travar nessa posição. Esse mecanismo deve ignorar completamente a preferência do usuário e ser acionável por um evento de sistema, como uma `Intent` enviada via `adb`.

## 2\. Conceitos Iniciais e Exploração

### Modificação de Código-Fonte vs. Overlay (RRO)

No AOSP, existem duas formas principais de customização:

  * **Overlay (Runtime Resource Overlay - RRO):** Usado para substituir **recursos** (arquivos XML, imagens, cores, strings, etc.) em tempo de execução. É ideal para customizações de aparência e configuração, pois não exige a recompilação do código-fonte original. **Um overlay não pode adicionar ou alterar lógica de programação em arquivos `.java` ou `.kt`**.
  * **Modificação de Código-Fonte:** Necessária para alterar o comportamento fundamental do sistema, adicionando novas classes Java/Kotlin ou modificando a lógica de métodos existentes. Nosso objetivo requer este tipo de modificação.

### Análise de Classes

Inicialmente, a classe `RotationButtonController` foi considerada. No entanto, sua função é apenas gerenciar a *sugestão* de rotação que aparece na barra de navegação. A lógica central que governa a política de rotação reside na classe `com.android.internal.view.RotationPolicy`. É esta classe que nos fornece as APIs necessárias para controlar o travamento da rotação.

## 3\. Implementação Passo a Passo

A solução foi dividida em três partes:

1.  Criar uma classe controladora com a lógica de rotação.
2.  Integrar a nova classe ao sistema de build do AOSP.
3.  Criar um gatilho (`BroadcastReceiver`) para acionar a lógica remotamente.

### Passo 1: Criação da Lógica Central (`CustomRotationController.java`)

Criamos uma nova classe para encapsular a lógica de forçar a rotação. Isso mantém o código organizado e separado.

  * **Arquivo Criado:** `frameworks/base/services/core/java/com/android/server/CustomRotationController.java`

  * **Código-Fonte:**

    ```java
    package com.android.server;

    import android.content.Context;
    import android.util.Slog;
    import android.view.Surface;

    import com.android.internal.view.RotationPolicy;

    /**
     * Classe para controlar a rotação da tela programaticamente,
     * ignorando as configurações do usuário.
     */
    public class CustomRotationController {

        private static final String TAG = "CustomRotationController";

        /**
         * Força a rotação da tela para um ângulo específico e a trava nessa posição.
         *
         * @param context O contexto do sistema.
         * @param rotation A rotação desejada (Surface.ROTATION_0, _90, _180, _270).
         */
        public static void forceRotation(Context context, int rotation) {
            if (rotation < Surface.ROTATION_0 || rotation > Surface.ROTATION_270) {
                Slog.w(TAG, "Tentativa de rotacionar para um valor inválido: " + rotation);
                return;
            }

            Slog.d(TAG, "Forçando a rotação para " + rotation + " e travando.");
            
            // API chave que trava a tela em um ângulo específico.
            RotationPolicy.setRotationLockAtAngle(context, true, rotation);
        }

        /**
         * Libera a trava de rotação, fazendo o sistema voltar a obedecer
         * a configuração padrão do usuário.
         *
         * @param context O contexto do sistema.
         */
        public static void restoreDefaultRotationPolicy(Context context) {
            Slog.d(TAG, "Restaurando a política de rotação padrão do usuário.");
            
            // API que desativa o travamento de rotação.
            RotationPolicy.setRotationLock(context, false);
        }
    }
    ```

    > **Nota:** Durante a compilação, descobrimos que a versão do AOSP em uso possuía métodos em `RotationPolicy` com menos argumentos. As chamadas `setRotationLockAtAngle(..., "caller")` e `setRotationLock(..., "caller")` foram simplificadas para as versões acima, sem o argumento final de `String`.

### Passo 2: Integração com o Sistema de Build

Para que o compilador do AOSP encontre e inclua nossa nova classe, precisamos adicioná-la à "receita" de build do módulo `services.core`.

  * **Arquivo Modificado:** `frameworks/base/services/core/Android.bp`

  * **Modificação:** Na lista de arquivos fonte (`srcs: [ ... ]`), adicionamos a referência à nossa nova classe.

    ```diff
    srcs: [
        ...
    +   "java/com/android/server/CustomRotationController.java",
        ...
    ],
    ```

### Passo 3: Criação do Gatilho (`BroadcastReceiver`)

Para acionar a rotação, criamos um `BroadcastReceiver` que escuta por uma `Intent` customizada. Ele foi adicionado ao `SystemServer`, garantindo que esteja sempre ativo enquanto o Android estiver rodando.

  * **Arquivo Modificado:** `frameworks/base/services/java/com/android/server/SystemServer.java`

  * **Imports Adicionados:** No topo do arquivo, as seguintes declarações foram adicionadas:

    ```java
    import android.content.BroadcastReceiver;
    import android.content.Intent;
    import android.content.IntentFilter;
    import android.os.UserHandle;
    import android.view.Surface;
    ```

  * **Código Adicionado:** O trecho a seguir foi inserido dentro do método `startOtherServices()`.

    ```java
    try {
        Slog.i(TAG, "Registering Custom Rotation Receiver");

        IntentFilter filter = new IntentFilter("com.meu.device.ACTION_FORCE_ROTATE");
        Context systemContext = mSystemContext;

        // Registra o receiver para todos os usuários e o declara como "exportado"
        // para poder ser acionado pelo adb shell.
        systemContext.registerReceiverAsUser(new BroadcastReceiver() {
            @Override
            public void onReceive(Context context, Intent intent) {
                if ("com.meu.device.ACTION_FORCE_ROTATE".equals(intent.getAction())) {
                    // Pega o ângulo de rotação do extra da Intent.
                    int rotation = intent.getIntExtra("rotation_angle", Surface.ROTATION_0);
                    
                    // Chama nosso método para executar a rotação!
                    com.android.server.CustomRotationController.forceRotation(context, rotation);
                }
            }
        }, UserHandle.ALL, filter, null, null, Context.RECEIVER_EXPORTED);

    } catch (Exception e) {
        Slog.e(TAG, "Failed to register Custom Rotation Receiver", e);
    }
    ```

    > **Nota de Segurança:** O flag `Context.RECEIVER_EXPORTED` é **obrigatório** em versões recentes do Android. Sem ele, o sistema lança uma `SecurityException` ao tentar registrar um receiver que não é exclusivamente para broadcasts do sistema.

### Comandos de Teste via ADB

Os seguintes comandos `am broadcast` são usados para enviar a `Intent` que nosso receiver está escutando.

  * **Rotacionar para Retrato (0°):**
    ```bash
    adb shell am broadcast -a com.meu.device.ACTION_FORCE_ROTATE --ei rotation_angle 0
    ```
  * **Rotacionar para Paisagem (90°):**
    ```bash
    adb shell am broadcast -a com.meu.device.ACTION_FORCE_ROTATE --ei rotation_angle 1
    ```
  * **Rotacionar para Retrato Invertido (180°):**
    ```bash
    adb shell am broadcast -a com.meu.device.ACTION_FORCE_ROTATE --ei rotation_angle 2
    ```
  * **Rotacionar para Paisagem Invertida (270°):**
    ```bash
    adb shell am broadcast -a com.meu.device.ACTION_FORCE_ROTATE --ei rotation_angle 3
    ```

O valor do extra `rotation_angle` corresponde às constantes da classe `android.view.Surface` (`ROTATION_0` = 0, `ROTATION_90` = 1, etc.).
Claro, aqui está o parágrafo sobre depuração para adicionar à sua documentação.

-----

## 4\. Depuração e Verificação

Para verificar se as modificações estão funcionando corretamente ou para diagnosticar problemas, a principal ferramenta é o `logcat`.

### Verificando a Execução com `logcat`

Você pode filtrar as mensagens do `logcat` para monitorar nossas classes específicas em tempo real. As duas `TAG`s mais importantes são `SystemServer` (para o registro do receiver) e `CustomRotationController` (para a execução da rotação).

1.  **Monitorar o Registro do Receiver:** O registro acontece apenas uma vez, durante a inicialização do Android. Para visualizá-lo, reinicie o dispositivo e execute o seguinte comando imediatamente. Você deve ver a mensagem de sucesso "Registering Custom Rotation Receiver".

    ```bash
    # Filtra pela TAG e procura pela mensagem específica
    adb logcat | grep "Custom Rotation Receiver"
    ```

    Se aparecer a mensagem "Failed to register...", o `logcat` exibirá a exceção Java completa logo em seguida, informando o motivo da falha.

2.  **Monitorar o Gatilho de Rotação:** Para confirmar que seu comando `adb` está sendo recebido e a lógica de rotação está sendo acionada, filtre pela TAG da nossa classe controladora.

    ```bash
    # Filtra pela TAG específica do nosso controlador
    adb logcat -s "CustomRotationController"
    ```

    Após executar um dos comandos `adb shell am broadcast ...`, você deverá ver a mensagem "Forcing the rotation to X and locking." aparecer neste log, confirmando que o gatilho funcionou.