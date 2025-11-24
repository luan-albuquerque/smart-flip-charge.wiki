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



## 29/09/2025 - Dia 1 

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


## 01/10/2025 - Dia 2

**Presentes:** Gabriel, Nilton, Hellmut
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






## 03/10/2025 - Dia 3

**Presentes:** Luan, Hellmut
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



## 06/10/2025 - Dia 4

**Presentes:** Luan, Nilton, Gabriel, Alexandre, Hellmut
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


## 08/10/2025 - Dia 5

**Presentes:** Luan, Nilton, Gabriel, Alexandre, Hellmut

 - Teste de implementação no device


## 10/10/2025 - Dia 6

**Presentes:** Luan, Nilton, Gabriel, Alexandre, Hellmut

---

**Atividades  **
- Sincronização do Lineage OS
- Compilação bem sucedida da imagem do Lineage OS (Android 14)

---

**Problemas Encontrados**   
- Falha na compilação da imagem do Lineage OS devido a um aplicativo que não instalou corretamente, o **android_external_chromium-webview**. Tentar deletá-lo e sincronizar novamente ocasionava no mesmo erro. Mateus auxiliou indicando a cópia do apk manualmente, no próprio repositório [dele](https://github.com/LineageOS/android_external_chromium-webview).

---

**Screenshots  **

| Figura | Descrição | Imagem |
|:-------|:-----------|:-------|
| **1** | Repositório do **android_external_chromium-webview** que não instalou corretamente com a sincronização do repositório, ocasionando falha na compilação | ![Figura 1](https://github.com/user-attachments/assets/289dfd62-178d-437a-b158-74581ea1ac29) |
| **2** | Compilação bem sucedida | ![Figura 2](https://github.com/user-attachments/assets/cfceec39-e036-404c-aff0-3ab9420d1ab9) |

---

**Próximos Passos**  
- Subir imagem para Moto G100
- Tentar compilar alterações de rotação ou animação

---


## 13/10/2025 - Dia 7

**Presentes:** Suelen


## 15/10/2025 - Dia 8

**Presentes:** Luan, Nilton, Gabriel, Alexandre

---

**Atividades  **
- Pesquisa geral das classes disparadas durante um video no youtube.
- Tentativa falha de compilação da imagem do Lineage OS com alterações iniciais de rotação

---

**Registro de Pesquisa e Documentação  **
- https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/services/core/java/com/android/server/media/MediaSessionService.java;l=302;bpv=0;bpt=1
- a  função  void onSessionPlaybackStateChanged é disparada no inicio do video.
- log: 2025-10-10 19:14:34.771 1788-4683 MediaSessionService system_server D onSessionPlaybackStateChanged: record=com.google.android.youtube/YouTube playerlib/9 (userId=0) playbackState=PlaybackState 


**Problemas Encontrados**   
- Falha na compilação da imagem do Lineage OS devido a incompatibilidade de classes do AOSP puro e Lineage OS

---

**Screenshots  **

| Figura | Descrição | Imagem |
|:-------|:-----------|:-------|
| **1** | Falha de compilação com alterações iniciais de rotação | ![Figura 1](https://github.com/user-attachments/assets/934b81c6-00db-4946-b827-8d5f887a427b) |
| **2** | Problemas com estudos de rotação | ![Figura 2](https://github.com/user-attachments/assets/f92752c4-05c3-4772-b84f-8cb04dd34391) |
---

**Próximos Passos**  
- Estudos feito em arquivos do Lineage OS para adaptar código do AOSP para Lineage OS
- Entender se implementado a intent na funçao o device rotaciona.

---

## 17/10/2025 - Dia 9

**Presentes:** Luan, Nilton, Gabriel, Hellmut

 - Teste de implementação no device


## 20/10/2025 - Dia 10

**Presentes:**  



## 22/10/2025 - Dia 11 

**Presentes:** Luan, Suelen, Gabriel, Nilton  

---

**Atividades**  
- Continuidade do desenvolvimento da **animação de carregamento** do sistema.  
- Após o sucesso da modificação da **porcentagem de carregamento** no AOSP, realizada pela colega **Suelen**, iniciamos a implementação de novas funções para exibir informações adicionais na tela.  
- Criação da função `draw_header`, responsável por exibir o texto **"DevTitans2025"** no topo da tela.  
- Criação da função `draw_date`, responsável por exibir **data e hora** durante o carregamento.  
- Compilação e execução para teste das novas funções.  

---

**Problemas Encontrados**   
- Durante o teste, a **data e hora** foram exibidas, porém de forma **quebrada e desalinhada**, aparecendo na parte **superior direita** da tela (Figura 1).  
- O texto do **header (“DevTitans2025”)** não foi exibido.  
- Ainda não foi possível identificar a causa exata do problema de **posicionamento** nem da **ausência do texto** — podendo estar relacionada à forma de renderização da fonte ou à sequência de chamadas de desenho na tela.  
- Foi definido que, nas próximas aulas, será feita uma análise mais detalhada da função de renderização para entender o motivo do erro.  

---

**Screenshots **

| Figura | Descrição | Imagem |
|:-------|:-----------|:-------|
| **1** | Exibição incorreta da data no topo superior direito | ![Figura 1](https://github.com/user-attachments/assets/17586342-9bed-48c0-9d2c-6f00045df294) |

---

**Próximos Passos**  
- Ajustar o posicionamento da data e hora na tela de carregamento.  
- Verificar o motivo pelo qual o texto do `draw_header` não está sendo exibido.  
- Revisar a ordem de execução das funções de renderização (`draw_header`, `draw_date`, `draw_percent`).  
- Recompilar e testar novamente para validar as correções.  


## 29/10/2025 - Dia 12

**Presentes:** Luan, Suelen, Gabriel, Nilton  

---

**Atividades  **
- Investigação e ajuste da animação de carregamento  
- Testes de exibição de data e hora na tela inicial  
- Criação da função auxiliar `draw_version` para exibição de versão  

---

**Problemas Encontrados**   
- Ao tentar ajustar a **data e hora**, identificamos que a **fonte utilizada na tela de carregamento** era específica para exibição de **percentual** (Figura 1).  
- Suspeitamos que o texto esperado no **header** — originalmente exibido pela função `draw_header` (“DevTitans2025/1”) — estava sendo renderizado incorretamente, mostrando apenas os números (“2025 1”), conforme Figura 2.  
- Durante os testes, observamos que a função `draw_percent`, responsável por renderizar o percentual de carregamento, era executada **por último** (Figura 3).  
  - Acreditamos que isso impedia o cálculo correto das variáveis de posicionamento da data, que deveria aparecer logo abaixo do percentual.  
- Após ajustar a ordem de execução e recompilar, obtivemos sucesso na exibição da **data** (Figura 4).  
  - No entanto, o **header** ainda não foi exibido corretamente.  
- Investigando as fontes de texto, identificamos a possibilidade de criar textos com o uso de **`sys_font`**.  
  - Dessa forma, foi criada a nova função `draw_version`, que deverá resolver o problema.  
- Há também a suspeita de que **compilações rápidas** não estejam aplicando modificações simples, o que motivou a criação dessa função auxiliar (Figura 5).  
- O teste final foi adiado para o dia **31/10/2025**, devido à demora no processo de compilação e ao encerramento da aula.  

---

**Screenshots  **

| Figura | Descrição | Imagem |
|:-------|:-----------|:-------|
| **1** | Fonte utilizada apenas para percentual | ![Figura 1](https://github.com/user-attachments/assets/21106d11-7136-4290-8af4-80bfb07bfa55) |
| **2** | Texto do header exibido incorretamente (“2025 1”) | ![Figura 2](https://github.com/user-attachments/assets/17586342-9bed-48c0-9d2c-6f00045df294) |
| **3** | Execução final da função `draw_percent` | ![Figura 3](https://github.com/user-attachments/assets/ca77af1b-62ec-45f1-8837-e8c09cd048a0) |
| **4** | Data exibida corretamente após compilação | ![Figura 4](https://github.com/user-attachments/assets/702c21bf-8144-40fb-ae22-32dd1ace94c1) |
| **5** | Implementação da função `draw_version` | ![Figura 5](https://github.com/user-attachments/assets/c64aaa17-3ea3-4809-901a-82a806174673) |

---

**Próximos Passos**  
- Testar a função `draw_version` na próxima compilação (31/10/2025)  
- Validar a exibição simultânea do **header**, **data** e **hora**  
- Confirmar se o uso de **`sys_font`** corrige a renderização dos textos  

---

 ## 07/11/2025 - Dia 13

**Presentes:** Gabriel

---

**Atividades  **
- Atualização do diário de desenvolvimento de dias pouco detalhados (dia 10 e 15 de outubro)
- Revisão do código e implementações recentes da animação, pós apresentação parcial
- Avaliação dos requisitos para implementação de versão e temperatura na animação

**NILTON**

**Atividades:**

* implementação do trigger dado a classe encontrada: https://cs.android.com/android/platform/superproject/+/android-latest-release:frameworks/base/services/core/java/com/android/server/media/metrics/MediaMetricsManagerService.java?q=MediaMetricsManagerService&ss=android%2Fplatform%2Fsuperproject

---

**Problemas Encontrados**   
- Só um integrante da equipe disponível e presente

---

**Próximos Passos**  
- Os próximos passos do dia 29 ainda são os próximos passos.
---

## 14/11/2025

**Presentes:** Gabriel, Hellmut

 - Teste bem sucedido do intent de rotação enquanto no modo retrato, e instalação de app de vídeo. Falta somente o trigger.

**NILTON**

**Atividades:**

* Tirar duvidas se a versão do android dispara classes diferentes em um aplicativo de video.

## 17/11/2025

**Presentes:** Alexandre, Gabriel e Suelen

 - Hoje tivemos vários diálogos sobre a implementação e alguns descartes da aplicação, uma é a saída da da temperatura da tela, e outra pode ser a saída da data.
 - Descoberto o arquivo exato da fonte utilizada na animação de carregamento, e que o seu formato é duas linhas de ascii, na ordem. Serão adicionadas novos chars e a fonte atual será substituida para customização.
 

## 19/11/2025

**Presentes:** Luan e Gabriel

 - Foi feito um novo arquivo de percent_font.png, com a nova fonte e novos chars, porém ao subir imagem, a imagem fica toda preta, como se o processo que lê o png tivesse falhado. Claramente não é o tamanho, pois isso foi averiguado. Talvez o formato da foto feita pelo GIMP.

**NILTON**

**Atividades:**

* Teste no dispositivo se rotaciona com a intent disparada.

## 

## 21/11/2025

**Presentes:** Gabriel, Hellmut

 - Removida camada de transparência do novo percent_font.png, fonte utilizada na animação de pré-boot. Agora a fonte tem um novo e belo visual.

**NILTON**

**Atividades:**

* Teste no dispositivo do trigger dado o appvideo

## 