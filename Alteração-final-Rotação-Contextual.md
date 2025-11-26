#  Rotação de Tela no AOSP

Esta documentação descreve a implementação de uma funcionalidade no AOSP para permitir que o sistema aceite automaticamente as sugestões de rotação de tela. A funcionalidade é controlada por uma flag em `Settings.System` (`auto_accept_rotation_suggestion`) que pode ser ativada ou desativada dinamicamente.

## 1\. Implementação Final

A implementação é dividida em dois arquivos principais: `SystemServer.java` (para receber o comando) e `RotationButtonController.java` (para executar a ação).

### 1.1 `frameworks/base/services/java/com/android/server/SystemServer.java`

No método `startOtherServices()`, inserimos um `BroadcastReceiver` que escuta por uma `Intent` customizada. Este receiver é responsável por alterar a configuração `Settings.System` para o usuário correto.

**Código para inserir em `startOtherServices()`:**

```java
// ... dentro de startOtherServices(), após a inicialização de mPowerManagerService ...

/*
 * INÍCIO DA IMPLEMENTAÇÃO CUSTOMIZADA: Auto-aceite de rotação
 * Registra um BroadcastReceiver para ouvir um Intent e alterar
 * a configuração de auto-aceite de rotação.
 */
try {
    Slog.i(TAG, "Registrando Custom Rotation Receiver");

    // Define o filtro de Intent para nosso gatilho
    IntentFilter filter = new IntentFilter("com.meu.device.ACTION_ROTATION_SUGGESTION");

    // Pega o contexto do sistema
    Context systemContext = mSystemContext;

    // Cria e registra o receiver
    systemContext.registerReceiverAsUser(new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
            if ("com.meu.device.ACTION_ROTATION_SUGGESTION".equals(intent.getAction())) {

                boolean shouldEnable = intent.getBooleanExtra("enable", false);
                int settingValue = shouldEnable ? 1 : 0;

                // PONTO CRÍTICO: Obter o ID do usuário ATUALMENTE em primeiro plano
                int currentUserId = mActivityManagerService.getCurrentUserId();

                Log.i(TAG, "Recebido ACTION_ROTATION_SUGGESTION. Definindo valor "
                        + settingValue + " para User: " + currentUserId);

                // Escreve a configuração PARA ESSE USUÁRIO
                Settings.System.putIntForUser(context.getContentResolver(),
                        "auto_accept_rotation_suggestion",
                        settingValue,
                        currentUserId);
            }
        }
    }, UserHandle.ALL, filter, null, null, Context.RECEIVER_EXPORTED);

} catch (Exception e) {
    Slog.e(TAG, "Falha ao registrar Custom Rotation Receiver", e);
}
/* FIM DA IMPLEMENTAÇÃO CUSTOMIZADA */
```

### 1.2 `frameworks/base/packages/SystemUI/shared/src/com/android/systemui/shared/rotation/RotationButtonController.java`

Este arquivo é modificado para:

1.  Observar a mudança na flag `Settings.System`.
2.  Agir sobre a sugestão de rotação se a flag estiver ativa.

**1. Adicionar Variáveis de Classe:**

```java
// ...
public class RotationButtonController {

    private static final String TAG = "RotationButtonController";
    // ...

    // Flag para nossa nova configuração
    private static final String AUTO_ACCEPT_SETTING_NAME = "auto_accept_rotation_suggestion";
    private boolean mAutoAcceptSuggestion = false;
    private SettingsObserver mSettingsObserver;
    
// ...
```

**2. Adicionar o `SettingsObserver` (como classe interna):**

```java
// ... dentro da classe RotationButtonController, no final do arquivo ...

    /**
     * Observador que escuta mudanças na nossa flag de auto-aceite.
     */
    private class SettingsObserver extends ContentObserver {
        private final Uri mUri = Settings.System.getUriFor(AUTO_ACCEPT_SETTING_NAME);

        SettingsObserver(Handler handler) {
            super(handler);
        }

        public void register() {
            // Registra para escutar mudanças de TODOS os usuários
            mContext.getContentResolver().registerContentObserver(
                    mUri, false, this, UserHandle.USER_ALL);
        }

        public void unregister() {
            mContext.getContentResolver().unregisterContentObserver(this);
        }

        @Override
        public void onChange(boolean selfChange, Uri uri) {
            ContentResolver r = mContext.getContentResolver();
            
            // Lê o valor para o USUÁRIO ATUAL (que é o usuário do SystemUI)
            int value = Settings.System.getIntForUser(r,
                    AUTO_ACCEPT_SETTING_NAME, 0, UserHandle.USER_CURRENT);
            
            mAutoAcceptSuggestion = (value == 1);
            
            Log.i(TAG, "SettingsObserver: mAutoAcceptSuggestion atualizado para " + mAutoAcceptSuggestion);
        }
    }
```

**3. Modificar o Construtor `RotationButtonController()`:**

O registro do observer *precisa* ser feito no construtor, pois o método `init()` não é chamado em dispositivos móveis (apenas em tablets/taskbar).

```java
//
    public RotationButtonController(Context context,
        @ColorInt int lightIconColor, @ColorInt int darkIconColor,
        // ... (outros argumentos) ...
        Supplier<Integer> windowRotationProvider) {

        mContext = context;
        mLightIconColor = lightIconColor;
        mDarkIconColor = darkIconColor;
        // ... (restante das atribuições) ...

        mAccessibilityManager = AccessibilityManager.getInstance(context);
        mTaskStackListener = new TaskStackListenerImpl();
        mWindowRotationProvider = windowRotationProvider;

        mBgExecutor = context.getMainExecutor();
        
        // Inicializa o observer
        mSettingsObserver = new SettingsObserver(mMainThreadHandler);

        /*
         * INÍCIO DA MODIFICAÇÃO: Registrar o observer no construtor
         * O método init() não é chamado em telefones, apenas em modo taskbar.
         * O construtor sempre é chamado.
         */
        Log.i(TAG, "SettingsObserver: Registrando observer a partir do CONSTRUTOR.");
        mSettingsObserver.register();
        mSettingsObserver.onChange(false, null); // Força a primeira leitura do valor
        /* FIM DA MODIFICAÇÃO */
    }
```

**4. Modificar o método `onDestroy()` :**

Para evitar memory leaks, devemos desregistrar o observer quando o controlador for destruído.

```java
    public void onDestroy() {
        unregisterListeners();
        
        // Adiciona esta linha
        mSettingsObserver.unregister();
    }
```

**5. Modificar o método `onRotationProposal()`:**

Este é o coração da lógica. Quando o sistema sugere uma rotação, verificamos nossa flag.

```java
//
    public void onRotationProposal(int rotation, boolean isValid) {

        /*
         * INÍCIO DA MODIFICAÇÃO: Verificar a flag de auto-aceite
         * Se mAutoAcceptSuggestion for true, pulamos a exibição do botão
         * e aceitamos a rotação diretamente.
         */
        if (mAutoAcceptSuggestion) {
            Log.i(TAG, "Auto-aceite: Rotacionando automaticamente para " + rotation);
            
            // Aceita a rotação sugerida
            setRotationLockedAtAngle(mLastRotationSuggestion,"string");
            
            // Log o evento
            mUiEventLogger.log(RotationButtonEvent.ROTATION_SUGGESTION_ACCEPTED);
            
            setRotateSuggestionButtonState(false /* visible */);
            
            return; 
        }
        /* FIM DA MODIFICAÇÃO */


        if (canShowRotationButton()) {
            // O código original continua aqui...
            showAndLogRotationSuggestion();
        } else {
            // ...
        }
    }
```

-----

## 2\. Imports Necessários

Certifique-se de que estes imports estão presentes nos respectivos arquivos.

### Em `SystemServer.java`:


```java
import android.util.Log;
import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;
import android.content.IntentFilter;
import android.os.UserHandle;
import android.provider.Settings;
```

### Em `RotationButtonController.java`:

```java
import android.util.Log;
import android.content.ContentResolver;
import android.database.ContentObserver;
import android.net.Uri;
import android.os.UserHandle;
import android.provider.Settings;
import android.os.Handler; 
```

-----

## 3\. 🐛 Depuração e Erros Encontrados

Durante a implementação, encontramos dois problemas principais que impediram o funcionamento inicial.

### Erro 1: Incompatibilidade de Usuário (SystemServer vs. SystemUI)

  * **Problema:** O `SystemServer` (que recebia nosso broadcast) é executado como **Usuário 0 (Dono)**. O `RotationButtonController` (que está no SystemUI) é executado como o **Usuário Atual em Primeiro Plano** (por exemplo, Usuário 10, 11, etc.).
  * **Explicação:** A primeira versão do `SystemServer` usava `Settings.System.putInt(...)`, que escrevia a configuração **apenas para o Usuário 0**. O `RotationButtonController` tentava ler a configuração do **Usuário 10** (com `UserHandle.USER_CURRENT`) e, como não encontrava, o valor era sempre `0` (desligado).
  * **Resolução:** A solução foi instruir o `SystemServer` a escrever a configuração para o usuário correto.
    1.  Obtivemos o `mActivityManagerService` (que já é um campo de classe no `SystemServer`).
    2.  Usamos `mActivityManagerService.getCurrentUserId()` para obter o ID do usuário em primeiro plano (ex: `10`).
    3.  Substituímos `putInt` por `Settings.System.putIntForUser(...)`, passando o ID do usuário obtido.

### Erro 2: `SettingsObserver` Não Registrado em Celulares

  * **Problema:** Após corrigir o Erro 1, o `RotationButtonController` ainda não lia a mudança de configuração. Nossos logs de depuração mostraram que o `SettingsObserver` nunca era registrado.
  * **Explicação:** O código original colocava `mSettingsObserver.register()` dentro do método `init()`. Descobrimos que o método `init()` **só é chamado** em dispositivos que usam a **Taskbar** (como tablets ou modo desktop). Em celulares comuns, esse método nunca é executado.
  * **Resolução:** Movemos a lógica de registro do observer (as linhas `mSettingsObserver.register()` e `mSettingsObserver.onChange(false, null)`) do método `init()` para o final do **construtor** da classe `RotationButtonController`. O construtor é garantido de ser chamado sempre que a classe é criada, resolvendo o problema.

-----

## 4\. Comandos de Teste e Depuração

Use estes comandos `adb` para testar e depurar a funcionalidade.

### 4.1 Testando o `BroadcastReceiver` (SystemServer)

Use este comando para simular o `Intent` que seu app ou serviço enviaria.

  * **Para ATIVAR:**
    ```bash
    adb shell am broadcast -a "com.meu.device.ACTION_ROTATION_SUGGESTION" --ez "enable" true
    ```
  * **Para DESATIVAR:**
    ```bash
    adb shell am broadcast -a "com.meu.device.ACTION_ROTATION_SUGGESTION" --ez "enable" false
    ```


### 4.2 Monitorando os Logs

Use este comando para ver **apenas** os logs :

```bash
adb logcat -c && adb logcat -s SystemServer:i RotationButtonController:i
```