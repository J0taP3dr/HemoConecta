---
description: >-
  Arquitetura técnica, responsabilidades dos módulos e fluxo de dados do
  HemoConecta.
---

# Arquitetura do Sistema

## 1. Visão geral

O HemoConecta é planejado como uma aplicação web responsiva organizada em camadas. A arquitetura separa a interface, as regras de negócio, a persistência de dados e as integrações externas, facilitando manutenção, testes e evolução do projeto.

> **Estado da arquitetura:** React no frontend, Node.js no backend e PostgreSQL hospedado no Supabase representam a direção técnica definida para o MVP de demonstração. A documentação anterior mencionava SQLite; essa configuração deve ser tratada como versão anterior até que a migração para PostgreSQL esteja concluída e validada no repositório.

## 2. Tecnologias e responsabilidades

| Camada         | Tecnologia definida                                  | Responsabilidade                                                                          |
| -------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Frontend       | React, HTML e CSS                                    | Interface do doador e painel operacional, com componentes reutilizáveis.                  |
| Backend        | Node.js e API REST                                   | Regras de negócio, validação, autenticação e coordenação dos serviços.                    |
| Banco de dados | PostgreSQL via Supabase                              | Persistência relacional para usuários, estoque, campanhas e registros necessários ao MVP. |
| Mensageria     | Integração com WhatsApp, planejada via Evolution API | Envio e acompanhamento de mensagens, conforme configuração e autorização disponíveis.     |
| IA no produto  | Serviço de IA via API, se habilitado                 | Apoio opcional à redação de campanhas; não toma decisões clínicas.                        |
| Prototipação   | Figma                                                | Referência visual para os fluxos e componentes da interface.                              |

## 3. Frontend React

O frontend será estruturado como um projeto React independente do backend. A interface deve ser composta por componentes reutilizáveis — como cabeçalho, navegação, cartões de estoque, campos de formulário, alertas, botões e indicadores de estado — para manter consistência visual e reduzir duplicação.

A Landing Page terá papel central na apresentação do projeto: explicar a finalidade do HemoConecta, mostrar como funciona, orientar o visitante e direcioná-lo à ação de cadastro ou manifestação de interesse. A estrutura de conteúdo, os títulos, as descrições e os textos devem considerar boas práticas de SEO para facilitar a descoberta orgânica, sem prometer posicionamento garantido nos mecanismos de busca.

## 4. Backend Node.js e API

O backend em Node.js permanece separado do frontend. A API REST será responsável por validar entradas, aplicar regras de negócio, controlar permissões, acessar o banco de dados e coordenar integrações. O frontend não deve conectar-se diretamente ao banco usando credenciais privilegiadas.

### Fluxo de interesse e contato

1. A pessoa acessa a Landing Page e entende a proposta do HemoConecta.
2. Preenche o formulário com os dados estritamente necessários e envia seu interesse.
3. O frontend encaminha os dados à API Node.js por uma conexão segura.
4. O backend valida e registra a solicitação no banco, respeitando as regras de privacidade.
5. Quando a integração de mensageria estiver configurada e houver consentimento adequado, o sistema pode iniciar um contato de boas-vindas pelo bot e solicitar informações adicionais.
6. O sistema apresenta confirmação ou mensagem de erro, sem expor dados pessoais desnecessários.

O fluxo automatizado deve ser implementado apenas quando a API, o provedor de mensagens, os modelos de mensagem e as autorizações aplicáveis estiverem configurados. A documentação descreve o comportamento planejado; não significa que a integração já esteja implementada.

## 5. Banco de dados relacional: PostgreSQL + Supabase

Para o MVP de demonstração, a direção escolhida é PostgreSQL utilizando o plano gratuito do Supabase, sujeito aos limites e condições vigentes do serviço. O modelo relacional deve organizar entidades como usuários, perfis de doadores, registros de estoque, campanhas e eventos de contato, definindo chaves, relacionamentos e restrições de integridade.

A migração de SQLite para PostgreSQL precisa ser confirmada no código e testada antes de ser descrita como concluída. Segredos, chaves administrativas e credenciais de banco não devem ser expostos no frontend nem enviados ao repositório.

## 6. Fluxo principal da aplicação

1. O usuário interage com o frontend React.
2. O frontend envia uma solicitação à API REST Node.js.
3. O backend autentica e valida a operação, quando aplicável.
4. O backend consulta ou atualiza o PostgreSQL.
5. Quando necessário e autorizado, o backend aciona a integração de mensageria.
6. O resultado retorna ao frontend para exibição de feedback.

## 7. Segurança, privacidade e limites clínicos

* Aplicar autenticação e autorização nas áreas administrativas.
* Validar dados no frontend para usabilidade e novamente no backend para segurança.
* Utilizar HTTPS em ambientes publicados e proteger segredos por variáveis de ambiente.
* Coletar apenas os dados necessários, explicar a finalidade do tratamento e observar a LGPD.
* Registrar erros operacionais sem incluir dados pessoais desnecessários nos logs.
* Tratar a pré-triagem como orientação informativa: ela não confirma aptidão para doação.
* A decisão clínica definitiva permanece com os profissionais do hemocentro.

## 8. Diagrama de arquitetura

<figure><img src=".gitbook/assets/WhatsApp Image 2026-10-29 at 16.37.02.jpeg" alt=""><figcaption></figcaption></figure>

O diagrama deve ser atualizado quando a implementação final de frontend, backend, banco de dados ou mensageria divergir desta arquitetura planejada.
