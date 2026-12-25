# Projetos

[English](../en/projects.md) · **Português** · [Voltar ao perfil](../README.pt-BR.md)

Uma seleção de trabalhos recentes. Nos projetos privados, nomes de clientes e detalhes internos ficaram de fora.

## Sistemas de negócio

### Plataforma de assinaturas de associados

*Em produção · cliente privado*

- **Necessidade:** levar para o ambiente digital a adesão, o contrato e a cobrança mensal de associados.
- **Solução:** cadastro online, contratos, cobrança recorrente e portal do cliente em um só fluxo.
- **Destaques técnicos:** máquina de estados para o ciclo da assinatura, webhooks, jobs idempotentes, testes de ponta a ponta e de acessibilidade.
- **Tecnologias:** Ruby on Rails, Hotwire, PostgreSQL, Solid Queue, Tailwind CSS, S3, Docker

### Gestão de associação

*Em produção · cliente privado*

- **Necessidade:** reunir em um só lugar associados, contribuições, processos jurídicos e documentos oficiais.
- **Solução:** sistema de gestão com permissões, histórico de alterações e emissão de documentos em PDF.
- **Destaques técnicos:** trilha de auditoria, base comum para documentos e deploy sem parada.
- **Tecnologias:** Ruby on Rails, Hotwire, Bootstrap, PostgreSQL, Solid Queue

### SaaS de conformidade no trabalho

*Projeto privado*

- **Necessidade:** apoiar empresas na gestão de riscos ocupacionais e em pesquisas com funcionários.
- **Solução:** plataforma B2B com pesquisas, importação de dados e extração de documentos assistida por IA.
- **Destaques técnicos:** isolamento entre clientes, processamento em etapas e revisão humana.
- **Tecnologias:** Ruby on Rails, Hotwire, PostgreSQL, Solid Queue, APIs de LLM

### Gestão de contratos e compras

*Projeto privado*

- **Necessidade:** acompanhar contratos, pedidos, orçamentos e cotações.
- **Solução:** sistema de gestão com relatórios e permissões por papel.
- **Tecnologias:** Ruby on Rails, Hotwire, PostgreSQL, Docker

## IA e automação

### Operações de contas com agentes de IA

*Em produção · projeto privado*

- **Necessidade:** usar agentes de IA em operações de contas sem dar a eles poder de execução.
- **Solução:** o agente propõe a mudança, uma pessoa aprova e o sistema executa.
- **Destaques técnicos:** execução idempotente, registro de auditoria que não pode ser alterado e servidor MCP.
- **Tecnologias:** Ruby on Rails, PostgreSQL, Solid Queue, MCP, APIs do Google e do Slack

### Plataforma de conteúdo de marketing

*Em desenvolvimento · projeto privado*

- **Necessidade:** planejar e produzir posts para várias marcas, respeitando regras de compliance.
- **Solução:** geração de conteúdo com IA, checagem de cada peça e revisão antes do uso.
- **Destaques técnicos:** isolamento entre marcas, validação das respostas da IA e controle de custo.
- **Tecnologias:** Ruby on Rails, Hotwire, PostgreSQL, API do Claude, S3

### Automação de laudos clínicos

*Cliente privado*

- **Necessidade:** reduzir o trabalho manual de formatar laudos.
- **Solução:** ditados em código viram rascunhos formatados, sempre revisados por um profissional.
- **Destaques técnicos:** o texto vem de regras determinísticas. A IA é opcional e só aponta pontos para revisão.
- **Tecnologias:** Ruby on Rails, PostgreSQL, Prawn, API do Claude

### Gateway de e-mail para fluxos de IA

*Cliente privado*

- **Necessidade:** ligar uma caixa de e-mail a uma aplicação de IA com segurança.
- **Solução:** serviço que recebe mensagens, aciona a aplicação e responde na mesma conversa, com aprovação humana.
- **Destaques técnicos:** requisições assinadas, dados cifrados e tráfego de saída restrito.
- **Tecnologias:** Go, PostgreSQL, API do Gmail, Docker

## Código aberto

Clientes não oficiais, sem dependências de runtime além da biblioteca padrão de cada linguagem.

| Projeto | Para que serve | Linguagem |
|---|---|---|
| Clicksign: [Ruby](https://github.com/djosino/clicksign-ruby-sdk), [Java](https://github.com/djosino/clicksign-java-sdk), [Python](https://github.com/djosino/clicksign-python-sdk) | Envelopes, documentos, signatários e webhooks de assinatura eletrônica | Ruby, Java, Python |
| [PagBank](https://github.com/djosino/pagbank-ruby-sdk) | Planos, assinaturas e pagamentos recorrentes. Ainda sem versão publicada | Ruby |
| [Enel X](https://rubygems.org/gems/enel-ruby-sdk) | Integração com a API de parceiros | Ruby |

## Sites e infraestrutura

- **Site da área de saúde:** site institucional em WordPress, com tema próprio e medição de conversões.
- **Landing page de produto:** página leve com simulador de economia, em HTML, CSS e JavaScript.
- **Portal de Wi-Fi para visitantes:** identificação do visitante antes de liberar a internet, com Node.js, PostgreSQL e RADIUS.
- **Monitoramento de servidor:** métricas e alertas para aplicações em containers.
