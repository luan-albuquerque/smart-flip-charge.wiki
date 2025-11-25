
# Documentação Técnica: Trigger 3 - Detecção via Estado de Mídia (MediaSession)

## 1\. Visão Geral

Este método de interceptação foca na **Lógica de Mídia do Android**. Ele monitora a pilha de sessões de mídia (`MediaSessionStack`) para identificar quando o VLC assume o controle do áudio/vídeo e entra efetivamente no estado de reprodução ativa.

Este gatilho baseia-se na observação do seguinte log do sistema:

> `I MediaSessionStack: onPlaybackStateChanged - Pushing session to top | record: org.videolan.vlc/VLC/6 (userId=0)`

<img width="753" height="517" alt="image" src="https://github.com/user-attachments/assets/f34f0e78-6c76-48b5-8583-2cca44ea0a70" />


## 2\. Localização da Modificação

A alteração deve ser realizada no componente que gerencia a prioridade das aplicações de mídia no *System Server*.

  * **Caminho do Arquivo:** `frameworks/base/services/core/java/com/android/server/media/MediaSessionStack.java`
  * **Classe Alvo:** `com.android.server.media.MediaSessionStack`
  * **Método Alvo:** `onPlaybackStateChanged`


## 3\. Código de Implementação

Insira o código abaixo dentro do método `onPlaybackStateChanged`, preferencialmente logo no início ou antes da lógica de log original.

### Imports Necessários

```java
import android.content.Intent;
import android.os.UserHandle;
import android.app.ActivityThread; 
import android.media.session.PlaybackState;
import android.util.Slog;
```

### Snippet de Código (Hook)

```java
// =========================================================================
// [INÍCIO] Modificação AOSP - Trigger 3 (Media Session)
// =========================================================================

// "record" é o objeto MediaSessionRecord passado como argumento no método
if (record != null && "org.videolan.vlc".equals(record.getPackageName())) {
    
    // Obtém o estado atual da reprodução (Play, Pause, Stop, Buffering)
    PlaybackState state = record.getPlaybackState();
    
    // Verifica se o estado é "TOCANDO" (Playing)
    // Isso evita disparar a rotação se o usuário apenas pausar o vídeo
    if (state != null && state.getState() == PlaybackState.STATE_PLAYING) {
        
        Slog.i("Trigger_3", "VLC iniciou reprodução (MediaSession). Disparando Intent.");

        // Configuração da Intent (Igual ao Trigger 1)
        Intent rotationIntent = new Intent("com.meu.device.ACTION_ROTATION_SUGGESTION");
        rotationIntent.putExtra("enable", true);
        rotationIntent.addFlags(Intent.FLAG_RECEIVER_INCLUDE_BACKGROUND);

        // Como MediaSessionStack é uma classe lógica e pode não ter o 'mContext' acessível
        // facilmente dependendo da versão do Android, usamos o ActivityThread para pegar
        // o contexto da aplicação do sistema.
        if (ActivityThread.currentApplication() != null) {
             ActivityThread.currentApplication().sendBroadcastAsUser(rotationIntent, UserHandle.ALL);
        } else {
             Slog.w("Trigger_3", "Falha: Contexto de sistema nulo.");
        }
    }
}

// =========================================================================
// [FIM] Modificação AOSP
// =========================================================================
```

