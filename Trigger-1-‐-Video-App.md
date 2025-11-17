# Detecção de App de Mídia e Gatilho de Rotação

> O objetivo desta modificação é monitorar o AOSP para detectar quando um aplicativo de vídeo específico (neste exemplo, `com.example.videoapp`) inicia a reprodução de mídia. Ao detectar o app, o sistema dispara um *broadcast Intent* customizado (`com.meu.device.ACTION_ROTATION_SUGGESTION`), que pode ser usado por outros componentes do sistema para reagir a esse evento.

-----

## 📄 Arquivo Modificado

Toda a lógica é implementada dentro do `system_server`, no seguinte arquivo:

```java
frameworks/base/services/core/java/com/android/server/media/metrics/MediaMetricsManagerService.java
```

-----

## ⚙️ Como Funciona o Gatilho

O `MediaMetricsManagerService` é um serviço de sistema que recebe eventos de telemetria de todos os aplicativos de mídia (como YouTube, Netflix, etc.) quando eles iniciam uma reprodução, pausam, trocam de faixa, etc.

Nós modificamos o método `private int loggingLevel()`, que atua como um "porteiro" para todos esses eventos.

1.  Um aplicativo (`com.example.videoapp`) inicia a reprodução de um vídeo.
2.  O app chama um método (ex: `reportPlaybackStateEvent`) para reportar a métrica ao sistema.
3.  Internamente, o `MediaMetricsManagerService` chama o método `loggingLevel()` para decidir se deve registrar esse evento.
4.  Dentro de `loggingLevel()`, o sistema já identifica o `uid` e o nome do pacote (`PackageName`) do aplicativo que fez a chamada.
5.  **É neste ponto que inserimos nosso código:**
      * Verificamos se o nome do pacote é `com.example.videoapp`.
      * Se for, nós criamos e disparamos a `Intent` de broadcast `com.meu.device.ACTION_ROTATION_SUGGESTION` em nome do sistema.

-----

## 🛠️ Implementação do Código

### 1\. Adicionar Imports

No topo do arquivo `MediaMetricsManagerService.java`, adicione os seguintes *imports*:

```java
import android.content.Intent;
import android.os.UserHandle;
```

### 2\. Modificar o Método `loggingLevel()`

Localize o método (por volta da linha 708) e adicione o bloco de código logo após o `PackageManager` obter os nomes dos pacotes.

```java
// ... código original do método
        private int loggingLevel() {
            synchronized (mLock) {
                int uid = Binder.getCallingUid();

                // ... código original ...

                PackageManager pm = getContext().getPackageManager();
                String[] packages = pm.getPackagesForUid(uid);
                
                //
                // <<< INÍCIO DA MODIFICAÇÃO >>>
                //
                if (packages != null) {
                    for (String pkgName : packages) {
                        if ("com.example.videoapp".equals(pkgName)) {
                            // Encontramos o app! Disparar o broadcast.
                            Slog.d(TAG, "Trigger_1: " + pkgName + " detectado. Disparando ACTION_ROTATION_SUGGESTION.");

                            Intent intent = new Intent("com.meu.device.ACTION_ROTATION_SUGGESTION");
                            intent.putExtra("enable", true);

                            // Precisamos enviar o broadcast como o usuário correto.
                            UserHandle user = UserHandle.getUserHandleForUid(uid);

                            // Limpamos a identidade do chamador para usar permissões de sistema
                            final long identity = Binder.clearCallingIdentity();
                            try {
                                mContext.sendBroadcastAsUser(intent, user);
                            } finally {
                                // Restauramos a identidade original
                                Binder.restoreCallingIdentity(identity);
                            }
                            // App encontrado, podemos sair do loop
                            break;
                        }
                    }
                }
                // <<< FIM DA MODIFICAÇÃO >>>
                //

                /* Código original continua... */
                if (packages == null || packages.length == 0) {
                    Slog.d(TAG, "empty package from uid " + uid);
                // ... resto do método
```

-----

## 🔬 Como Testar

Após compilar e instalar a *build* do AOSP no dispositivo:

1.  Abra o `logcat` e filtre pela tag do nosso log:

    ```sh
    adb logcat | grep "Trigger_1"
    ```

2.  Abra o aplicativo `com.example.videoapp`.

3.  Inicie a reprodução de qualquer vídeo.

4.  No momento em que o vídeo começar, você deverá ver a seguinte saída no `logcat`:

    ```
    D MediaMetricsManagerService: Trigger_1: com.example.videoapp detectado. Disparando ACTION_ROTATION_SUGGESTION.
    ```

5.  Para confirmar que o *broadcast* foi enviado, você também pode filtrar pelo `ActivityManager` (que registra todos os *broadcasts*):

    ```sh
    adb logcat | grep "am_broadcast"
    ```