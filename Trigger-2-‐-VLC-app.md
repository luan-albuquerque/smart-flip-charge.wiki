# Documentação: Interceptação de Reprodução de Vídeo no AOSP

## LOG ANALISADO

```
11-24 13:02:00.421  1588  2334 I ActivityTaskManager: START u0 {act=org.videolan.vlc.gui.video.PLAY_FROM_VIDEOGRID flg=0x10000000 cmp=org.videolan.vlc/.gui.video.VideoPlayerActivity (has extras)} with LAUNCH_SINGLE_TASK from uid 10194 (BAL_ALLOW_VISIBLE_WINDOW) result code=0
```

## 1\. Objetivo

O objetivo desta modificação no Android Open Source Project (AOSP) é detectar o momento exato em que o usuário inicia a reprodução de um vídeo no aplicativo **VLC for Android**.

Ao detectar este evento, o sistema dispara um *Broadcast Intent* personalizado (`com.meu.device.ACTION_ROTATION_SUGGESTION`) contendo um parâmetro booleano (`enable = true`).

## 2\. Componente Alvo

A interceptação é realizada no nível do *System Server*, gerenciando o início de todas as Activities do sistema.

  * **Arquivo:** `frameworks/base/services/core/java/com/android/server/wm/ActivityStarter.java`
  * **Classe:** `ActivityStarter`
  * **Método:** `executeRequest` (Nota: pode variar ligeiramente dependendo da versão do Android).

**Por que ActivityStarter?**
Esta classe é o ponto central para o lançamento de aplicativos. Interceptar aqui garante a detecção da intenção do usuário de abrir o player (`VideoPlayerActivity`) antes da renderização, assegurando baixa latência na resposta de rotação.

## 3\. Implementação

### Imports Necessários

Adicione os seguintes imports no topo do arquivo `ActivityStarter.java`, caso ainda não existam:

```java
import android.content.Intent;
import android.os.UserHandle;
import android.util.Slog;
```

### Inserção do Código (Hook)

Para garantir que a verificação ocorra somente após o sistema ter identificado qual aplicativo será aberto, o código deve ser inserido **imediatamente após** o trecho onde a atividade é resolvida (`resolveActivity`).

Localize o seguinte bloco no método `executeRequest`:

```java
if (mRequest.activityInfo == null) {
    mRequest.resolveActivity(mSupervisor);
}
```

**Insira o código abaixo logo após o fechamento da chave `}` do bloco acima:**

```java
// =========================================================================
// INÍCIO MODIFICAÇÃO - PROJETO UNIVERSITÁRIO (Detecção de Vídeo VLC)
// =========================================================================

// Verifica se a Intent possui um componente alvo definido após o resolveActivity
if (mRequest.intent != null && mRequest.intent.getComponent() != null) {
    String targetPackage = mRequest.intent.getComponent().getPackageName();
    String targetClass = mRequest.intent.getComponent().getClassName();

    // Definição do alvo: VLC Player Activity
    final String VLC_PACKAGE = "org.videolan.vlc";
    final String VLC_ACTIVITY = "org.videolan.vlc.gui.video.VideoPlayerActivity";

    if (VLC_PACKAGE.equals(targetPackage) && VLC_ACTIVITY.equals(targetClass)) {
        
        // Log para depuração via Logcat
        Slog.i("Trigger_2", "VLC Player detectado. Disparando sugestão de rotação.");

        Intent rotationIntent = new Intent("com.meu.device.ACTION_ROTATION_SUGGESTION");

        rotationIntent.putExtra("enable", true);

        // 3. Disparo do Broadcast:
        // Envia para todos os usuários (UserHandle.ALL) para garantir que o sistema receba.
        // O ActivityStarter roda no contexto do sistema, possuindo permissões privilegiadas.
        mService.mContext.sendBroadcastAsUser(rotationIntent, UserHandle.ALL);
    }
}
// =========================================================================
// FIM MODIFICAÇÃO
// =========================================================================
```