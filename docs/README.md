---
description: Documentação Oficial do Projeto
---

# Visão Geral

## 1. HemoConecta

#### 📌 Identificação do Grupo e Ferramentas de Trabalho

* **Tema Central do Projeto:** Captação ativa de novos doadores de sangue e combate ao desabastecimento hospitalar por meio de transparência, triagem simplificada e engajamento via WhatsApp.
* **Integrantes do Grupo:**
  * Nome: Charlen Rodrigues da Silva | RA: 326137850 | E-mail: charlenr@gmail.com
  * Nome: Cristiano Coelho Fonseca Junker | RA: 32617935 | E-mail: cristiano.junker@outlook.com
  * Nome: Gustavo Barboza Lage | RA: 326128126 | E-mail: gustavobarboza128@gmail.com
  * Nome: João Pedro Cassiano dos Santos | RA: 324127678 | E-mail: jpcassianodossantos@gmail.com
  * Nome: Wender Pereira de Azevedo | RA: 326216641 | E-mail: 326216641@Ulife.com
* **Ferramenta de Prototipação Escolhida:** Figma (Design System, Wireframes e Mockup)
* **Ferramentas de IA para o Ciclo de Desenvolvimento:** Claude (Desenvolvimento completo de frontend e backend, validações e estruturação da triagem)

#### I — Proposta do Projeto

**1. Introdução e Contextualização do Projeto**

O projeto **HemoConecta** é uma iniciativa voltada ao setor de Saúde Pública e Gestão Hospitalar, desenvolvida como uma ponte digital interativa e humanizada entre bancos de sangue (hemocentros) e a sociedade civil de voluntários.

O propósito fundamental da ferramenta é combater as recorrentes crises de desabastecimento de sangue nos hospitais através de três pilares:

1. **Monitoramento aberto e transparente** dos níveis de estoque em tempo real.
2. **Questionário interativo de pré-triagem** para eliminação de dúvidas prévias.
3. **Sistema de convocação direcionada e ativa** via mensagens (WhatsApp) para tipagens em estado crítico.

**1.1. Identificação e Descrição Aprofundada do Problema**

*   **Contexto e Impacto:** Historicamente, o percentual de doadores regulares no Brasil oscila entre 1,4% e 1,6% da população, número significativamente inferior à meta de 2% a 3% estipulada pela Organização Mundial da Saúde (OMS). Essa escassez resulta no adiamento de cirurgias, limita o suporte a pacientes oncológicos e expõe os prontos-socorros a riscos iminentes durante atendimentos a traumas graves.

    Atualmente, o processo possui graves ineficiências:

    1. _Comunicação passiva:_ os hemocentros dependem de apelos voluntários aleatórios ou campanhas amplas sem segmentação por tipo sanguíneo;
    2. _Fricção e inaptidão na triagem:_ muitos cidadãos deixam de doar por desinformação (mitos sobre tatuagens, medicamentos ou jejum) ou se deslocam até o posto e são reprovados presencialmente, gerando frustração, desperdício de tempo e evasão de retorno.
* **Evidências do Problema:** Dados epidemiológicos e estatísticos divulgados pelo Ministério da Saúde demonstram quedas acentuadas de até 30% nas reservas em épocas de inverno e feriados prolongados. Pesquisas de campo indicam que os voluntários esquecem as datas em que voltam a ficar aptos e desconhecem a gravidade dos estoques locais.
* **Relação com Padrões de Usabilidade (Heurísticas de Jakob Nielsen):**
  * **Visibilidade do Status do Sistema:** Exibição clara e visual do nível atual das reservas de sangue (Normal, Alerta e Crítico) e do tempo restante para a próxima doação do usuário.
  * **Correspondência entre o Sistema e o Mundo Real:** Substituição de jargões biomédicos herméticos por termos diretos e acessíveis na triagem online preliminar.
  * **Prevenção de Erros:** Exibição de uma tela/janela de confirmação com o resumo dos dados preenchidos (nome e tipo sanguíneo) antes da gravação definitiva no sistema, permitindo que o voluntário revise as informações e corrija eventuais equívocos de digitação antes de concluir o cadastro.
  * **Reconhecimento em vez de Memorização:** O aplicativo calcula os intervalos mínimos biológicos (60 dias para homens / 90 dias para mulheres) e armazena o histórico do doador sem exigir esforço de memória.
  * **Design Estético e Minimalista:** Foco em interface limpa e objetiva, orientando a decisão de doar sem sobrecarga cognitiva ou excesso de formulários.
  * **Controle do Usuário e Liberdade:** Disponibilização de comandos claros para cancelar ou sair do fluxo a qualquer instante (como a opção de encerrar o atendimento no chat ou retornar ao painel principal), garantindo que o voluntário ou operador nunca fique preso em etapas indesejadas.
  * **Consistência e Padronização:** Manutenção de um padrão uniforme em todas as interações, como o uso de menus sequenciais numerados (1, 2, 3, 4) e a padronização na estrutura de alertas enviados pelo WhatsApp (cabeçalho com aviso, motivo da urgência, endereço do hemocentro e chamada para ação).

**2. Proposta de Solução do Grupo**

A aplicação **HemoConecta** aborda essas dores por meio de módulos integrados:

* **Termômetro de Sangue Digital:** Painel público com indicadores visuais de estoque por tipo sanguíneo (A+, O-, etc.) nos hemocentros da região.
* **Perfil e Linha do Tempo do Doador:** Registro histórico das coletas realizadas e cronômetro regressivo indicando a data exata da próxima aptidão.
* **Pré-Triagem:** Módulo interativo alimentado por modelo de linguagem e regras médicas para tirar dúvidas instantâneas sobre requisitos de doação de forma confidencial.
* **Disparo de Convocação Contextualizada:** Gatilhos automáticos para envio de convocações amigáveis via WhatsApp para os usuários aptos daquele grupo sanguíneo deficitário.

**3. Justificativa da Arquitetura (Aplicação Web Responsiva / PWA)**

Optamos pelo desenvolvimento de uma **Aplicação Web Responsiva** pelos seguintes fundamentos técnicos e de experiência do usuário:

* **Redução da Barreira de Acesso:** Exigir o download e a instalação de um aplicativo nativo em lojas (Play Store / App Store) geraria alta taxa de rejeição em usuários eventuais. A Web permite acesso imediato via link direto compartilhado por mensagem ou leitura de QR Code em pontos de coleta.
* **Multiplataforma e Custo-Benefício:** Uma única base de código em HTML5, CSS3 e JavaScript/React atende computadores, tablets e smartphones com total fidelidade e agilidade na manutenção.
* **Recursos de Hardware e APIs Web:** Uso da _Geolocation API_ do navegador para sugerir o hemocentro mais próximo e geração simplificada de lembretes na agenda digital do usuário.

**4. Mapeamento de Fontes de Pesquisa e Referências Bibliográficas**

* Ministério da Saúde. _Caderno de Informações de Sangue e Hemoderivados_. Brasília: Ministério da Saúde, 2024.
* Ministério da Saúde. _Perfil das Doações de Sangue no Brasil: Relatório Consolidado dos Serviços de Hemoterapia_. Brasília: Ministério da Saúde, 2023.
* Agência Nacional de Vigilância Sanitária (Anvisa). _Boletim de Produção Hemoterápica: Dados de Captação e Fracionamento_. Brasília: Anvisa, 2022.
* NIELSEN, Jakob. _Usability Engineering_. San Francisco: Morgan Kaufmann, 1994.
