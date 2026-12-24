# Skills do Agente FYS na Padaria

Uma **skill** é um guia passo a passo que ensina o agente a executar bem uma tarefa específica da jornada de entrada e permanência de **FYS** em padarias.

Cada skill fica em sua própria pasta dentro de `skills/` com um arquivo `SKILL.md`, seguindo o padrão aberto de skills para agentes.

## Skills disponíveis

- [abordagens-padaria](abordagens-padaria/SKILL.md) — criar mensagens e pitches rápidos (WhatsApp, visita ou balcão).
- [quebrar-objecoes](quebrar-objecoes/SKILL.md) — responder objeções de balcão com fatos reais e baixo risco.
- [priorizar-padarias](priorizar-padarias/SKILL.md) — priorizar praças e padarias usando os dados da live e sinais públicos.
- [ativacao-pdv](ativacao-pdv/SKILL.md) — montar checklist simples de visibilidade, geladeira e experimentação.
- [revisao-tom-fys](revisao-tom-fys/SKILL.md) — revisar textos comerciais para preservar leveza e autoironia sem exagero.

## Como adicionar uma nova skill

1. Crie uma pasta em `skills/` com nome curto em minúsculas separado por hífens.
2. Adicione um `SKILL.md` com cabeçalho YAML (`name` e `description`) e passo a passo objetivo.
3. Registre a skill na tabela de [AGENTS.md](../AGENTS.md) e em [README.md](../README.md).
