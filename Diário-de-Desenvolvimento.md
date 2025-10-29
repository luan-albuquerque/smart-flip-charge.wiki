## 24/09/2024 - Aula 1 ( Modelo Exemplar )
**Presentes:** João, Maria, Pedro
**Atividades:**
- Configuração inicial do ambiente
- Tentativa de build do LineageOS
- Problemas com dependências do Android
**Problemas encontrados:**
- Erro de compilação na linha 234 do makefile
- Falta de espaço em disco (solucionado limpando ~/aosp/out)
**Screenshots:**
![Erro de compilação](images/erro-build-240924.png)
![Terminal após limpeza](images/terminal-limpo.png)
**Próximos passos:**
- Tentar build novamente após instalar dependência X
- Pesquisar sobre erro Y no fórum oficial



## 29/09/2024 - Dia 1 

**Presentes:**  

* Luan Albuquerque

**Atividades:**

* Pesquisa Geral sobre a animação, manipulação do binário charger, como funcionar o binário charger, o processo do framebuffer com o minui.

**Problemas encontrados:**

**Screenshots:**

![Registro de Pesquisa e Documentação](https://github.com/user-attachments/assets/2807bb13-ec2b-4784-8321-da06d6be1fc2)

**Próximos passos:**
- Realizar modificações mínimas para testar a manipulação do charger no aosp e ver como ele vai reagir no emulador


**NILTON**

**Atividades:**

* Pesquisa Geral como funciona a rotacao no AOSP.

**Problemas encontrados:**

**Screenshots:**

![Registro de Pesquisa e Documentação]()
- https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/services/core/java/com/android/server/policy/PhoneWindowManager.java?q=phonewindowmanager

**Próximos passos:**
- Entender se o arquivo suspeito encontrado na primeira pesquisa faz o comportamento de rotacao.


## 01/09/2024 - Dia 2

**Presentes:** Gabriel, Nilton
**Atividades:**
- Configuração inicial do ambiente
- Tentativa de build do LineageOS
- Compilação no MOTO G100
- tentativa de rotacao fazendo o over


**Problemas encontrados:**

**Screenshots:**

**Próximos passos:**


**NILTON**

**Atividades:**

* Tentativa de fazer overlay do arquivo para testar a mudanca de comportamento no AOSP na nova classe encontrada pelo logcat interagindo com o botao de rotacao RotationButtonController

**Problemas encontrados:**
- nao e possivel fazer overlay e preciso alterar diretamente no AOSP.

**Screenshots:**

![Registro de Pesquisa e Documentação]()
- https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/packages/SystemUI/shared/src/com/android/systemui/shared/rotation/RotationButtonController.java?q=rotationbuttoncontroller

**Próximos passos:**
- Entender se ha mudanca de comportamento.






## 03/09/2024 - Dia 3

**Presentes:** Luan
**Atividades:**


**Problemas encontrados:**

**Screenshots:**

**Próximos passos:**

**NILTON**

**Atividades:**

* Alterando diretamento no AOSP os arquivo RotationButtonController , RotationButton , RotationPolicyUtil e tentando compreender a funcao de cada classe.

**Problemas encontrados:**
- as tentativas de alteracoes de comportamento nao foram o suficiente pois o simulador nao tem nenhum app que de fato rotaciona dificultando o debug.

**Screenshots:**

![Registro de Pesquisa e Documentação]()
- https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/packages/SystemUI/shared/src/com/android/systemui/shared/rotation/RotationPolicyUtil.kt
- https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/packages/SystemUI/shared/src/com/android/systemui/shared/rotation/RotationButton.java
- https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/packages/SystemUI/shared/src/com/android/systemui/shared/rotation/RotationButtonController.java

**Próximos passos:**
- Buscar as funcoes que alteram o comportamento do dispositivo em relacao a rotacao.



## 06/09/2024 - Dia 4

**Presentes:** Luan, Nilton, Gabriel, Alexsandre
**Atividades:**
- Modificar e Realizar testes de Binário Charger
   - Crie uma nova função utilizando ferramentas do minui gr_text para exibir dados de texto ao carregar
- Emular carregamento no emulador 
   * Foi usado adb shell
- Validar Aplicação de Rotação Contextual


**Problemas encontrados:**

- Não conseguimos realizar a consulta de LOGs com celular desligado
   -> Solução: ( Matheus ajudou com comando: emulador -verbose -kernel-show )

**Screenshots:**

![WhatsApp Image 2025-10-06 at 23 24 33 (3)](https://github.com/user-attachments/assets/c6675311-232c-4cfe-b2f9-f1079211280a)
![WhatsApp Image 2025-10-06 at 23 24 33 (2)](https://github.com/user-attachments/assets/6787ebe4-8bf2-4d92-97f1-42093015c356)
![WhatsApp Image 2025-10-06 at 23 24 33 (1)](https://github.com/user-attachments/assets/431dab18-7cfa-46a5-9878-089fcda3e36d)


**Próximos passos:**



**NILTON**

**Atividades:**

* Pesquisa Geral como funciona a rotacao no AOSP e dado o arquivo encontrado tentar disparar por uma intent o evento de rotacao encontrado na classe RotationPolicy, que possui os metodos de rotacao.

**Problemas encontrados:**

**Screenshots:**

![Registro de Pesquisa e Documentação]()
- https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/com/android/internal/view/RotationPolicy.java;drc=61197364367c9e404c7da6900658f1b16c42d0da;l=40

**Próximos passos:**
- testar se no dispositivo real a rotacao funciona ao ser disparado por uma intent no service do sistema.


-


## 08/10/2024 - Dia 5

**Presentes:** Luan, Nilton, Gabriel, Alexsandre

 - Teste de implementação no device


## 10/10/2024 - Dia 6

**Presentes:** Luan, Nilton, Gabriel, Alexsandre

 - Teste de implementação no device


## 13/09/2024 - Dia 7

**Presentes:** Suelen


## 15/10/2024 - Dia 8

**Presentes:** Luan, Nilton, Gabriel, Alexsandre


**NILTON**

**Atividades:**

* Pesquisa Geral das classes disparadas durante um video no youtube.

**Problemas encontrados:**

**Screenshots:**
<img width="650" height="533" alt="image" src="https://github.com/user-attachments/assets/f92752c4-05c3-4772-b84f-8cb04dd34391" />

![Registro de Pesquisa e Documentação]()
- https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/services/core/java/com/android/server/media/MediaSessionService.java;l=302;bpv=0;bpt=1

- a  função  void onSessionPlaybackStateChanged é disparada no inicio do video.
- log: 2025-10-10 19:14:34.771 1788-4683 MediaSessionService system_server D onSessionPlaybackStateChanged: record=com.google.android.youtube/YouTube playerlib/9 (userId=0) playbackState=PlaybackState 



**Próximos passos:**
- Entender se implementado a intent na funçao o device rotaciona.


## 17/10/2024 - Dia 9

**Presentes:** Luan, Nilton, Gabriel, 

 - Teste de implementação no device


## 20/10/2024 - Dia 10

**Presentes:**  



## 22/10/2024 - Dia 9

**Presentes:** Luan, Suelen, Alexandre, Nilton

 - ### Animação de Carregamento
   - Após o sucesso de modificar a porcentagem de carregamento no AOSP pela nossa colega Suelen, foi realizado a adição de um Texto Comum "DevTitans2025" e Data e Hora.
   
 
 

