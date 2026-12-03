# Produto e Negócio

## 1. Versão Revisada do Escopo

O **HemoConecta** é uma aplicação web responsiva voltada à aproximação entre hemocentros e potenciais doadores de sangue. A proposta parte de dois problemas principais identificados na RT01: a dificuldade de manter os doadores informados sobre a necessidade de determinados tipos sanguíneos e a quantidade de dúvidas e atritos existentes antes da doação.

A partir do amadurecimento do projeto, o escopo foi refinado para concentrar a primeira versão da solução em quatro frentes principais:

1. **Transparência dos estoques de sangue**, por meio de um painel visual de fácil compreensão.
2. **Apoio ao doador**, com cadastro, histórico de doações e acompanhamento da próxima data estimada para nova doação.
3. **Pré-triagem orientativa**, com perguntas e respostas em linguagem simples para reduzir dúvidas antes do deslocamento ao hemocentro.
4. **Convocação segmentada**, permitindo que operadores enviem mensagens direcionadas via WhatsApp quando determinados tipos sanguíneos estiverem em situação de alerta ou crítica.

A solução não substitui a triagem clínica realizada pelos profissionais do hemocentro. A pré-triagem tem caráter exclusivamente **orientativo**, ajudando o usuário a compreender critérios gerais e identificar situações que exigem confirmação presencial.

Também foi definido que, na primeira versão acadêmica, o estoque será administrado pelo próprio painel operacional do sistema. Integrações automáticas com sistemas oficiais de hemocentros podem ser consideradas em versões futuras, desde que exista API ou autorização adequada para isso.

**1.1 Limites do escopo inicial**

Ficam fora do escopo da primeira versão:

* emissão de diagnóstico médico;
* confirmação definitiva de aptidão ou inaptidão para doação;
* prontuário eletrônico;
* substituição da entrevista clínica do hemocentro;
* integração obrigatória com sistemas governamentais ou hospitalares;
* processamento de pagamentos;
* aplicativo nativo para Android ou iOS.

A escolha por uma **aplicação web responsiva** permanece porque reduz a barreira de acesso: o usuário pode acessar a plataforma por navegador, link ou QR Code, sem necessidade de instalação.

#### 2. Lean Canvas Revisado

O Lean Canvas da RT01 foi mantido como base e revisado para refletir o escopo definido para a RT02.

| Problema                                                                                                                                                  | Solução                                                                                              | Proposta de valor                                                                                                                         | Vantagem competitiva                                                                                                | Segmentos de usuários                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Baixa recorrência de doações, dificuldade de visualizar necessidades reais dos estoques, dúvidas sobre critérios de doação e campanhas pouco segmentadas. | Painel de estoque, perfil do doador, pré-triagem orientativa e convocações segmentadas via WhatsApp. | Aproximar o momento de necessidade do hemocentro do doador que pode ajudar, oferecendo informação clara, orientação e comunicação direta. | Integração, em uma mesma experiência, entre transparência de estoque, apoio ao doador e convocação contextualizada. | Potenciais doadores, doadores recorrentes, operadores de hemocentros e gestores responsáveis por campanhas. |

| Estrutura de custos / limitações                                                                                                                           | Benefícios e retorno                                                                                                                                              |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Hospedagem da aplicação, manutenção do banco de dados, serviço de mensagens, integração com APIs e revisão periódica das regras utilizadas na pré-triagem. | Menor carga cognitiva para o doador, comunicação mais direcionada, melhor acompanhamento do histórico e maior clareza sobre a necessidade de cada tipo sanguíneo. |

**Métricas que poderão ser acompanhadas**

* quantidade de usuários cadastrados;
* número de pré-triagens realizadas;
* número de campanhas enviadas;
* quantidade de usuários alcançados por tipo sanguíneo;
* quantidade de acessos ao painel de estoque;
* recorrência de uso da plataforma;
* taxa de conclusão dos principais fluxos do sistema.

***

## 3. Landing Page, aquisição orgânica e fluxo de contato

A Landing Page deve apresentar o HemoConecta com clareza antes de solicitar informações pessoais. A página deve explicar o problema que o projeto procura resolver, como a plataforma funciona, quais são os próximos passos e como a pessoa pode manifestar interesse.

### 3.1 Conteúdo e SEO

* Utilizar um título principal objetivo e uma hierarquia consistente de títulos e subtítulos.
* Escrever descrições úteis, originais e alinhadas à finalidade do projeto.
* Aplicar títulos de página e meta descriptions descritivas, URLs legíveis, imagens otimizadas e textos alternativos.
* Garantir carregamento rápido, boa experiência em dispositivos móveis e conteúdo acessível.
* Evitar promessas de posicionamento: SEO melhora a possibilidade de descoberta orgânica, mas não garante classificação nos buscadores.

### 3.2 Cadastro de interesse e boas-vindas (implementado)

1. A pessoa lê a Landing Page e responde à pré-triagem orientativa (até 17 perguntas, uma por vez).
2. Se não houver impedimento definitivo, preenche o cadastro: nome, telefone, cidade/CEP, tipo sanguíneo (opcional) e a **autorização de contato pelo WhatsApp** (consentimento LGPD, obrigatório e com versão do texto).
3. O frontend React envia o cadastro à API do backend em **Go**, pela rota pública do gateway Titan.
4. A API valida os campos (de novo, no servidor), grava o doador e anexa o registro de consentimento no **PostgreSQL (Supabase)**. O IP nunca é gravado: só um hash com sal.
5. Se o WhatsApp do hemocentro estiver conectado e a opção estiver ligada, o doador recebe uma **mensagem de boas-vindas** pedindo para salvar o número e confirmar com SIM (ou SAIR para não receber mais mensagens).
6. A tela final confirma o cadastro e mostra a data estimada a partir da qual a pessoa poderá doar.

O bot não pede dados além do necessário, não declara aptidão clínica e não substitui a triagem do hemocentro. A qualquer momento o doador pode revogar o contato pela página `#/sair` da landing ou respondendo SAIR no WhatsApp.

### 3.3 Operação do hemocentro (implementado)

A equipe do hemocentro usa um sistema próprio, com login:

1. **Painel de estoques**: nível de cada tipo sanguíneo (crítico, baixo, adequado, alto) por hemocentro, com alertas.
2. **Atualização do estoque** por formulário ou importação de planilha CSV (com prévia e validação linha a linha); todo o histórico fica registrado.
3. **Campanha sugerida**: para um tipo em falta, um runner de **regras determinísticas** (sem IA) monta a lista ranqueada de doadores: tipo exato ou compatível, distância até o hemocentro, intervalo mínimo desde a última doação e limite de convites recentes. Cada sugestão vem com a explicação.
4. **Revisão humana**: a equipe retira quem quiser e aprova (ou descarta, com motivo). Só a aprovação cria os convites.
5. **Convites pelo WhatsApp**: o WhatsApp do hemocentro é conectado por QR code (como no WhatsApp Web). Os convites saem um a um ou em lote, com intervalo aleatório entre as mensagens e botão de pausa. Também é possível enviar manualmente pelo link `wa.me`.
6. **Assistente**: as respostas dos doadores são atendidas por um assistente com IA local, restrito a dúvidas sobre o convite (hemocentro, endereço, horários, tipo em falta) e recomendações gerais para o dia da doação.
7. **Métricas**: funil de conversão da landing (visitas, triagens iniciadas, cadastros enviados e concluídos, saídas) e convites enviados, sem dados pessoais.

## 4. Direção técnica adotada

A versão publicada usa:

| Camada | Escolha | Observação |
| --- | --- | --- |
| Landing do doador | React + TypeScript + Tailwind (Vite) | Atomic Design, publicada em S3 + CloudFront |
| Sistema do hemocentro | React 19 + TypeScript + Tailwind + React Router | publicado em S3 + CloudFront |
| Backend | **Go 1.26 + Gin** | API REST em camadas (domain → service → infra/http), contêiner Docker em VPS na nuvem (OCI) |
| Banco de dados | **PostgreSQL no Supabase** | schema próprio `hemo_conecta`, migrações SQL versionadas |
| Login da equipe | titan-iam (serviço de identidade do grupo) | o gateway valida o token e repassa a identidade ao backend |
| Mensageria | WhatsApp Web via biblioteca `whatsmeow` (Go) | conectado por QR code; sessão salva no Postgres |
| IA no produto | LLM local (Ollama, modelo Qwen) | só no assistente do WhatsApp; nunca decide aptidão |

**Mudanças em relação ao planejado na RT02:**

* o backend saiu de **Node.js** para **Go**, pela tipagem forte, binário único em contêiner pequeno e pelo padrão já usado nos outros serviços do grupo;
* o banco previsto em **SQLite** foi substituído por **PostgreSQL**, usado desde a primeira versão do backend e hoje hospedado no **Supabase**;
* a mensageria saiu da **Evolution API** para a biblioteca **whatsmeow**, integrada direto no backend, sem um serviço extra para manter;
* a IA saiu da redação de campanhas para o **assistente do WhatsApp**: o texto do convite é um modelo fixo, revisado pelo grupo, e a seleção de doadores é por regras auditáveis.

Frontend e backend continuam como projetos separados, comunicando-se só pela API.
