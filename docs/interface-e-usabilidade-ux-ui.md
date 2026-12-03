# Interface e Usabilidade (UX/UI)

O protótipo foi elaborado no Figma para validar visualmente os principais fluxos antes da implementação.

**Protótipo atualizado no Figma:** HemoConecta — Protótipo RT02 ↗

<figure><img src=".gitbook/assets/Captura de tela 2026-10-01 152615.png" alt=""><figcaption></figcaption></figure>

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

## 7. Diretrizes visuais para a Landing Page e componentes React

A Landing Page deve funcionar como ponto de entrada informativo do HemoConecta. Recomenda-se organizar o conteúdo em: apresentação do propósito, explicação resumida de como funciona, chamada para ação, formulário de interesse, respostas a dúvidas frequentes e informações de contato ou privacidade.

### 7.1 Componentes reutilizáveis

A implementação prevista em React deve priorizar componentes reutilizáveis para manter consistência e facilitar a manutenção:

* cabeçalho e navegação;
* botão primário e botão secundário;
* campos de formulário e mensagens de validação;
* cartões de estoque e indicadores de situação;
* alertas, estados de carregamento e mensagens de sucesso ou erro;
* blocos de conteúdo e chamadas para ação da Landing Page.

### 7.2 Responsividade, acessibilidade e SEO

A interface deve funcionar em celulares, tablets e computadores. Usar contraste adequado, rótulos explícitos em formulários, navegação por teclado, textos alternativos para imagens e mensagens de erro associadas aos respectivos campos. O conteúdo deve empregar títulos semânticos e textos descritivos úteis para pessoas e mecanismos de busca.

O protótipo do Figma é uma referência de design; os componentes e fluxos descritos devem ser validados durante a implementação. Recursos planejados não devem ser apresentados como já disponíveis sem confirmação no produto.
