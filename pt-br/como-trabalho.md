# Valores e forma de trabalhar

[English](../en/how-i-work.md) · **Português** · [Voltar ao perfil](../README.pt-BR.md)

## O que valorizo

- **Clareza:** código, documentação e decisões precisam fazer sentido para quem chega depois.
- **Responsabilidade:** a entrega inclui testes, segurança e o funcionamento em produção.
- **Simplicidade:** prefiro poucas dependências e soluções que o time consiga manter.
- **Cuidado com dados:** coleto o necessário, protejo dados pessoais e mantenho segredos fora do código.
- **Aprendizado contínuo:** quando um erro ensina algo, ele vira regra e, quando possível, teste.

## Como conduzo um projeto

1. **Entender:** qual é o problema por trás da demanda, quem é afetado e o que define sucesso.
2. **Planejar:** o escopo é combinado com os envolvidos, e mudanças maiores começam com proposta, design e tarefas por escrito.
3. **Construir:** entregas pequenas, com testes e revisão.
4. **Operar:** monitoramento com métricas e alertas, resposta a incidentes, correções e atualizações.

## Como uso IA

Uso IA para ganhar velocidade, sem transferir a responsabilidade pelo resultado.

### No desenvolvimento

Preparo o repositório antes de delegar trabalho a um agente. Esse preparo, chamado de *harness*, reúne o que orienta, limita e verifica o que o agente faz:

- **Contexto:** `AGENTS.md`, regras e documentação registram as convenções do projeto.
- **Especificação:** mudanças maiores têm objetivo, decisões e tarefas por escrito antes do código.
- **Limites:** permissões bloqueiam ações de risco ou exigem confirmação.
- **Verificação:** testes, análise de código e checagens de segurança rodam automaticamente, na integração contínua ou antes de o agente concluir a tarefa.
- **Aprendizado constante:** erros e descobertas voltam para o repositório como regra, documentação ou teste. O próprio harness é revisado conforme o projeto evolui.

**Adoção nos meus projetos:** dos 16 ativos nos 60 dias anteriores a 24 de dezembro de 2026, 11 (69%) têm instruções para agentes versionadas. Em 7 (44%), o harness está completo, com os cinco itens acima, e foi atualizado em dezembro.

### Nos produtos

As respostas do modelo são validadas, e ações sensíveis dependem de aprovação humana.
