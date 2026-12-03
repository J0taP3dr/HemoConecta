# Especificações Técnicas

3.1 Requisitos Funcionais

**RF01 — Cadastro de usuário** O sistema deve permitir o cadastro de usuários com os dados necessários para identificação e utilização dos recursos da plataforma.

**RF02 — Autenticação de operadores e gestores** O sistema deve permitir login e controle de acesso para usuários responsáveis pelo painel administrativo.

**RF03 — Perfil do doador** O sistema deve permitir que o doador consulte e mantenha informações do seu perfil.

**RF04 — Visualização do estoque de sangue** O sistema deve apresentar os níveis de estoque separados por tipo sanguíneo, utilizando indicadores visuais de fácil interpretação.

**RF05 — Atualização do estoque** O painel administrativo deve permitir que operadores autorizados atualizem a situação do estoque de cada tipo sanguíneo.

**RF06 — Histórico de doações** O sistema deve permitir o registro e a consulta do histórico de doações do usuário.

**RF07 — Acompanhamento da próxima doação** O sistema deve apresentar ao usuário uma estimativa da próxima data em que poderá voltar a doar, deixando claro que a confirmação da aptidão ocorre no hemocentro.

**RF08 — Pré-triagem orientativa** O sistema deve disponibilizar um fluxo de perguntas e respostas para esclarecer dúvidas frequentes antes da doação.

**RF09 — Atendimento automatizado pelo WhatsApp** O sistema deve disponibilizar respostas automatizadas para dúvidas e orientações previamente definidas no fluxo do bot.

**RF10 — Criação de campanhas** O painel administrativo deve permitir criar comunicados e campanhas de convocação.

**RF11 — Segmentação de doadores** O sistema deve permitir direcionar convocações considerando, quando disponível e autorizado, informações como tipo sanguíneo e condição de elegibilidade temporal cadastrada no sistema.

**RF12 — Envio de mensagens via WhatsApp** O sistema deve integrar-se ao serviço de mensageria para realizar o envio das campanhas aos usuários selecionados.

**RF13 — Apoio de IA na elaboração de mensagens** A aplicação pode utilizar uma API de Inteligência Artificial para sugerir ou revisar textos de campanhas, mantendo a decisão final de envio sob responsabilidade do operador.

**RF14 — Confirmação antes de ações importantes** O sistema deve apresentar confirmação antes de operações como finalizar cadastro, disparar campanhas ou excluir informações.

#### 3.2 Requisitos Não Funcionais

**RNF01 — Desempenho** As ações principais do painel devem responder, em condições normais de uso, preferencialmente em até 2 segundos.

**RNF02 — Responsividade** A interface deve adaptar-se a computadores, tablets e smartphones sem comprometer a legibilidade ou a execução das funções principais.

**RNF03 — Segurança de acesso** As áreas administrativas devem exigir autenticação. Senhas não devem ser armazenadas em texto simples e as comunicações devem utilizar HTTPS quando a aplicação estiver publicada.

**RNF04 — Privacidade e LGPD** O sistema deve coletar somente os dados necessários ao funcionamento da solução, informar sua finalidade e permitir tratamento compatível com a Lei Geral de Proteção de Dados.

**RNF05 — Acessibilidade e legibilidade** A interface deve priorizar contraste adequado, textos compreensíveis, hierarquia visual e componentes que possam ser utilizados em diferentes tamanhos de tela.

**RNF06 — Consistência visual** Botões, formulários, mensagens, cartões e estados visuais devem seguir um padrão comum em toda a aplicação.

**RNF07 — Disponibilidade do serviço de mensagens** Falhas temporárias na integração com o WhatsApp não devem impedir o acesso às demais funcionalidades da plataforma. O sistema deve informar quando um envio não puder ser concluído.

**RNF08 — Manutenibilidade** O código deve ser organizado de forma modular e seguir padrões automáticos de lint e formatação.

**RNF09 — Compatibilidade** A aplicação web deve funcionar nas versões atuais dos principais navegadores modernos.

**RNF10 — Clareza das mensagens de erro** Erros de validação ou operação devem ser apresentados em linguagem simples, informando o que ocorreu e como o usuário pode corrigir a situação.

***

## 4. Requisitos complementares da Landing Page e integrações

**RF15 — Apresentação do projeto:** a Landing Page deve explicar a finalidade do HemoConecta, seu funcionamento e os próximos passos em linguagem clara.

**RF16 — Manifestação de interesse:** o visitante deve poder enviar um formulário com os dados estritamente necessários para iniciar o contato.

**RF17 — Validação e registro via API:** o backend deve validar a solicitação antes de persistir os dados no banco relacional.

**RF18 — Boas-vindas automatizadas (planejado):** quando a integração com o WhatsApp estiver configurada e autorizada, o sistema poderá enviar uma mensagem inicial e solicitar informações complementares.

### 4.1 Regras técnicas e critérios de aceite

* A validação deve ocorrer no frontend para orientar o usuário e no backend para proteger a aplicação.
* Falhas da API devem produzir mensagens compreensíveis, sem expor detalhes internos ou segredos.
* O formulário deve informar a finalidade da coleta de dados e evitar campos desnecessários.
* O envio de mensagens depende da configuração do provedor, das autorizações necessárias e das regras aplicáveis ao canal.
* Requisitos de SEO devem ser verificados por meio de títulos e descrições adequados, hierarquia semântica, textos alternativos e experiência móvel.
* A integração automatizada não deve classificar clinicamente a aptidão para doação.

### 4.2 Estado de implementação

Os requisitos acima descrevem o comportamento esperado. Cada item deve ser marcado como implementado somente após evidência no código e teste correspondente. A arquitetura-alvo é React no frontend, Node.js no backend e PostgreSQL via Supabase; a referência anterior a SQLite representa a configuração documentada anteriormente e deve ser reconciliada com o repositório.
