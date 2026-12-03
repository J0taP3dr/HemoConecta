---
description: >-
  Arquitetura técnica, responsabilidades dos módulos e fluxo de dados do
  HemoConecta, como está publicado.
---

# Arquitetura do Sistema

## 1. Visão geral

O HemoConecta está em produção e é formado por três aplicações separadas, que conversam só por API:

| Aplicação | Repositório | Público | Endereço |
| --- | --- | --- | --- |
| **Landing do doador** | `hemo-conecta` | qualquer pessoa | [hemo-conecta.zoryuz.com](https://hemo-conecta.zoryuz.com) |
| **Sistema do hemocentro** | `hemo-conecta-front` | equipe do hemocentro (login) | [hemo-admin.zoryuz.com](https://hemo-admin.zoryuz.com) |
| **Backend (API)** | `hemo-conecta-backend` | as duas aplicações acima | `titan.zoryuz.com` (gateway) |

O backend usa serviços compartilhados do ecossistema do grupo: o **gateway** `titan-api` (porta de entrada única, HTTPS, CORS e validação de login) e o **titan-iam** (usuários, organizações e papéis).

## 2. Diagrama

```
                    Doador (celular / navegador)                Equipe do hemocentro
                               │                                         │
                               ▼                                         ▼
               ┌──────────────────────────────┐         ┌──────────────────────────────┐
               │ Landing (React + TS)         │         │ Sistema do hemocentro        │
               │ S3 + CloudFront              │         │ (React 19 + TS) S3+CloudFront│
               └──────────────┬───────────────┘         └──────────────┬───────────────┘
                              │ HTTPS  /public/hemo-conecta/api/v1/…   │ HTTPS  /hemo/… (token do IAM)
                              ▼                                        ▼
                      ┌─────────────────────────────────────────────────────────┐
                      │ Gateway titan-api  (titan.zoryuz.com)  ◄──►  titan-iam  │
                      └──────────────────────────┬──────────────────────────────┘
                                                 │ identidade do usuário em cabeçalhos
                                                 ▼
                      ┌─────────────────────────────────────────────────────────┐
                      │ hemo-conecta-backend (Go 1.26 + Gin) — Docker, VPS OCI  │
                      │  domain → service → infra/http                          │
                      │  runner de campanhas · envio em lote · assistente       │
                      └───────┬──────────────────────┬──────────────────┬───────┘
                              │ pgx                  │ whatsmeow        │ HTTP
                              ▼                      ▼                  ▼
                 ┌─────────────────────┐  ┌──────────────────┐  ┌────────────────────┐
                 │ PostgreSQL Supabase │  │ WhatsApp do      │  │ LLM local (Ollama, │
                 │ schema hemo_conecta │  │ hemocentro (QR)  │  │ modelo Qwen)       │
                 └─────────────────────┘  └──────────────────┘  └────────────────────┘
```

O diagrama da RT02 (abaixo, na seção 9) mostrava a arquitetura planejada; este é o que está publicado.

## 3. Tecnologias e responsabilidades

| Camada | Tecnologia | Responsabilidade |
| --- | --- | --- |
| Landing | React, TypeScript strict, Tailwind 4, Vite | Pré-triagem, cadastro com consentimento, opt-out, ajuda, modo apresentação |
| Sistema do hemocentro | React 19, TypeScript strict, Tailwind 4, React Router 7, Vite | Painel de estoques, hemocentros, estoque/CSV/histórico, campanhas, convites, doadores, WhatsApp, ajuda |
| Gateway e login | titan-api + titan-iam | HTTPS, CORS, login, organização e papel do usuário |
| Backend | Go 1.26, Gin, pgx | Regras de negócio, validação, runner de campanhas, envio de convites, assistente |
| Banco de dados | PostgreSQL no Supabase (schema `hemo_conecta`) | Persistência relacional; 8 migrações SQL versionadas e idempotentes |
| Mensageria | WhatsApp Web via `whatsmeow` | Conexão por QR code, envio de convites, boas-vindas e recebimento de respostas |
| IA no produto | Ollama com modelo Qwen (local) | Só o assistente do WhatsApp; nunca decide aptidão |
| Hospedagem | AWS S3 + CloudFront (fronts), VPS Oracle Cloud (backend) | Publicação via GitHub Actions (fronts) e `make publish-oci` (backend) |
| Prototipação | Figma | Referência visual dos fluxos |

## 4. Landing do doador

Fluxo: **Boas-vindas → Pré-triagem → Resultado/Cadastro**, com `#/sair` para revogar o contato e `#/ajuda`.

* As regras da triagem ficam em `src/domain/eligibility` (funções puras com testes), com a fonte de cada regra (Portaria de Consolidação MS nº 5/2017, orientação do Ministério da Saúde e notas da ANVISA).
* Impedimento definitivo encerra a triagem com orientação; impedimento temporário calcula a data a partir da qual a pessoa poderá doar.
* Antes de enviar, a pessoa vê o resumo das respostas e pode alterar qualquer uma.
* A landing envia ao backend só o resumo da triagem (sexo, idade, se já doou, prazos de espera), nunca a condição de saúde em si.
* Métricas de conversão anônimas (visitas, início da triagem, cadastros) por `POST /api/v1/metrics/events`.

## 5. Backend (API REST em Go)

Organizado em camadas: `internal/domain` (regras puras), `internal/service` (casos de uso), `internal/infra/postgres` (repositórios) e `internal/http` (rotas, middlewares). Principais rotas:

| Grupo | Rotas | Acesso |
| --- | --- | --- |
| Doadores | `POST /donors`, `POST /donors/opt-out` | público, 10 req/min por IP |
| Hemocentros | `GET /hemocentros` | público |
| Métricas | `POST /metrics/events` | público, sem dados pessoais |
| Hemocentros e estoque | CRUD, `PUT …/estoque`, `POST …/estoque/importar` (CSV), `GET …/estoque/historico` | equipe |
| Campanhas | `POST /campanhas/sugerir`, `GET /campanhas`, `POST …/aprovar`, `POST …/descartar` | equipe |
| Convites | `GET …/convites`, `POST /convites/{id}/enviar`, `POST …/enviar-todos`, pausar e progresso | equipe |
| Doadores (equipe) | `GET /doadores` (telefone mascarado), `POST /doadores/{id}/pedir-cep` | equipe |
| WhatsApp | status, conectar (QR), desconectar, configurações do assistente | equipe (conectar: só admin) |
| Saúde | `/healthz`, `/readyz` | público |

### 5.1 Runner de campanhas (sem IA)

Dado um hemocentro com tipos em nível **crítico** ou **baixo**, o runner avalia os doadores e devolve uma lista ranqueada, com a explicação de cada sugestão. As regras são funções puras com versão (`campanhas-v1`) gravada em cada campanha: a mesma entrada gera a mesma saída.

* **Compatibilidade sanguínea** (tipo exato antes de compatível; O- por último, por ser o doador universal).
* **Distância** até o hemocentro (coordenadas do doador ou do município pelo CEP), raio padrão 30 km.
* **Intervalo mínimo** desde a última doação: 60 dias (homens) / 90 dias (mulheres), máximo de 4 / 3 doações em 12 meses.
* **Limite de convites**: no máximo 1 a cada 30 dias e 2 em 90 dias por doador.
* **Contato permitido**: quem revogou nunca entra.

A equipe revisa, retira doadores se quiser e **aprova** (cria os convites) ou **descarta** (motivo obrigatório).

### 5.2 WhatsApp e assistente

* O WhatsApp do hemocentro é conectado lendo um QR code na tela "WhatsApp" (como o WhatsApp Web). A sessão fica no Postgres e reconecta sozinha.
* **Envio em lote**: o servidor envia os convites pendentes em ordem de prioridade, com intervalo aleatório (8–15 s) entre mensagens, mostrando o progresso e com botão de pausa. Se o WhatsApp cair, o lote fica "interrompido" e retoma de onde parou.
* **Assistente**: responde só a doadores cadastrados que permitem contato, usando o contexto do último convite. Regras: no máximo 3 frases, sem orientação médica nem decisão de aptidão (encaminha à triagem), sem inventar dados, ignora pedidos para mudar as regras, até 8 respostas por hora por número, e toda resposta termina com "(resposta automática do Hemo Conecta)". As palavras SAIR / PARAR revogam o contato sem passar pela IA.
* As configurações (IA ligada, modelo, ritmo do lote, boas-vindas) ficam no banco e são alteradas na tela do sistema, sem novo deploy.

## 6. Banco de dados (PostgreSQL no Supabase)

| Tabela | Conteúdo |
| --- | --- |
| `donors` | cadastro (telefone único em E.164), resumo da triagem, tipo sanguíneo, CEP e coordenadas, contato permitido, confirmação do WhatsApp |
| `consents` | **append-only**: concessão e revogação do contato, versão do texto, hash do IP |
| `hemocentros` | cadastro, endereço, coordenadas, horários; exclusão lógica |
| `stock_levels` / `stock_history` | nível atual por tipo e histórico **append-only** (formulário ou CSV) |
| `donations` | histórico de doações (lido pelo runner) |
| `campaigns`, `campaign_suggestions`, `campaign_decisions`, `campaign_suggestion_exclusions` | rodadas do runner, lista ranqueada, decisão e retiradas (**append-only**) |
| `invitations` / `invitation_events` | convites criados na aprovação e cada mudança de situação (**append-only**) |
| `metric_daily_counts` | só contadores diários do funil |
| `cep_ranges`, `cep_base`, `donor_cep_requests` | base de CEP (6.067 faixas, 27 UFs) e pedidos de CEP pelo WhatsApp |
| `app_settings` | configurações do assistente e do envio |
| `whatsmeow_*` | sessão do WhatsApp |

As tabelas de auditoria são protegidas por gatilho (trigger) que bloqueia `UPDATE`, `DELETE` e `TRUNCATE`. As migrações (`001` a `008`) são aplicadas por um migrator separado antes de cada publicação.

## 7. Segurança, privacidade e limites clínicos

* Área administrativa só pelo gateway, com token do titan-iam e organização autorizada (`HEMO_ORG_ID`); ações sensíveis (conectar WhatsApp, link de apresentação) exigem papel **admin**.
* Validação no frontend (usabilidade) e no backend (segurança); campos desconhecidos são rejeitados; corpo limitado a 16 KB (CSV: 64 KB).
* Rate limit por IP, honeypot no formulário, CORS por lista de origens, HTTPS em tudo.
* Segredos só em variáveis de ambiente, fora do Git e fora do navegador.
* IP nunca gravado (só hash com sal); telefone completo só aparece na tela de convites da campanha aprovada.
* A pré-triagem e o assistente são **orientativos**: a decisão clínica é sempre do profissional do hemocentro.

**Riscos conhecidos (aceitos nesta fase):** quem souber o telefone de outra pessoa pode sobrescrever o cadastro dela (mitigação: confirmação SIM pelo WhatsApp); a exclusão de dados a pedido do titular ainda é um procedimento manual. O WhatsApp é conectado pelo protocolo do WhatsApp Web (não pela API oficial da Meta), adequado para a demonstração; em produção real o caminho é a WhatsApp Business Platform.

## 8. Publicação (deploy)

* **Fronts**: GitHub Actions (`deploy.yml`) gera o build e publica no S3, com CloudFront na frente.
* **Backend**: a esteira de deploy do grupo (titan-pipelines) publica a imagem Docker na VPS da Oracle Cloud a cada push na `main` (`docker-compose.oci.yaml`, `make publish-oci`): primeiro o migrator, depois a API.
* **Banco**: Supabase (PostgreSQL gerenciado), um schema por sistema do grupo.

## 9. Diagrama da RT02 (planejado)

<figure><img src=".gitbook/assets/WhatsApp Image 2026-10-29 at 16.37.02.jpeg" alt="Diagrama de arquitetura planejado na RT02"><figcaption><p>Arquitetura planejada na RT02. As diferenças para a versão publicada estão em Produto e Negócio, seção 4.</p></figcaption></figure>
