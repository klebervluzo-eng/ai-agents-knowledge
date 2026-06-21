# AI Agents — Base de Conhecimento

> Princípios e guias de **engenharia de agentes de IA** — do conceito ao que aguenta produção. Conhecimento puro: sem código de produto, sem dependências, sem amarras.

Material original sobre como construir e operar agentes de IA confiáveis. Cada texto credita a origem dos conceitos e desenvolve com síntese, exemplos e estrutura próprios.

## Field notes de produção

O que separa um agente de demo de um agente que não pode falhar:

| # | Princípio |
|---|---|
| 01 | [Learning Loop](principles/01-learning-loop.md) — todo erro vira trava permanente |
| 02 | [Gates que leem o estado real](principles/02-state-reading-gates.md) — não confie no relato do agente |
| 03 | [Freshness Gate](principles/03-freshness-gate.md) — nunca afirmar o que não verificou |
| 04 | [Raiz primeiro](principles/04-root-cause-first.md) — sistema autossuficiente, IA é auxílio |
| 05 | [Arquitetura de memória](principles/05-memory-architecture.md) — memória que evolui e se corrige |
| 06 | [Proativo](principles/06-proactive-never-stuck.md) — busca solução sem esperar, antecipa |

## Guias de fundamentos

| Guia | Tema |
|---|---|
| [12-Factor Agents](guides/12-factor-agents.md) | princípios de um agente confiável |
| [Context Engineering](guides/context-engineering.md) | montar o contexto certo em vez de despejar |
| [RAG](guides/rag.md) | recuperação que não alucina — fonte antes da resposta |
| [Memória de Agentes](guides/agent-memory.md) | o modelo esquece; o sistema é que lembra |
| [MCP](guides/mcp.md) | o padrão que conecta IA a ferramentas |
| [Avaliação de Agentes](guides/agent-evaluation.md) | sem número repetível, "melhorou" é opinião |
| [Multi-Agente](guides/multi-agent.md) | dividir só vale quando a coordenação rende |

## Filosofia

> A IA é quem **conserta e melhora** a engrenagem — nunca a engrenagem que move a máquina.

## Licença

MIT. Use, adapte, melhore. Se te ajudou, conta como.
