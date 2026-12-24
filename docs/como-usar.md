# Como Usar o Agente FYS na Padaria

Você pode rodar este agente de duas formas: **em um harness compatível com `AGENTS.md`** (recomendado) ou **em qualquer chat de IA**.

---

## Opção 1 — Usando em um harness (recomendado)

1. Suba esta pasta (`fys-padarias-agent/`) para um repositório no seu GitHub (ou mantenha localmente no computador).
2. Abra a pasta raiz (a que contém o arquivo `AGENTS.md`) em um harness compatível:
   - **Google Antigravity**
   - **Claude Code** (usa o `CLAUDE.md`, que aponta para o `AGENTS.md`)
   - **Codex**
   - **OpenCode**
   - **Hermes**
3. O harness lê o `AGENTS.md` automaticamente. A partir daí, basta conversar em português natural — o agente ativa a skill certa sozinho.

### Exemplos de pedidos prontos (do vendedor)

**1. Criar abordagem no WhatsApp:**
```text
Preciso mandar uma mensagem curta no WhatsApp para o dono de uma padaria de bairro em Campinas (SP).
Ele vende bastante salgado e almoço executivo, mas nunca colocou FYS na geladeira.
```

**2. Responder objeção na hora:**
```text
Acabei de ouvir do dono da padaria: "Minha geladeira já tá cheia e ninguém pede essa marca aqui".
O que eu respondo de forma leve, sem pressionar e sem inventar desconto?
```

**3. Treinar antes de entrar na loja (roleplay):**
```text
Faz o papel de um dono de padaria corrido e cético pra eu treinar meu pitch de 30 segundos antes de entrar.
```

**4. Priorizar padarias na rota:**
```text
Quero montar uma ordem de ataque entre 3 regiões: cidade de São Paulo, Salvador e Manaus.
O que devo priorizar e o que preciso validar antes de abordar?
```

**5. Checklist de visibilidade depois do "sim":**
```text
Fechei um teste com Guaraná da Amazônia, Laranja-pera e Guaraná Zero.
Me monta um checklist simples de geladeira e balcão pra eu combinar com o dono e as latas não ficarem escondidas.
```

**6. Revisar o tom de uma mensagem:**
```text
Revisa essa mensagem pra ficar mais com a cara da FYS, sem virar piadinha forçada:
"Prezado parceiro comercial, venho apresentar nossa solução sinérgica de bebidas gaseificadas premium..."
```

---

## Opção 2 — Usando em qualquer chat de IA (sem harness)

Se você quiser testar em um chat comum (sem acesso à pasta do projeto):

1. Copie e cole como mensagem inicial o conteúdo de `AGENTS.md`, `agent/persona.md` e `agent/guardrails.md`.
2. Em seguida, envie o arquivo de `knowledge/` relevante para o seu pedido (`marca-fys.md`, `cenario-padarias.md` ou `objecoes-e-respostas.md`).
3. Por fim, faça o seu pedido normalmente.

---

## Opção 3 — Como publicar esta pasta como repositório no GitHub

1. Crie um repositório vazio no seu GitHub (ex.: `agente-fys-padarias`).
2. Dentro da pasta `fys-padarias-agent/`, execute:

```bash
git init
git add .
git commit -m "Estrutura inicial do Agente FYS na Padaria"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/agente-fys-padarias.git
git push -u origin main
```

Pronto! Seu agente fica documentado, organizado por pastas e legível tanto para pessoas quanto para harnesses de IA.
