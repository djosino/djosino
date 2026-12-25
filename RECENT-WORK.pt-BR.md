# Trabalhos recentes

[English](RECENT-WORK.md) · **Português**

Projetos atualizados nos 60 dias anteriores a 24 de dezembro de 2026. [Voltar ao perfil](README.pt-BR.md)

Os resumos são curtos de propósito. Nomes de clientes, regras de negócio e detalhes de implementação ficaram de fora.

**Como ler os números:** as quantidades de testes são aproximadas e vêm do código. O tempo é o número de dias com commits na branch principal, não horas trabalhadas.

## IA e automação

### Operações de contas com agentes de IA

Permite que um agente de IA solicite mudanças em contas da empresa sem poder executá-las.

- **Situação:** Em produção, privado
- **Stack:** Ruby on Rails 8.1, PostgreSQL, Solid Queue, MCP, APIs do Google e do Slack
- **Técnicas:** Aprovação humana, executor idempotente, adaptadores com fakes, máquina de estados, log de auditoria append-only, registros de decisão de arquitetura
- **Testes:** ~1.100 casos em Minitest, mais smoke tests do servidor MCP e da API
- **Uso de IA:** Claude Code com specs numeradas, prompts versionados, skills do projeto, registro de lições e um script que define "pronto"
- **Tempo:** 11 dias com commits, dez/2026

### Plataforma de conteúdo de marketing

Planeja e gera posts para redes sociais de várias marcas, com checagem de compliance antes da revisão.

- **Situação:** Privado, em desenvolvimento
- **Stack:** Ruby on Rails 8.1, PostgreSQL, Solid Queue, Hotwire, API do Claude, S3, Chrome headless
- **Técnicas:** Multi-tenancy, use cases, decorators e presenters, saída da LLM validada por JSON Schema, controle de custo
- **Testes:** ~1.300 casos em RSpec, com chamadas externas simuladas
- **Uso de IA:** O Claude gera conteúdo no produto. Claude Code no desenvolvimento, com OpenSpec e regras por área
- **Tempo:** 7 dias com commits, out a dez/2026

### Gateway de e-mail para fluxos de IA

Conecta uma caixa de e-mail a uma aplicação externa de IA e responde na mesma conversa.

- **Situação:** Cliente privado
- **Stack:** Go, PostgreSQL, API do Gmail, Docker
- **Técnicas:** Pipeline por fluxo, assinatura de requisições, dados cifrados em repouso, tráfego de saída restrito, aprovação humana
- **Testes:** ~40 testes em Go com detector de corrida e PostgreSQL descartável
- **Uso de IA:** Claude Code como par de programação, com checagens de lint, segurança e testes
- **Tempo:** 1 dia com commits, dez/2026

### Automação de laudos clínicos

Transforma ditados em código em rascunhos formatados para revisão profissional.

- **Situação:** Cliente privado
- **Stack:** Ruby on Rails 8.1 sem camada web, PostgreSQL, Prawn, API do Claude
- **Técnicas:** Parser determinístico, pipeline, retenção de dados, golden tests com dados fictícios
- **Testes:** ~100 casos em Minitest
- **Uso de IA:** A etapa opcional de LLM só revisa e nunca escreve o texto oficial. Claude Code com OpenSpec, memória do projeto e um hook que barra trabalho não verificado
- **Tempo:** 3 dias com commits, nov a dez/2026

### Rotina pessoal de notas fiscais

Auxilia na emissão de notas de serviço e no envio por e-mail.

- **Situação:** Em uso, privado
- **Stack:** Python, GitHub Actions
- **Técnicas:** Etapas em script, segredos fora do repositório, confirmação explícita antes do envio
- **Uso de IA:** Uma skill do Claude Code conduz a rotina passo a passo
- **Tempo:** 4 dias com commits, dez/2026

## Bibliotecas Ruby

### SDK Ruby do PagBank

Cliente não oficial para a API de pagamentos recorrentes do PagBank.

- **Situação:** [Público](https://github.com/djosino/pagbank-ruby-sdk)
- **Stack:** Ruby 3.3+, só a biblioteca padrão em runtime
- **Técnicas:** Objetos de recurso, chaves de idempotência determinísticas, erros tipados, verificação de assinatura de webhook, mascaramento de cartão e dados pessoais
- **Testes:** ~370 casos em RSpec. A suíte falha abaixo de 95% das linhas ou 85% dos ramos
- **Uso de IA:** Claude Code com `AGENTS.md`, regras, skills e specs que garantem as convenções do repositório
- **Tempo:** 7 dias com commits, dez/2026

### SDK Ruby da Enel X

Cliente não oficial para a API de parceiros da Enel X.

- **Situação:** Publicado no [RubyGems](https://rubygems.org/gems/enel-ruby-sdk)
- **Stack:** Ruby 3.3+, só a biblioteca padrão em runtime
- **Técnicas:** Uma classe por endpoint, validação antes da requisição, cache de token, erros tipados, gancho de requisição com mascaramento de dados
- **Testes:** ~300 casos em RSpec. A suíte falha abaixo de 95% das linhas ou 85% dos ramos
- **Uso de IA:** Claude Code com OpenSpec e skills para criar endpoints e comparar o SDK com a documentação
- **Tempo:** 6 dias com commits, out a dez/2026

## Aplicações de negócio

### Assinaturas de associados

Cadastro online, contratos, cobrança recorrente e portal do cliente para um produto por assinatura.

- **Situação:** Em produção, cliente privado
- **Stack:** Ruby on Rails 8.1, Hotwire, PostgreSQL, Solid Queue, Tailwind CSS, S3, Docker
- **Técnicas:** Use cases com objetos de resultado, service objects, policies, máquina de estados, webhooks, jobs idempotentes, geração de PDF
- **Testes:** ~2.400 casos em RSpec, mais testes de ponta a ponta e de acessibilidade com Playwright
- **Uso de IA:** BMAD no planejamento, OpenSpec nas mudanças posteriores, regras por área e triagem automática de issues com acesso somente leitura
- **Tempo:** 33 dias com commits, jul a dez/2026

### SaaS de conformidade no trabalho

Plataforma B2B para gestão de riscos ocupacionais e pesquisas com funcionários.

- **Situação:** Privado
- **Stack:** Ruby on Rails 8.1, Hotwire, PostgreSQL, Solid Queue, Tailwind CSS, APIs de LLM
- **Técnicas:** Multi-tenancy, policies, query objects, importadores com base comum, jobs de extração em etapas com revisão humana
- **Testes:** ~480 casos em RSpec
- **Uso de IA:** LLMs apoiam a extração de documentos e a análise de pesquisas. Claude Code no desenvolvimento, com OpenSpec
- **Tempo:** 26 dias com commits, mai a dez/2026

### Gestão de associação

Associados, contribuições, processos jurídicos e documentos oficiais em um só sistema.

- **Situação:** Em produção, cliente privado
- **Stack:** Ruby on Rails 8.1, Hotwire, Bootstrap, PostgreSQL, Solid Queue
- **Técnicas:** Policies, decorators, trilha de auditoria, classe base comum para layouts de PDF, scripts de deploy sem parada
- **Testes:** ~480 casos em RSpec, com piso de cobertura de 93% das linhas e 74% dos ramos
- **Uso de IA:** Claude Code com regras por área, documentação técnica atualizada na mesma mudança e triagem automática de issues
- **Tempo:** 60 dias com commits, out/2025 a dez/2026

### Gestão de contratos e compras

Contratos, pedidos, orçamentos e cotações de compra, com relatórios.

- **Situação:** Privado
- **Stack:** Ruby on Rails 8.1, Hotwire, PostgreSQL, Docker
- **Técnicas:** Policies, decorators, concerns de model compartilhados, permissões por papel
- **Testes:** ~290 casos em RSpec
- **Uso de IA:** Claude só em commits recentes de manutenção
- **Tempo:** 42 dias com commits, set/2024 a dez/2026. Mais recente: atualização do framework, CI e releases

### Acompanhamento de dividendos

Coleta e organiza dados de dividendos de ações e fundos imobiliários.

- **Situação:** Privado
- **Stack:** Ruby on Rails 8.1, PostgreSQL, Sidekiq, Redis
- **Técnicas:** Service objects, processamento de documentos em segundo plano
- **Uso de IA:** Claude só em commits recentes de manutenção
- **Tempo:** 31 dias com commits desde 2016. Mais recente: manutenção dos containers

## Sites e infraestrutura

### Site da área de saúde

Site institucional com tema próprio e medição de conversões.

- **Situação:** Cliente privado
- **Stack:** Tema de blocos do WordPress, PHP, JavaScript, Docker
- **Técnicas:** Patterns de blocos reutilizáveis, tipos de conteúdo próprios, design tokens, eventos de analytics
- **Uso de IA:** Claude Code com um `CLAUDE.md` que documenta o design system e armadilhas conhecidas
- **Tempo:** 25 dias com commits, mai a dez/2026

### Landing page de produto

Landing page rápida com simulador de economia, no lugar de um site antigo em WordPress.

- **Situação:** Cliente privado
- **Stack:** HTML, CSS e JavaScript sem etapa de build, Nginx
- **Técnicas:** Imagens responsivas, fontes self-hosted, eventos de analytics, revisão de contraste
- **Uso de IA:** Claude Code, com OpenSpec na versão anterior
- **Tempo:** 10 dias com commits, jun a dez/2026

### Portal de Wi-Fi para visitantes

Portal cativo que identifica o visitante antes de liberar a internet.

- **Situação:** Cliente privado
- **Stack:** Node.js, PostgreSQL, RADIUS, Docker
- **Técnicas:** Controle do fluxo no servidor, contrato documentado entre componentes, guia de recuperação
- **Testes:** Testes de validação e um teste de ponta a ponta com simulador de roteador
- **Uso de IA:** Claude Code com ciclo de tarefas documentado e registro de decisões
- **Tempo:** 4 dias com commits, dez/2026

### Monitoramento de servidor

Monitoramento e alertas de um servidor com várias aplicações em containers.

- **Situação:** Em uso, privado
- **Stack:** Docker Compose, Make, ferramentas open source de monitoramento
- **Técnicas:** Limites de recursos, acesso somente privado, configuração documentada
- **Uso de IA:** Claude Code na configuração e na documentação
- **Tempo:** 4 dias com commits, dez/2026
