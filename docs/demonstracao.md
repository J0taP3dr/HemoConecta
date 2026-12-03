---
description: Roteiro da apresentação do HemoConecta funcionando em produção.
---

# Demonstração

## Endereços

| O quê | Endereço | Acesso |
| --- | --- | --- |
| Landing do doador | [hemo-conecta.zoryuz.com](https://hemo-conecta.zoryuz.com) | aberto |
| Sistema do hemocentro | [hemo-admin.zoryuz.com](https://hemo-admin.zoryuz.com) | e-mail e senha da equipe (organização "Usabilidade") |

## Antes de começar

* Entrar no sistema do hemocentro com uma conta de papel **admin**.
* Conferir em **WhatsApp** se a situação é "Conectado" (se não, ler o QR code com o celular do hemocentro).
* Se o ambiente estiver vazio: **Hemocentros → Carregar capitais (demonstração)** cria os hemocentros coordenadores das 27 capitais com estoques fictícios (a operação é idempotente).
* Ter à mão um celular com WhatsApp para fazer o papel do doador.

## Roteiro (cerca de 10 minutos)

1. **O problema (landing).** Abrir a landing e mostrar a proposta: triagem orientativa, sem diagnóstico.
2. **Triagem do doador.** Responder às perguntas, mostrar "Por que perguntamos isso?", um prazo temporário (ex.: tatuagem recente) e o **resumo editável** antes do envio.
3. **Cadastro com consentimento.** Preencher com o celular da demonstração e marcar a autorização de contato. Mostrar a data estimada da próxima doação. Se as boas-vindas estiverem ligadas, a mensagem chega no WhatsApp: responder **SIM**.
4. **Painel de estoques (equipe).** Mostrar o resumo de tipos críticos e baixos, os alertas e os cartões por hemocentro.
5. **Atualizar o estoque.** Alterar o nível de um tipo e mostrar "salvo às HH:MM" e **Desfazer**; mostrar a importação CSV com prévia e o histórico.
6. **Sugerir campanha.** A partir de um alerta, clicar em "Sugerir campanha": mostrar candidatos avaliados, excluídos por motivo e a **explicação** de cada doador sugerido (tipo, distância, intervalo). Reforçar: regras determinísticas, sem IA.
7. **Aprovar e convidar.** Aprovar com confirmação, abrir a aba **Convites** e enviar pelo WhatsApp (um a um ou **Enviar todos os pendentes**, com progresso e pausa).
8. **Assistente.** No celular do doador, perguntar algo como "qual o endereço?" ou "posso doar se tomei remédio?": o assistente responde com os dados do convite e encaminha dúvidas de saúde para a triagem. Enviar **SAIR** mostra a revogação do contato (LGPD).
9. **Usabilidade.** Opções → **Modo apresentação** → Tour das heurísticas: os 10 princípios de Nielsen mostrados nas telas reais. O botão "Abrir a landing em modo apresentação" mostra o tour da landing, com envio simulado.

## Mensagens-chave

* Transparência do estoque + convocação segmentada + triagem orientativa, numa só experiência.
* Decisões sobre pessoas (quem convidar) são **regras explicáveis**; a IA só conversa, com limites.
* Privacidade desde o início: consentimento versionado, IP só em hash, telefone mascarado, saída a qualquer momento.
* A palavra final sobre a aptidão é sempre do hemocentro.
