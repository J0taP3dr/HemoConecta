# Engenharia e Qualidade

7\. Uso de Inteligência Artificial no Projeto

A IA aparece no projeto de duas formas distintas.

**7.1 IA utilizada no processo de desenvolvimento**

Ferramentas de IA podem apoiar o grupo na organização de requisitos, revisão textual, geração de ideias, desenvolvimento de código, validação de fluxos e revisão de interface. Todo conteúdo produzido com apoio de IA deve ser revisado pelo grupo antes de ser incorporado ao projeto.

**7.2 IA integrada ao produto**

No HemoConecta, a IA poderá apoiar principalmente a **elaboração de mensagens de campanha**, tornando os textos mais claros, objetivos e adequados ao contexto informado pelo operador.

A IA não deve decidir a aptidão clínica de um doador. Informações relacionadas à pré-triagem devem seguir regras previamente estabelecidas e deixar explícito que a avaliação final ocorre no hemocentro.

#### 8. Repositório do Projeto

**GitHub:** [https://github.com/charlen/hemo-conecta](https://github.com/charlen/hemo-conecta)

O repositório é utilizado para manter o código versionado, registrar a evolução do projeto e concentrar os arquivos relacionados à implementação.

#### 9. Configuração de Qualidade de Código

Foram definidas configurações de lint e formatação para manter consistência no desenvolvimento.

**ESLint**

```
{
  "env": {
    "browser": true,
    "es2021": true,
    "node": true
  },
  "extends": [
    "eslint:recommended"
  ],
  "parserOptions": {
    "ecmaVersion": "latest",
    "sourceType": "module"
  },
  "rules": {
    "no-unused-vars": "warn",
    "no-console": "off",
    "semi": ["error", "always"],
    "quotes": ["error", "double"]
  }
}
```

**Prettier**

```
{
  "semi": true,
  "singleQuote": false,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 80
}
```

Essas configurações ajudam a identificar problemas simples durante o desenvolvimento e mantêm a base de código padronizada entre os integrantes.

#### 10. Diretrizes de Interface — Material Design 3

O protótipo utiliza como referência as recomendações do Google Material Design 3.

> **Prompt utilizado para apoio ao design:** Atue como um UI/UX Designer especialista nas diretrizes do Google Material Design 3. Gere a estrutura de interface web responsiva para a aplicação HemoConecta, focada em doação de sangue. Utilize uma paleta de cores dinâmica com a cor primária vermelha (#D9381E). A interface deve conter cartões com cantos arredondados, sombras de elevação suaves e botões preenchidos para as chamadas de ação principal, como “Confirmar Cadastro”. Siga as regras de contraste, consistência e acessibilidade do Material Design 3.

O prompt funciona como referência inicial. As decisões finais de interface são revisadas pelo grupo para manter coerência com os requisitos do projeto e com os princípios de usabilidade definidos.

#### 11. Planejamento de Tarefas

O planejamento foi estruturado para demonstrar a evolução do projeto ao longo das revisões técnicas.

| Etapa                             | Atividades principais                                                                                                | Entregável / resultado                 | Situação      |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------- | ------------- |
| **RT01 — Escopo e problema**      | Formação do grupo, definição do problema, pesquisa inicial, proposta de solução e Lean Canvas.                       | Escopo inicial e Lean Canvas.          | Concluído     |
| **RT02 — Requisitos e protótipo** | Revisão do escopo, requisitos funcionais e não funcionais, arquitetura, protótipo Figma, GitHub e padrões de código. | Documentação técnica da RT02.          | Concluído     |
| **Desenvolvimento inicial**       | Estruturação do frontend, backend, banco, autenticação e componentes principais.                                     | Primeira versão executável.            | Próxima etapa |
| **Integração de mensageria**      | Integração com Evolution API e testes de envio pelo WhatsApp.                                                        | Fluxo de comunicação funcional.        | Planejado     |
| **Integração de IA**              | Implementação do apoio à redação de campanhas e validação das restrições de uso.                                     | Recurso de IA integrado.               | Planejado     |
| **Testes**                        | Testes unitários, validação de requisitos, testes de usabilidade e correções.                                        | Evidências e relatório de testes.      | Planejado     |
| **RT03 — Consolidação**           | Versão alfa/beta, documentação do uso de IA, avaliação dos princípios de usabilidade e melhorias.                    | Entrega RT03.                          | Planejado     |
| **Publicação e banca**            | Deploy, documentação final, métricas e preparação da demonstração.                                                   | Versão final acessível e apresentação. | Planejado     |

A equipe poderá utilizar o próprio GitHub Projects, Trello, Notion ou outra ferramenta equivalente para detalhar tarefas individuais conforme a implementação avançar.

#### 12. Conclusão da RT02

Nesta revisão técnica, o HemoConecta evoluiu de uma proposta conceitual para uma solução com requisitos, arquitetura, interface e processo de desenvolvimento definidos.

A RT02 consolida:

* o escopo revisado do projeto;
* o Lean Canvas atualizado;
* requisitos funcionais e não funcionais;
* arquitetura com frontend, backend, banco de dados, mensageria e IA;
* protótipo no Figma;
* aplicação rastreável de princípios de usabilidade;
* repositório GitHub;
* configurações de qualidade de código;
* planejamento das próximas etapas.

Com essa base, a próxima fase será concentrada na implementação, integração dos módulos e realização dos primeiros testes, mantendo como princípio central que a tecnologia deve reduzir a distância entre a intenção de doar e a doação efetiva, sem substituir a avaliação profissional realizada pelos serviços de hemoterapia.

***

## 12. Stack técnica e separação de projetos

| Área           | Tecnologia ou ferramenta | Uso previsto                                                                        |
| -------------- | ------------------------ | ----------------------------------------------------------------------------------- |
| Frontend       | React                    | Construção da Landing Page e das telas da aplicação com componentes reutilizáveis.  |
| Backend        | Node.js                  | API, validações e regras de negócio, separado do frontend.                          |
| Banco de dados | PostgreSQL via Supabase  | Banco relacional para o MVP de demonstração, sujeito aos limites do plano gratuito. |
| Mensageria     | WhatsApp / Evolution API | Automação de mensagens, quando configurada e autorizada.                            |
| Versionamento  | Git e GitHub             | Histórico de código, colaboração e revisão.                                         |
| Design         | Figma                    | Prototipação e referência de interface.                                             |

A documentação anterior mencionava SQLite. A direção atual é PostgreSQL via Supabase; a mudança deve ser considerada concluída somente depois de confirmar a configuração no código, aplicar a migração e executar testes de persistência. Frontend e backend devem permanecer separados e comunicar-se pela API, sem expor credenciais privilegiadas no navegador.

## 13. Ferramentas de IA no processo de desenvolvimento

As ferramentas de IA utilizadas para pesquisar e desenvolver o projeto são distintas das funcionalidades de IA que eventualmente poderão existir dentro do HemoConecta.

### 13.1 Pesquisa e planejamento — Google AI Mode

O Google AI Mode pode ser usado como apoio à pesquisa exploratória, comparação de abordagens e levantamento inicial de referências. Recomenda-se separar as conversas por assunto, registrar as fontes consultadas e verificar afirmações técnicas em documentação oficial. Disponibilidade, limites e recursos gratuitos podem variar; não devem ser tratados como ilimitados sem confirmação nos termos atuais do serviço.

### 13.2 Agente de programação — Cline

O Cline é um agente de programação que pode auxiliar na leitura e alteração de arquivos do projeto, execução de tarefas e trabalho dentro do editor. As ações devem ser revisadas pelo grupo, especialmente alterações que afetem dependências, segurança, banco de dados ou arquivos de configuração. O uso depende do modelo e do provedor configurados.

### 13.3 Modelo local — Muse-Glimmer

O grupo considera executar localmente o modelo Muse-Glimmer, descrito no planejamento como modelo de aproximadamente 30 bilhões de parâmetros e arquivo em torno de 20 GB, em uma GPU RTX 4090 com 24 GB de VRAM. Esses números devem ser confirmados na ficha técnica e no formato exato do modelo: tamanho do arquivo não equivale ao uso total de VRAM. Memória adicional pode ser necessária para contexto, cache e execução, e quantização pode alterar os requisitos.

Antes de adotá-lo como configuração validada, realizar um teste real de carregamento e registrar versão, quantização, consumo de VRAM, velocidade e qualidade das respostas. Não inserir credenciais ou dados pessoais reais nos prompts de teste.

### 13.4 IA integrada ao produto versus IA de desenvolvimento

Google AI Mode, Cline e o modelo local são ferramentas de apoio ao trabalho do grupo. São diferentes de qualquer serviço de IA que venha a ser integrado à aplicação para auxiliar na redação de campanhas. Nenhuma dessas ferramentas deve decidir se uma pessoa está apta a doar sangue; a avaliação final pertence aos profissionais do hemocentro.

## 14. Checklist de validação técnica

* [ ] Confirmar a separação dos projetos React e Node.js no repositório.
* [ ] Confirmar se a migração de SQLite para PostgreSQL/Supabase foi implementada e testada.
* [ ] Validar formulários no cliente e no servidor.
* [ ] Proteger credenciais por variáveis de ambiente e impedir sua inclusão no Git.
* [ ] Testar os principais fluxos em telas móveis e desktop.
* [ ] Validar mensagens de erro, carregamento e sucesso.
* [ ] Testar a integração de WhatsApp apenas quando houver configuração e autorização adequadas.
* [ ] Revisar manualmente código e conteúdo produzidos com apoio de IA.
