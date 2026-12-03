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

| Etapa | Atividades principais | Entregável / resultado | Situação |
| --- | --- | --- | --- |
| **RT01 — Escopo e problema** | Formação do grupo, definição do problema, pesquisa inicial, proposta de solução e Lean Canvas. | Escopo inicial e Lean Canvas. | Concluído |
| **RT02 — Requisitos e protótipo** | Requisitos, arquitetura, protótipo Figma, GitHub e padrões de código. | Documentação técnica da RT02. | Concluído |
| **Landing e triagem** | Pré-triagem com regras do MS/ANVISA, cadastro com consentimento LGPD, opt-out, acessibilidade WCAG 2.2. | Landing publicada. | Concluído |
| **Backend e banco** | API em Go, PostgreSQL no Supabase (no lugar do SQLite previsto), hemocentros, estoque, CSV, histórico. | API publicada na OCI. | Concluído |
| **Sistema do hemocentro** | Login IAM, painel de estoques, hemocentros, estoque, histórico, doadores. | Sistema publicado. | Concluído |
| **Campanhas** | Runner determinístico, revisão e aprovação, convites. | Campanhas sugeridas e convites. | Concluído |
| **Integração de mensageria** | WhatsApp por QR code (whatsmeow), envio individual e em lote, boas-vindas, localização pelo CEP. | Fluxo de comunicação funcional. | Concluído |
| **Integração de IA** | Assistente do WhatsApp com LLM local e regras de segurança. | Recurso de IA integrado. | Concluído |
| **Testes e usabilidade** | Testes unitários, integração e E2E; auditoria pelas 10 heurísticas de Nielsen; modo apresentação. | Evidências e telas. | Concluído |
| **Publicação e banca** | Deploy (S3/CloudFront + OCI + Supabase), documentação final, demonstração. | Versão final acessível e apresentação. | Concluído (apresentação em 03/12/2026) |

As tarefas foram organizadas no quadro de tarefas do grupo (Titan Tasks), e os commits referenciam a tarefa correspondente.

## 12. Próximos passos

* Exibir o estoque na landing (termômetro público).
* Tela para registrar doações e alimentar o histórico do doador.
* Exclusão de dados a pedido do titular (LGPD) pelo próprio sistema.
* Migrar o WhatsApp para a API oficial (WhatsApp Business Platform) antes de uso real em hemocentro.
* Validar as regras da triagem com a equipe médica de um hemocentro parceiro.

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
