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

### 3.2 Cadastro de interesse e boas-vindas

1. A pessoa lê as informações da Landing Page e preenche o formulário de interesse.
2. O frontend React envia a solicitação à API do backend Node.js.
3. A API valida os campos e registra os dados necessários no banco relacional PostgreSQL.
4. Quando o provedor de WhatsApp estiver configurado e houver base legal e consentimento adequados, um bot poderá enviar uma mensagem de boas-vindas e solicitar informações adicionais.
5. O sistema confirma o recebimento e informa os próximos passos.

O bot não deve solicitar dados excessivos, declarar aptidão clínica nem substituir a triagem do hemocentro. A automação é uma funcionalidade planejada e só deve ser considerada concluída após implementação e testes.

## 4. Direção técnica do MVP

A direção técnica atual prevê frontend em React, backend em Node.js e banco de dados relacional PostgreSQL hospedado no Supabase, usando o plano gratuito para a demonstração e respeitando seus limites. Essa decisão atualiza a proposta técnica anterior que citava SQLite; a migração precisa ser verificada no repositório antes de ser marcada como concluída.

O frontend e o backend permanecem como projetos separados, comunicando-se por API. Essa separação permite reutilizar componentes de interface e evoluir cada camada de forma independente.
