# Desafio Duplo: Rotação Contextual e Animação de Carregamento

## Visão Geral do Projeto

Este projeto consiste em um desafio duplo de alta complexidade, dividido em duas partes principais:

1. **Rotação Automática com Contexto**: Ajuste no comportamento de rotação de tela com base no contexto de reprodução de mídia, permitindo uma rotação automática temporária quando um vídeo está sendo reproduzido, mesmo que a configuração global de rotação automática esteja desativada.
   
2. **Animação de Carregamento Customizada**: Criação de uma animação de carregamento personalizada que mostre, de forma visual e criativa, a porcentagem da bateria enquanto o dispositivo está carregando.

Ambas as tarefas exigem um profundo envolvimento com o **Android Open Source Project (AOSP)**, incluindo camadas do **Framework**, **Application**, e até mesmo do ambiente **Pre-Boot**. O objetivo principal é melhorar a experiência do usuário em dois aspectos distintos, combinando um comportamento inteligente de rotação com uma animação interativa e personalizada de carregamento.

## Divisão de Tarefas

### **Sub-equipe Animação de Carregamento (2 Pessoas)**

#### **1. Engenheiro de Build e Ambiente (Foco Animação)**
 
<img width="171" height="266" alt="image" src="https://github.com/user-attachments/assets/67c8aaff-5d5f-4f62-8ff8-7d87cb5d235e" />  

- **Responsabilidade**: Criar o ambiente de desenvolvimento e garantir um fluxo de trabalho rápido.
- **Tarefas**:
  - Configurar um build customizado do AOSP para o emulador Android.
  - Modificar os scripts de inicialização (`init.rc`) para executar o binário `charger` em vez de iniciar o sistema Android completo, permitindo testes rápidos da animação.
  - Garantir que o ambiente de baixo nível (Pre-Boot) funcione corretamente para renderizar a animação no framebuffer do dispositivo.

#### **2. Engenheiro de Animação (C++ / Gráficos)**
<img width="173" height="259" alt="image" src="https://github.com/user-attachments/assets/0815db10-884a-488b-a082-8a9d8c0c83d2" />   <img width="177" height="265" alt="image" src="https://github.com/user-attachments/assets/f6f3b262-3fbe-4618-93ff-2f7a919367f9" />


- **Responsabilidade**: Criar a animação de carregamento em C++.
- **Tarefas**:
  - Desenvolver o código do binário `charger`, utilizando a biblioteca **minui** do AOSP para renderizar a animação.
  - Ler a porcentagem da bateria através do sistema de arquivos `sysfs` e atualizar a animação dinamicamente.
  - Criar uma animação visualmente atraente e funcional que mostre a porcentagem da bateria de forma clara.
  - Testar a animação no emulador e no **Moto G100**, garantindo que a animação seja fluida e visualmente correta.

---

### **Sub-equipe Rotação Contextual (3 Pessoas)**

#### **1. Arquiteto de Framework (Líder da Sub-equipe Rotação)**
<img width="172" height="261" alt="image" src="https://github.com/user-attachments/assets/cffa4f9e-e667-4d23-9bc6-2df4c924c9f3" />

- **Responsabilidade**: Projetar a solução de detecção de vídeo e definir a arquitetura da rotação contextual.
- **Tarefas**:
  - Conduzir a pesquisa sobre métodos de detecção de vídeo, utilizando **MediaSessionManager**, **AudioManager** e outras fontes.
  - Definir a arquitetura da solução e decidir onde a lógica de rotação será implementada no framework (exemplo: no **WindowManagerService**).
  - Trabalhar com a equipe para garantir que a rotação de tela seja ativada apenas quando um vídeo estiver sendo reproduzido.

#### **2. Engenheiro de Serviço de Sistema (Implementação Rotação)**
<img width="177" height="266" alt="image" src="https://github.com/user-attachments/assets/76959b43-1730-4970-abbe-96fdfb80acb0" />

- **Responsabilidade**: Implementar os mecanismos de detecção de vídeo.
- **Tarefas**:
  - Implementar a detecção de vídeo no framework Android, utilizando os métodos de monitoramento do estado do **MediaSession** e **AudioManager**.
  - Integrar a detecção de vídeo com o sistema de rotação para garantir que a rotação automática seja ativada quando um vídeo estiver em execução.
  - Trabalhar com o engenheiro de integração para testar e depurar a funcionalidade no emulador e em dispositivos reais.

#### **3. Engenheiro de Integração e Testes Finais**
<img width="170" height="261" alt="image" src="https://github.com/user-attachments/assets/61b794b2-b93b-4bab-aa85-baf67229de00" />

- **Responsabilidade**: Unificar as soluções de animação e rotação, além de validar a solução completa.
- **Tarefas**:
  - Inicialmente, oferecer suporte às duas sub-equipes no desenvolvimento e integração de suas soluções.
  - Integrar as funcionalidades de rotação contextual e animação de carregamento, garantindo que ambas funcionem perfeitamente juntas.
  - Realizar testes de ponta a ponta, tanto no **Moto G100** quanto no emulador, identificando e corrigindo eventuais bugs ou problemas de performance.
  - Garantir que a versão final do projeto seja estável, com alta qualidade de código e sem erros críticos.



## Tecnologias e Ferramentas Utilizadas

- **Android Open Source Project (AOSP)**
- **Emulador Android**
- **Moto G100**
- **C++** para a animação de carregamento
- **Biblioteca Minui** para renderização no framebuffer
- **`sysfs`** para leitura da porcentagem da bateria
- **`MediaSessionManager`** e **`AudioManager`** para detecção de reprodução de mídia

---

## Contribuição

