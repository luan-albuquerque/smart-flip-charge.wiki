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


**Problemas encontrados:**

**Screenshots:**

**Próximos passos:**







## 03/09/2024 - Dia 3

**Presentes:** Luan
**Atividades:**


**Problemas encontrados:**

**Screenshots:**

**Próximos passos:**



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

-

