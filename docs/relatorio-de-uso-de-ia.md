# Relatório de Uso de IA

Este relatório resume como a inteligência artificial foi usada no HemoConecta, tanto no processo de desenvolvimento quanto dentro do produto, quais decisões de produto e de usabilidade ela influenciou, que limites e riscos o grupo observou e o que foi aprendido. As fontes são o `AI_USAGE.md`, o `CHANGELOG.md` e o histórico de commits dos três repositórios de código, além das seções 7 e 13 de [Engenharia e Qualidade](engenharia-e-qualidade.md).

## 1. Ferramentas e forma de uso

### 1.1 Desenvolvimento: Claude Code

O código das três aplicações (landing `hemo-conecta`, sistema do hemocentro `hemo-conecta-front` e API `hemo-conecta-backend`) foi desenvolvido com o **Claude Code**, agente de programação da Anthropic. O fluxo de trabalho foi o mesmo em todas as fases:

1. **Pedido:** um integrante registra a tarefa no quadro Titan, em linguagem natural (o problema, as regras, o contrato esperado e os testes exigidos).
2. **Execução:** o agente implementa em um branch, escreve os testes, atualiza README, `AGENTS.md`, `CHANGELOG.md` e `AI_USAGE.md` e referencia a tarefa no commit ("Titan #NNN").
3. **Revisão humana:** o integrante que pediu revisa o resultado; a tarefa só é aprovada no quadro depois dessa revisão, os testes obrigatórios precisam passar antes do commit e as telas são conferidas por prints gerados pelos testes E2E.

Cada repositório mantém um `AI_USAGE.md` com uma seção "Ferramenta e revisão humana" e, para cada fase, **o que foi pedido, como foi pedido e o que foi entregue**. O `AGENTS.md` de cada repositório fixa as regras que o agente deve seguir (camadas, testes obrigatórios, idioma pt-BR, sem segredos no Git).

Outras ferramentas citadas no planejamento (Google AI Mode para pesquisa, Cline e o modelo local Muse-Glimmer) estão descritas na seção 13 de Engenharia e Qualidade; o Muse-Glimmer ainda depende de um teste real de carregamento antes de ser considerado configuração validada.

### 1.2 Produto: assistente do WhatsApp

Dentro do produto, a IA fica apenas no **assistente do WhatsApp** (Titan #1145 e #1147): um modelo de linguagem local (Ollama, modelo Qwen `qwen3.5:9b`, sem raciocínio) responde às mensagens de doadores cadastrados que permitem contato, usando os dados do último convite (hemocentro, endereço, horários, tipo em falta) e as recomendações gerais do dia da doação. A equipe pode ligar ou desligar a IA, trocar o endereço e o modelo e limitar as respostas por hora na tela "Assistente e envio" do sistema do hemocentro (Titan #1148).

A IA **não** escolhe doadores, **não** faz a triagem e **não** decide aptidão: essas partes usam regras explícitas, versionadas e testadas.

## 2. Números do processo

Contagem feita nos repositórios em 03/12/2026, no branch `main` (as fases incluem as registradas no branch `docs/ai-usage-861`).

| Indicador | Landing (`hemo-conecta`) | Sistema do hemocentro (`hemo-conecta-front`) | Backend (`hemo-conecta-backend`) | Total |
| --- | --- | --- | --- | --- |
| Fases registradas no `AI_USAGE.md` | 12 | 10 | 13 | **35** |
| Commits na `main` (sem merges) | 34 | 18 | 21 | **73** |
| Commits com coautoria do Claude Code | 27 | 18 | 21 | **66** |
| Testes unitários | 127 casos (Vitest) | 121 casos (Vitest) | 147 funções de teste em Go | **395** |
| Cenários E2E (Playwright, desktop e celular) | 44 | 50 | — (integração com Postgres real) | **94** |

- **Tarefas do quadro Titan referenciadas nos commits:** 47 tarefas distintas (de #811 a #1148), entre elas a árvore de triagem (#850–#855), os achados de usabilidade no site publicado (#930–#937), o runner de campanhas (#824–#829), as heurísticas de Nielsen (#948/#949) e o WhatsApp com assistente (#1138–#1148).
- **Período:** primeiro commit da landing em 29/10/2026; sistema do hemocentro e backend a partir de 29/11/2026; últimas fases em 03/12/2026.
- Cada cenário E2E roda em dois dispositivos (desktop e celular) e gera as capturas usadas na conferência visual e na documentação.

## 3. Decisões de produto e de usabilidade influenciadas por IA

A tabela reúne apenas decisões com registro nos repositórios. "Como a IA influenciou" descreve o papel do agente (ao propor, implementar, auditar ou expor um problema) ou a presença do modelo no produto; "Revisão humana" descreve o que o grupo pediu, conferiu ou manteve.

| Decisão | Como a IA influenciou | Revisão humana |
| --- | --- | --- |
| **Runner determinístico, sem IA, para sugerir doadores** (Titan #824–#829) | O grupo pediu explicitamente "sem IA na decisão". O agente implementou regras versionadas (`campanhas-v1`): intervalo 60/90 dias, compatibilidade ABO/Rh com ordem de preferência, distância por haversine, limite de frequência, motivos legíveis e frase pt-BR por doador. | Testes unitários e de integração; a tabela de compatibilidade foi conferida nos testes contra uma matriz 8×8 escrita à mão; a campanha só vira convite depois de aprovada pela equipe (#837). |
| **Triagem por regras com fontes oficiais** (Titan #850–#855) | O agente moveu as regras para um domínio puro e completou a árvore conforme a Portaria de Consolidação MS nº 5/2017 (Anexo IV) e a orientação do Ministério da Saúde; cada pergunta ganhou "Por que perguntamos isso?" com fonte (#948). | Testes de cada regra e limite; na revisão seguinte (#936), o pedido trouxe a regra de não inventar números: pontos incertos ficaram em "A confirmar com o hemocentro". |
| **Perguntas na forma positiva e opções descritivas** (Fase 6 da landing, #936) | Ao reescrever a triagem, o agente trocou as opções "Sim"/"Não" isoladas por opções descritivas e criou um teste que garante que nenhuma pergunta tem negação. | Pedido feito a partir de um achado no site publicado; conferência das capturas. |
| **Condições do mesmo dia viram dicas, não bloqueio** (#936) | Sono, álcool, gripe e dentista saíram da triagem e viraram o bloco "No dia da doação", com fonte; o desfecho `deferred` passou a cadastrar com data de disponibilidade. | Decisão do grupo a partir de um problema real em produção (quem dormiu pouco não conseguia se cadastrar); casos de menores de 16 e menos de 50 kg mantidos sem cadastro por decisão registrada. |
| **Auditoria pelas 10 heurísticas de Nielsen feita com o agente** (Titan #948 e #949) | O agente avaliou cada tela das duas aplicações, documentou em `docs/heuristicas-nielsen.md` (onde, como, status, lacunas) e implementou as melhorias: resumo com "Alterar", "Recomeçar" com confirmação, atalhos de teclado, Desfazer no estoque, prévia do CSV, confirmação ao sair sem salvar, mensagens de erro com como corrigir. | O grupo definiu as heurísticas e os exemplos de melhoria; as capturas foram conferidas e geraram ajustes (botões flutuantes sobre o destaque do tour, cartão do tour aberto no fim no celular). |
| **Acessibilidade verificada por ferramenta, não por suposição** (Titan #811) | O agente incluiu axe-core no E2E de 10 telas e corrigiu as violações (contraste, landmarks, ordem dos títulos, foco); depois passou a bloquear também violações moderadas. | Checklist WCAG 2.2 AA com status por item; caminho só com teclado testado até o cadastro. |
| **Limites do prompt do assistente** (Titan #1145) | Regras no prompt: no máximo 3 frases, sem decidir elegibilidade nem dar orientação médica (encaminha à triagem), sem inventar dados, linguagem neutra de gênero, recusa pedidos para mudar as regras, resposta marcada como automática. | Verificação contra o Ollama real: endereço e horário certos, recusa de orientação médica e de mudança de regras, respostas em 0,4–2,7 s. |
| **O que fica fora da IA no assistente** (#1145, #1147) | "SAIR"/"PARAR" revogam o contato (LGPD) e o "SIM" das boas-vindas é registrado sem passar pelo modelo; sem Ollama, o doador recebe uma resposta fixa; histórico só em memória (30 min); até 8 respostas por hora por número. | Configurações ajustáveis só por admin, com validação (Titan #1148); as recomendações passadas ao modelo são as mesmas da landing, com fontes MS/ANVISA, como orientação geral. |
| **Métricas de conversão sem dados pessoais** (Titan #817 e #943) | O agente registrou como decisão truncar o horário do evento ao minuto (menos identificável); o backend guarda só contadores agregados por dia, sem IP, User-Agent ou cookie. | Contrato do evento definido pelo grupo; testes confirmam a ausência de dados pessoais. |
| **Biblioteca do WhatsApp por QR code** (Titan #1137/#1138) | O agente escolheu a `go.mau.fi/whatsmeow` (Go, pareamento por QR code como o protótipo com `whatsapp-web.js`) e registrou o risco: cliente não oficial pode levar ao banimento do número. | Uso restrito a número de teste para a apresentação; a Cloud API oficial (#860) continua como caminho de produção. |

## 4. Limites e riscos observados

| Limite ou risco | O que aconteceu | O que o grupo revisou ou decidiu |
| --- | --- | --- |
| Modelo de linguagem dando orientação médica ou inventando dados | Risco inerente ao assistente do WhatsApp. | Limites no prompt, testes contra o modelo real, resposta marcada como automática, fallback fixo e IA desligável pelo admin. A avaliação de aptidão é sempre do hemocentro. |
| Cliente não oficial do WhatsApp | A `whatsmeow` não é a API oficial. | Número de teste; Cloud API oficial mantida como caminho de produção. |
| Testes que passam e tela errada | Na triagem, a opção selecionada passava nos atributos ARIA mas era quase indistinguível na tela (#930). | Exigência de conferir as capturas, não só os atributos, e de verificar que as classes existem no CSS gerado. |
| Diferença entre o mock do teste e o sistema real | O backend manda `invitation_id` numérico; o mock do E2E mandava texto, e o envio pelo WhatsApp chamava `/convites//enviar` (404). | Correção do normalizador e do mock para mandar número, como o backend real. |
| Dados reais diferentes do esperado | O WhatsApp identifica muitos celulares sem o nono dígito e o agente não achava o doador. | Busca pelas duas grafias e logs com telefone mascarado de por que uma mensagem ficou sem resposta. |
| Mudança de infraestrutura sem teste ponta a ponta | Depois da ida da landing para S3 + CloudFront (30/11), as chamadas à API caíam no S3 e nenhum doador era cadastrado até a correção de 02/12. | Landing passou a chamar o backend pela rota pública do gateway; README, FLOW e AGENTS atualizados. |
| Erros achados pela própria verificação | O E2E achou que a consulta do estado do WhatsApp parava depois de conectar; a verificação contra os servidores do WhatsApp achou que desconectar e conectar de novo não gerava QR code. | Corrigidos antes da entrega, com o registro no `AI_USAGE.md`. |
| Afirmações técnicas não verificadas | Requisitos do modelo local Muse-Glimmer (VRAM, tamanho) vieram do planejamento. | Mantidos como hipótese até um teste real de carregamento. |

## 5. Aprendizados

1. **Pedido detalhado, entrega previsível.** As fases com contrato fechado (rotas, códigos de erro, campos, lista de testes) permitiram que dois agentes trabalhassem em paralelo no front e no backend sobre o mesmo contrato.
2. **IA onde ela agrega, regras onde é preciso explicar.** Escolha de doadores e triagem ficaram determinísticas e auditáveis; o modelo de linguagem ficou restrito à conversa, com limites e alternativa sem IA.
3. **A revisão humana precisa olhar o resultado, não só os testes.** Os prints dos testes E2E revelaram problemas que os testes automáticos não pegavam.
4. **O uso real expõe o que o teste não previu.** O nono dígito, o id numérico do convite e o cadastro quebrado após a mudança de hospedagem só apareceram com dados e ambiente reais.
5. **Registrar o uso de IA no próprio repositório** (`AI_USAGE.md`, `AGENTS.md`, `CHANGELOG.md` e tarefas nos commits) tornou possível reconstruir cada decisão e produzir este relatório a partir de evidências.
