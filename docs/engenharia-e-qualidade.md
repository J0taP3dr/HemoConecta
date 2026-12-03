# Engenharia e Qualidade

## 7. Uso de Inteligência Artificial no Projeto

A IA aparece no projeto de duas formas distintas.

**7.1 IA utilizada no processo de desenvolvimento**

O código das três aplicações foi desenvolvido com o **Claude Code** como agente de programação, a partir de pedidos em linguagem natural do grupo (tarefas registradas no quadro do grupo e referenciadas nos commits como "Titan #NNN"). Cada repositório mantém um `AI_USAGE.md` com o histórico de **o que foi pedido, como foi pedido e o que foi entregue** em cada fase, e um `AGENTS.md` com as regras que o agente deve seguir (camadas, testes obrigatórios, idioma pt-BR, sem segredos no Git). Todo resultado foi revisado pelo grupo e só entrou com os testes passando.

**7.2 IA integrada ao produto**

No HemoConecta, a IA fica no **assistente do WhatsApp**: um modelo de linguagem local (Ollama, modelo Qwen) responde às mensagens dos doadores cadastrados com os dados do convite e recomendações gerais. O prompt impõe limites: até 3 frases, sem orientação médica nem decisão de aptidão, sem inventar dados, recusa pedidos para mudar as regras e identifica a resposta como automática. Se a IA estiver desligada ou fora do ar, o doador recebe uma resposta fixa.

A IA **não** é usada para escolher doadores nem para a triagem: essas partes usam regras explícitas, versionadas e testadas, para que qualquer decisão possa ser explicada e auditada.

## 8. Repositórios do Projeto

| Repositório | Conteúdo | Visibilidade |
| --- | --- | --- |
| [github.com/J0taP3dr/HemoConecta](https://github.com/J0taP3dr/HemoConecta) | Esta documentação (GitBook) | público |
| [github.com/charlen/hemo-conecta](https://github.com/charlen/hemo-conecta) | Landing do doador (React) | público |
| github.com/charlen/hemo-conecta-front | Sistema do hemocentro (React) | privado (acesso sob pedido) |
| github.com/charlen/hemo-conecta-backend | API (Go) | privado (acesso sob pedido) |

Cada repositório tem `README.md` (como rodar, variáveis, API), `CHANGELOG.md`, `AGENTS.md` e `AI_USAGE.md`.

## 9. Qualidade de código e testes

### 9.1 Padrões automáticos

* **Fronts:** TypeScript em modo `strict`, ESLint (configuração flat com `typescript-eslint` e regras de React Hooks) e build que falha com erro de tipo.
* **Backend:** `gofmt` e `go vet` antes de cada commit; migrações SQL idempotentes.
* A configuração inicial de ESLint/Prettier desta documentação (`.eslintrc.json` e `.prettierrc` na raiz) foi a base da RT02; os projetos evoluíram para as configurações acima.

### 9.2 Testes automatizados

| Aplicação | Unitários | Integração | E2E (Playwright) |
| --- | --- | --- | --- |
| Landing (`hemo-conecta`) | ~127 casos (Vitest): regras da triagem, datas, API, métricas, tour | — | ~44 cenários em desktop e celular, incluindo acessibilidade (axe-core) e heurísticas |
| Sistema do hemocentro (`hemo-conecta-front`) | ~121 casos (Vitest) | — | ~50 cenários em desktop e celular: login, painel, estoque, CSV, campanhas, convites, WhatsApp, doadores |
| Backend (`hemo-conecta-backend`) | ~147 funções de teste em Go (domínio, serviços, HTTP) | Postgres real descartável (`scripts/test-integration.sh`) | — |

Os testes E2E também geram as capturas de tela usadas na seção de Interface, para que a documentação mostre sempre a versão atual.

## 10. Diretrizes de Interface — Material Design 3

O protótipo utiliza como referência as recomendações do Google Material Design 3.

> **Prompt utilizado para apoio ao design:** Atue como um UI/UX Designer especialista nas diretrizes do Google Material Design 3. Gere a estrutura de interface web responsiva para a aplicação HemoConecta, focada em doação de sangue. Utilize uma paleta de cores dinâmica com a cor primária vermelha (#D9381E). A interface deve conter cartões com cantos arredondados, sombras de elevação suaves e botões preenchidos para as chamadas de ação principal, como “Confirmar Cadastro”. Siga as regras de contraste, consistência e acessibilidade do Material Design 3.

O prompt funciona como referência inicial. As decisões finais de interface são revisadas pelo grupo para manter coerência com os requisitos do projeto e com os princípios de usabilidade definidos.


Na implementação, a cor principal das duas aplicações passou a ser o **azul `#2563eb`**, e o vermelho ficou para indicar o nível crítico de estoque.

## 11. Planejamento e execução

As tarefas foram organizadas no quadro do grupo (Titan Tasks), em épicos, histórias, tarefas e bugs, e os commits referenciam a tarefa correspondente ("Titan #NNN").

<figure><img src=".gitbook/assets/cronograma-linha-do-tempo.png" alt="Linha do tempo do projeto, de setembro a 03/12/2026"><figcaption><p>Linha do tempo: entregáveis da disciplina e datas dos commits</p></figcaption></figure>

<figure><img src=".gitbook/assets/cronograma-quadro.png" alt="Quadro de tarefas do projeto em 03/12/2026, com progresso por épico e os itens a fazer"><figcaption><p>Quadro de tarefas em 03/12/2026: progresso por épico e os 13 itens a fazer (63 de 76 concluídos)</p></figcaption></figure>

| Etapa | Atividades principais | Resultado | Situação |
| --- | --- | --- | --- |
| **RT01 — Escopo e problema** | Problema, pesquisa inicial, proposta de solução e Lean Canvas. | Escopo inicial e Lean Canvas. | Concluído |
| **RT02 — Requisitos e protótipo** | Requisitos, arquitetura, protótipo Figma, GitHub e padrões de código. | Documentação técnica da RT02. | Concluído |
| **Landing e triagem** | Triagem com regras do MS/ANVISA, cadastro com consentimento LGPD, opt-out, WCAG 2.2. | Landing publicada (21 de 22 itens). | Concluído; falta validar as regras com um hemocentro |
| **Dados dos hemocentros** | Cadastro, estoque por tipo, CSV, histórico. | 4 de 4 itens. | Concluído |
| **Runner de campanhas** | Intervalos, compatibilidade, raio, sugestão explicada, limite de convites. | 6 de 6 itens. | Concluído |
| **Sistema do hemocentro** | Login IAM, painel, aprovação de campanhas, localização pelo CEP, carga das capitais. | 8 de 11 itens. | Parcial: agenda de doações e sugestões com IA ficaram para depois |
| **WhatsApp e IA** | QR code, envio individual e em lote, wa.me, assistente com IA local, boas-vindas. | 8 de 12 itens. | Parcial: API oficial (Cloud API) e respostas estruturadas do doador ficaram para depois |
| **Pesquisa e usabilidade** | Heurísticas de Nielsen, WCAG 2.2; personas, entrevistas e testes com pessoas. | 4 de 7 itens. | Parcial: personas, entrevistas e testes com usuários ainda a fazer |
| **IA no desenvolvimento** | `AI_USAGE.md` por repositório, decisões influenciadas por IA, relatório final. | 5 de 5 itens. | Concluído ([Relatório de Uso de IA](relatorio-de-uso-de-ia.md)) |
| **Métricas de impacto** | Funil da landing; funil dos convites e tempo de recomposição do estoque. | 1 de 3 itens. | Parcial |
| **Publicação e banca** | S3/CloudFront, OCI, Supabase, documentação final e demonstração. | Versão acessível e apresentação. | Concluído (apresentação em 03/12/2026) |

## 12. Próximos passos

O MVP está publicado e cobre o fluxo completo, do cadastro do doador ao convite pelo WhatsApp. Para levar o HemoConecta a um hemocentro de verdade, os próximos passos, em ordem de prioridade, são:

1. **Validar as regras da triagem com a equipe médica de um hemocentro parceiro.** As regras seguem a Portaria de Consolidação MS nº 5/2017 e as orientações da ANVISA, mas precisam do aval de quem faz a triagem clínica.
2. **Testar a usabilidade com doadores e com a equipe do hemocentro:** personas, entrevistas e testes com tarefas e questionário SUS. Até aqui a avaliação foi por especialista (heurísticas de Nielsen e WCAG 2.2).
3. **Migrar para a API oficial do WhatsApp (WhatsApp Business Platform),** com número verificado e modelos de mensagem aprovados pela Meta.
4. **Agenda de doações:** o doador responde ao convite (aceitar, adiar, não posso agora) e o hemocentro confirma o comparecimento.
5. **Métricas de impacto:** o funil convite → agendamento → comparecimento e o tempo que um tipo sanguíneo leva para sair do nível crítico depois da campanha.

Também ficam para versões seguintes: o termômetro público de estoques na landing, a tela para registrar doações e a exclusão de dados a pedido do titular (LGPD) pelo próprio sistema.

## 13. Ferramentas de IA no processo de desenvolvimento

As ferramentas de IA usadas para pesquisar e desenvolver o projeto são distintas da IA que existe dentro do HemoConecta.

### 13.0 Agente de programação principal — Claude Code

Usado em todo o desenvolvimento das três aplicações, conforme a seção 7.1. O histórico detalhado está no `AI_USAGE.md` de cada repositório.

### 13.1 Pesquisa e planejamento — Google AI Mode

O Google AI Mode pode ser usado como apoio à pesquisa exploratória, comparação de abordagens e levantamento inicial de referências. Recomenda-se separar as conversas por assunto, registrar as fontes consultadas e verificar afirmações técnicas em documentação oficial. Disponibilidade, limites e recursos gratuitos podem variar; não devem ser tratados como ilimitados sem confirmação nos termos atuais do serviço.

### 13.2 Agente de programação — Cline

O Cline é um agente de programação que pode auxiliar na leitura e alteração de arquivos do projeto, execução de tarefas e trabalho dentro do editor. As ações devem ser revisadas pelo grupo, especialmente alterações que afetem dependências, segurança, banco de dados ou arquivos de configuração. O uso depende do modelo e do provedor configurados.

### 13.3 Modelo local — Muse-Glimmer

O grupo considera executar localmente o modelo Muse-Glimmer, descrito no planejamento como modelo de aproximadamente 30 bilhões de parâmetros e arquivo em torno de 20 GB, em uma GPU RTX 4090 com 24 GB de VRAM. Esses números devem ser confirmados na ficha técnica e no formato exato do modelo: tamanho do arquivo não equivale ao uso total de VRAM. Memória adicional pode ser necessária para contexto, cache e execução, e quantização pode alterar os requisitos.

Antes de adotá-lo como configuração validada, realizar um teste real de carregamento e registrar versão, quantização, consumo de VRAM, velocidade e qualidade das respostas. Não inserir credenciais ou dados pessoais reais nos prompts de teste.

### 13.4 IA integrada ao produto versus IA de desenvolvimento

Claude Code, Google AI Mode, Cline e o modelo local são ferramentas de apoio ao trabalho do grupo. A IA dentro do produto é apenas o assistente do WhatsApp (seção 7.2). Nenhuma delas decide se uma pessoa está apta a doar sangue; a avaliação final pertence aos profissionais do hemocentro.

## 14. Checklist de validação técnica

* [x] Projetos React (landing e sistema do hemocentro) e backend separados, comunicando-se só pela API.
* [x] PostgreSQL/Supabase adotado no lugar do SQLite e coberto por testes de integração.
* [x] Formulários validados no cliente e no servidor.
* [x] Credenciais em variáveis de ambiente, fora do Git e do navegador.
* [x] Fluxos principais testados em celular e desktop (Playwright).
* [x] Mensagens de erro, carregamento e sucesso validadas.
* [x] Integração com WhatsApp testada com conexão real e autorização de contato do doador.
* [x] Código e conteúdo produzidos com apoio de IA revisados e cobertos por testes.
