# Interface e Usabilidade (UX/UI)

O protótipo foi elaborado no Figma para validar visualmente os principais fluxos antes da implementação.

**Protótipo atualizado no Figma:** HemoConecta — Protótipo RT02 ↗

<figure><img src=".gitbook/assets/Captura de tela 2026-10-01 152615.png" alt="Protótipo do painel no Figma (RT02)"><figcaption><p>Protótipo do painel no Figma (RT02, 01/10/2026). As telas implementadas estão na seção 7.</p></figcaption></figure>

<figure><img src=".gitbook/assets/Captura de tela 2026-09-29 130008.png" alt="Protótipo das telas do doador no Figma (RT02)"><figcaption><p>Protótipo das telas do doador no Figma (RT02, 29/09/2026). Na versão publicada, o perfil com contagem regressiva deu lugar à data estimada no fim da triagem, e a convocação passou a ser feita pelo WhatsApp do hemocentro.</p></figcaption></figure>

O fluxo da interface, desenhado no Figma, concentra-se na jornada do doador.

Para atender à RT02, o protótipo representa os principais pontos da experiência:

* **5.1 Login / Entrada:** Tela responsável pelo acesso dos usuários autorizados ao sistema, utilizando campos objetivos, identificação clara da ação principal e mensagens de validação.
* **5.2 Painel principal e estoque:** Apresenta de forma visual a situação dos tipos sanguíneos e oferece acesso rápido às principais funções. O objetivo é permitir que a situação do estoque seja compreendida com pouco esforço.
* **5.3 Pré-triagem / orientação:** Fluxo destinado a esclarecer dúvidas comuns antes do deslocamento ao hemocentro. As perguntas são apresentadas de forma progressiva e em linguagem simples, reduzindo carga cognitiva.
* **5.4 Perfil e histórico do doador:** Área destinada às informações do usuário, histórico de doações e acompanhamento da próxima data estimada para uma nova doação.
* **5.5 Campanhas e convocação:** Área operacional em que o responsável pode criar uma campanha, selecionar o público adequado, revisar a mensagem e confirmar o envio.
* **5.6 Resultado e feedback das ações:** As operações importantes apresentam retorno visual ao usuário, indicando sucesso, erro, pendência ou necessidade de correção.

#### 6. Rastreabilidade dos Princípios de Usabilidade

Os princípios de usabilidade definidos na RT01 foram mantidos e passaram a ser relacionados diretamente às funcionalidades e telas do sistema.

| Princípio de usabilidade                                             | Aplicação no HemoConecta                                                                                                                            |
| -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Visibilidade do status do sistema**                             | Estoques são exibidos por situação visual; operações de cadastro e envio apresentam feedback de processamento, sucesso ou falha.                    |
| **2. Correspondência entre sistema e mundo real**                    | A interface utiliza termos conhecidos pelo público e evita apresentar linguagem técnica sem explicação.                                             |
| **3. Controle e liberdade do usuário**                               | O usuário pode voltar, cancelar fluxos e revisar informações antes de confirmar ações importantes.                                                  |
| **4. Consistência e padrões**                                        | Botões, cores, títulos, formulários e mensagens seguem o mesmo padrão visual entre as telas.                                                        |
| **5. Prevenção de erros**                                            | Campos são validados e ações críticas, como disparar uma campanha, exigem confirmação antes de serem executadas.                                    |
| **6. Reconhecimento em vez de memorização**                          | Informações como situação do estoque, histórico e próxima doação permanecem visíveis sem exigir que o usuário memorize datas ou estados anteriores. |
| **7. Design estético e minimalista**                                 | A interface prioriza informações relevantes, hierarquia visual e poucos elementos por etapa.                                                        |
| **8. Ajudar o usuário a reconhecer, diagnosticar e recuperar erros** | Mensagens de erro informam o problema e indicam a correção necessária, evitando mensagens técnicas sem orientação.                                  |

Esses princípios deverão ser novamente verificados durante os testes de usabilidade das próximas etapas.

***

## 7. Telas implementadas

As telas abaixo são capturas da versão publicada, geradas automaticamente pelos testes E2E (Playwright) com dados fictícios. Cada teste também gera a versão para celular.

### 7.1 Landing do doador

Uma pergunta por tela, opções grandes com marcação, barra de progresso e "Por que perguntamos isso?" em cada passo.

<figure><img src=".gitbook/assets/telas/landing-01-boas-vindas.jpg" alt="Página inicial de boas-vindas"><figcaption><p>Página inicial de boas-vindas</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/landing-03-pergunta-idade.jpg" alt="Pergunta da triagem com progresso e ajuda contextual"><figcaption><p>Pergunta da triagem com progresso e ajuda contextual</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/landing-12-interrupcao-definitiva.jpg" alt="Impedimento definitivo: a triagem para e convida a pessoa a ajudar de outro jeito"><figcaption><p>Impedimento definitivo: a triagem para e convida a pessoa a ajudar de outro jeito</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/landing-34-resumo-respostas.jpg" alt="Resumo das respostas antes do envio, com opção de alterar cada uma (prevenção de erros)"><figcaption><p>Resumo das respostas antes do envio, com opção de alterar cada uma (prevenção de erros)</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/landing-19-formulario-com-autorizacao.jpg" alt="Cadastro com dados mínimos e autorização explícita de contato pelo WhatsApp (LGPD)"><figcaption><p>Cadastro com dados mínimos e autorização explícita de contato pelo WhatsApp (LGPD)</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/landing-09-cadastro-disponivel-a-partir.jpg" alt="Cadastro recebido com a data estimada a partir da qual a pessoa poderá doar"><figcaption><p>Cadastro recebido com a data estimada a partir da qual a pessoa poderá doar</p></figcaption></figure>

### 7.2 Sistema do hemocentro

<figure><img src=".gitbook/assets/telas/admin-01-login.jpg" alt="Login da equipe (titan-iam)"><figcaption><p>Login da equipe (titan-iam)</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/admin-10-painel-de-estoques.jpg" alt="Painel de estoques: resumo e alertas por gravidade (cor + nome do nível)"><figcaption><p>Painel de estoques: resumo e alertas por gravidade (cor + nome do nível)</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/admin-30-estoque-editando.jpg" alt="Atualização do estoque: escolha do nível de cada tipo, com unidades opcionais"><figcaption><p>Atualização do estoque: escolha do nível de cada tipo, com unidades opcionais</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/admin-79-csv-previa.jpg" alt="Importação CSV com prévia (atual × novo) e problemas por linha antes de enviar"><figcaption><p>Importação CSV com prévia (atual × novo) e problemas por linha antes de enviar</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/admin-40-historico.jpg" alt="Histórico do estoque com filtros por tipo e período"><figcaption><p>Histórico do estoque com filtros por tipo e período</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/admin-50-sugerir-campanha.jpg" alt="Sugerir campanha: hemocentro, tipo, raio, limite e data"><figcaption><p>Sugerir campanha: hemocentro, tipo, raio, limite e data</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/admin-51-campanha-sugerida.jpg" alt="Campanha sugerida: candidatos avaliados, excluídos por motivo e lista ranqueada com explicação"><figcaption><p>Campanha sugerida: candidatos avaliados, excluídos por motivo e lista ranqueada com explicação</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/admin-54-confirmar-aprovacao.jpg" alt="Confirmação antes de aprovar a campanha"><figcaption><p>Confirmação antes de aprovar a campanha</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/admin-62-convites.jpg" alt="Convites da campanha aprovada, com prévia da mensagem e situação de cada envio"><figcaption><p>Convites da campanha aprovada, com prévia da mensagem e situação de cada envio</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/admin-99-convites-4-lote-concluido.jpg" alt="Envio em lote concluído, com a lista de convites atualizada"><figcaption><p>Envio em lote concluído, com a lista de convites atualizada</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/admin-98-whatsapp-3-conectado.jpg" alt="WhatsApp do hemocentro conectado (número mascarado)"><figcaption><p>WhatsApp do hemocentro conectado (número mascarado)</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/admin-98-whatsapp-5-assistente.jpg" alt="Configurações do assistente: IA, modelo, limite de respostas, ritmo do lote e boas-vindas"><figcaption><p>Configurações do assistente: IA, modelo, limite de respostas, ritmo do lote e boas-vindas</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/admin-60-doadores.jpg" alt="Lista de doadores com telefone mascarado, situação do contato e último convite"><figcaption><p>Lista de doadores com telefone mascarado, situação do contato e último convite</p></figcaption></figure>
<figure><img src=".gitbook/assets/telas/admin-82-tour-indice.jpg" alt="Modo apresentação: tour das 10 heurísticas de Nielsen, navegando pelas telas reais"><figcaption><p>Modo apresentação: tour das 10 heurísticas de Nielsen, navegando pelas telas reais</p></figcaption></figure>

## 8. Avaliação de usabilidade aplicada

As duas aplicações foram auditadas tela a tela pelas **10 heurísticas de Nielsen**, e as melhorias viraram código e testes:

| Heurística | Exemplos implementados |
| --- | --- |
| 1. Visibilidade do status | Barra de progresso na triagem; "Dados de HH:MM" e "salvo às HH:MM"; progresso do envio em lote; situação da conexão do WhatsApp |
| 2. Correspondência com o mundo real | Níveis "crítico / baixo / adequado / alto"; perguntas em linguagem simples; datas por extenso |
| 3. Controle e liberdade | Voltar e alterar respostas; **Desfazer** após salvar o estoque; pausar o envio em lote; sair (`#/sair` ou SAIR) a qualquer momento |
| 4. Consistência e padrões | Mesma identidade visual e componentes (Atomic Design) nas duas aplicações |
| 5. Prevenção de erros | Resumo antes de cadastrar; prévia do CSV; confirmação para aprovar, descartar, desativar e "Sair sem salvar?" |
| 6. Reconhecimento em vez de memorização | Filtros guardados na URL; "Vistos recentemente"; data da próxima doação calculada pelo sistema |
| 7. Flexibilidade e eficiência | Atalhos de teclado (`?`, `/`, `g p`, `g c`…); atalho "Sugerir campanha" direto dos alertas |
| 8. Estética e minimalismo | Uma pergunta por tela; só as informações da tarefa atual |
| 9. Reconhecer e recuperar erros | Mensagens com causa + ação e "Tentar de novo"; erros ligados ao campo |
| 10. Ajuda e documentação | Página de ajuda por tarefa, ícones de ajuda contextual e o tour das heurísticas |

A landing também segue o checklist **WCAG 2.2 AA** (contraste, foco visível, "pular para o conteúdo", rótulos, alvos grandes), verificado com testes automáticos de acessibilidade (axe-core).

## 9. Diretrizes visuais e componentes React

A Landing Page funciona como ponto de entrada informativo: propósito, como funciona, chamada para ação, triagem, cadastro, ajuda e privacidade.

### 9.1 Componentes reutilizáveis (Atomic Design)

Os dois fronts seguem Atomic Design (`atoms`, `molecules`, `organisms`, `templates`, `pages`):

* cabeçalho e navegação;
* botões primário e secundário, `OptionButton` com marcação;
* campos de formulário com máscara (telefone, CEP) e mensagens de validação;
* cartões de estoque e selos de nível;
* alertas, estados de carregamento, sucesso e erro;
* diálogos de confirmação nativos (`<dialog>`) com foco preso.

### 9.2 Responsividade, acessibilidade e SEO

As telas funcionam em celulares, tablets e computadores (testes E2E em desktop e iPhone 13). A landing tem título e descrição por página, hierarquia semântica de títulos, textos alternativos e navegação completa por teclado.
