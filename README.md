# JC-Prospect AI

**Plataforma de prospecção comercial com IA, CRM e geração de sites.**

Criei o JC-Prospect AI para reunir três etapas de um fluxo comercial. A plataforma organiza empresas encontradas na pesquisa, acompanha o trabalho com cada lead no CRM e permite preparar uma prévia de site para compor uma proposta.

![Vitrine do JC-Prospect AI com prévias desktop e mobile do site da hamburgueria fictícia Brasa Viva](imagens/vitrine.webp)

*Captura da vitrine de demonstração, com empresa fictícia.*

## O fluxo de trabalho

1. **Pesquisar e qualificar.** A plataforma normaliza os resultados, trata duplicatas e apresenta uma pontuação com critérios explícitos para ajudar a priorizar empresas.
2. **Acompanhar no CRM.** A equipe organiza leads em um quadro Kanban, registra tarefas e consulta o histórico para retomar a negociação.
3. **Preparar uma proposta.** O editor reúne a prévia do site, as versões e a exportação. A proposta pode ser revisada antes de seguir para o cliente.

## Decisões técnicas

- **Isolamento por organização.** A aplicação web usa Next.js e TypeScript, com Supabase e políticas de acesso no PostgreSQL para separar os dados das organizações.
- **Processamento em segundo plano.** Uma fila separa tarefas de prospecção e geração da navegação no aplicativo.
- **Controle de créditos.** O fluxo reserva créditos quando uma operação começa e confirma ou libera a reserva conforme o resultado. Eventos repetidos de confirmação são tratados de forma idempotente.
- **Prévia isolada.** O editor e a visualização do conteúdo gerado usam origens separadas.

## Estado do projeto

O projeto está em homologação interna. Os fluxos foram exercitados em ambiente de teste, com integrações externas simuladas. A implantação pública, a operação com provedores reais e o processamento de pagamentos reais seguem pendentes.

**Tecnologias:** TypeScript, Next.js, PostgreSQL, Supabase e Playwright.

[João Carlos · Portfólio](https://sondev-joao-carlos.github.io/#projetos)
