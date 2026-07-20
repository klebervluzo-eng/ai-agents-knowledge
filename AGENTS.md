# ai-agents-knowledge — instruções de agente

<!-- BEGIN TERMINAL SCOPE ISOLATION -->
## Isolamento de Terminal/Sessão (regra global — não editar aqui, editar em claude-brain)

Cada terminal/sessão é independente. Antes de agir, confirme: SESSÃO, PROJETO, DIRETÓRIO,
BRANCH e PROBLEMA AUTORIZADO desta conversa (o hook `session-topic-recall.cjs` já injeta esse
banner na 1ª mensagem da sessão).

Regras (resumo — texto completo em `~/.claude/rules/isolamento-sessao-projeto.md`):
- Trabalhe só com o que foi pedido NESTA sessão + os arquivos necessários pra essa tarefa.
- Não importe/continue tarefa, plano ou conclusão de outro terminal/sessão sem pedido explícito.
- Não use `resume`/`continue` apontando pra outra conversa sem autorização do usuário agora.
- Arquivo alterado que você não tocou pertence a outro terminal: preserve, não reverta/complete.
- Trocar de projeto/tarefa/escopo só com pedido EXPLÍCITO do usuário nesta sessão.
- Pra importar outro contexto, exija: `IMPORTAR CONTEXTO: [origem e conteúdo autorizado]`.
- Ao concluir: diga o que fez, os arquivos alterados e os testes — não busque a próxima tarefa sozinho.
<!-- END TERMINAL SCOPE ISOLATION -->
