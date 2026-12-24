# fys-padarias-agent-

# 🥖🥤 FYS na Padaria — Assistente do Vendedor para Vender em Padarias

> Assistente de IA feito para o **vendedor** levar **FYS** (marca do grupo **HEINEKEN**) até os donos de padaria — preparando abordagens rápidas, respondendo objeções na hora, priorizando paradas e garantindo visibilidade no PDV.

Este projeto foi estruturado no padrão aberto de agentes com `AGENTS.md`, `skills/` e base de conhecimento em Markdown, pronto para ser publicado no GitHub e executado em harnesses compatíveis (como Google Antigravity, Claude Code, Codex, OpenCode ou Hermes).

---

## 🎯 Qual problema este agente resolve?

Na live oficial do Desafio Final **Copiloto de Vendas com IA para Atendimento ao Cliente** ([repositório de referência](https://github.com/digitalinnovationone/copiloto-vendas-ia-atendimento-cliente-fys)), o time de **FYS** e *trade* da **HEINEKEN** destacou um ponto de tensão real:

- O Brasil tem cerca de **72 mil padarias**, com grande concentração em São Paulo (~21% na cidade de SP).
- O volume total de refrigerante *single serve* sem cola nesse subcanal é de **~245 a 246 mil hectolitros**, mas a participação de **FYS** é de **0,9%** (menos de 1%).
- Os vendedores do grupo **HEINEKEN** atendem todo o portfólio e priorizam pontos de venda com maior volume de **cerveja** (bares, casas noturnas, baladas). As padarias acabam recebendo pouca atenção na rotina comercial.

Este agente existe **exclusivamente** para ajudar nessa dor: **identificar oportunidades, abordar proprietários de padarias, responder objeções de balcão, orientar visibilidade no PDV e preservar o tom leve e autêntico da marca FYS** — para que a marca entre em mais padarias, gere experimentação e ganhe popularidade.

---

## 👤 Quem usa este agente?

**O vendedor** que precisa vender **FYS** para donos de padaria sem perder tempo entre uma parada e outra:

- **Antes da abordagem:** priorizar quais padarias valem o esforço e preparar um pitch curto.
- **Na hora de vender:** gerar mensagens rápidas de WhatsApp, falar em 30 segundos no balcão ou treinar respostas antes de entrar na loja.
- **Diante da resistência:** ter uma resposta pronta, honesta e sem pressão para objeções comuns.
- **Depois do "sim":** combinar visibilidade simples na geladeira/balcão para o produto girar e virar hábito.

*(Líderes comerciais e times de *trade* também podem usar o agente para padronizar abordagens e checklists com o time de rua.)*

---

## ✨ O que ele sabe fazer (Skills)

| Skill | Quando é usada | Arquivo |
|-------|----------------|---------|
| **Abordagens para padaria** | Criar mensagem de primeiro contato (WhatsApp, visita ou balcão) | [skills/abordagens-padaria/SKILL.md](skills/abordagens-padaria/SKILL.md) |
| **Quebrar objeções** | Responder resistências do dono da padaria (espaço, marca desconhecida, giro, preço, hábito) | [skills/quebrar-objecoes/SKILL.md](skills/quebrar-objecoes/SKILL.md) |
| **Priorizar padarias** | Organizar listas de padarias/regiões usando os dados reais da live e sinais públicos | [skills/priorizar-padarias/SKILL.md](skills/priorizar-padarias/SKILL.md) |
| **Ativação no PDV** | Sugerir ações simples de geladeira, balcão e combos para gerar experimentação | [skills/ativacao-pdv/SKILL.md](skills/ativacao-pdv/SKILL.md) |
| **Revisão de tom FYS** | Ajustar mensagens para manter humor leve e autoironia sem virar "tiozão do pavê" | [skills/revisao-tom-fys/SKILL.md](skills/revisao-tom-fys/SKILL.md) |

---

## 🗂️ Estrutura do repositório

```text
fys-padarias-agent/
├── README.md                              Este guia principal
├── AGENTS.md                              Definição e regras do agente (lida pelo harness)
├── CLAUDE.md                              Atalho para compatibilidade com Claude Code
├── .gitignore                             Arquivos ignorados pelo Git
├── agent/
│   ├── persona.md                         Personalidade, voz e postura comercial
│   └── guardrails.md                      Regras de marca, limites e honestidade de dados
├── knowledge/
│   ├── marca-fys.md                       Portfólio, sabores, diferenciais e preço médio
│   ├── cenario-padarias.md                Dados do canal padarias e o gargalo comercial
│   └── objecoes-e-respostas.md            Objeções comuns de balcão e caminhos de resposta
├── skills/
│   ├── README.md                          Como as skills funcionam e como adicionar novas
│   ├── abordagens-padaria/SKILL.md        Mensagens e pitches de entrada
│   ├── quebrar-objecoes/SKILL.md          Tratamento de objeções de proprietários
│   ├── priorizar-padarias/SKILL.md        Critérios de priorização de PDVs
│   ├── ativacao-pdv/SKILL.md              Checklist de visibilidade e experimentação
│   └── revisao-tom-fys/SKILL.md           Revisão de tom leve e autêntico
├── docs/
│   └── projeto-final.md                   Documentação completa no formato de entrega do desafio
└── examples/
    └── simulacoes-atendimento.md          Exemplos práticos de conversas e saídas
```

---

## 📥 Como baixar o agente

Escolha a opção mais simples para você:

### Opção 1 — Com Git (clone)

No terminal, rode o comando abaixo:

```bash
git clone https://github.com/ArnaldoProg/fys-padarias-agent-.git
```

### Opção 2 — Sem Git (baixar `.zip` e extrair)

1. No topo da página do repositório no GitHub, clique no botão verde **Code**.
2. Clique em **Download ZIP**.
3. Localize o arquivo `.zip` na sua pasta de downloads, clique com o botão direito e escolha **Extrair tudo...** (no Windows) ou dê um duplo clique para descompactar (no macOS/Linux).

> Depois de baixar (pelo Git ou pelo `.zip`), você terá a pasta do agente com o arquivo `AGENTS.md` na raiz.

---

## 🚀 Como usar o agente

Você pode rodar este agente de duas formas: **em um harness compatível com `AGENTS.md`** (recomendado) ou **em qualquer chat de IA**.

### Em um harness (recomendado)

1. Abra a pasta baixada ou clonada (a que contém o arquivo `AGENTS.md`) em um harness compatível:
   - **Google Antigravity**
   - **Claude Code** (usa o `CLAUDE.md`, que aponta para o `AGENTS.md`)
   - **Codex**
   - **OpenCode**
   - **Hermes**
2. O harness lê o `AGENTS.md` automaticamente. A partir daí, basta conversar em português natural — o agente ativa a skill certa sozinho.

### Em qualquer chat de IA (sem harness)

1. Copie e cole como mensagem inicial o conteúdo de `AGENTS.md`, `agent/persona.md` e `agent/guardrails.md`.
2. Em seguida, envie o arquivo de `knowledge/` relevante para o seu pedido (`marca-fys.md`, `cenario-padarias.md` ou `objecoes-e-respostas.md`).
3. Por fim, faça o seu pedido normalmente.

---

## 📝 Exemplos de pedidos prontos (do vendedor)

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

> Quer ver respostas completas? Abra [examples/simulacoes-atendimento.md](examples/simulacoes-atendimento.md).

---

## ☁️ Como publicar alterações no GitHub

Se você baixou a pasta e quer enviar ou atualizar no repositório:

```bash
git init
git add .
git commit -m "Estrutura inicial do Agente FYS na Padaria"
git branch -M main
git remote add origin https://github.com/ArnaldoProg/fys-padarias-agent-.git
git push -u origin main
```

---

## 📚 Fonte da base de conhecimento

Todos os dados sobre a marca **FYS**, portfólio, preços médios, campanhas e o cenário do canal padarias foram extraídos e estruturados exclusivamente a partir do repositório oficial da DIO:
- [digitalinnovationone/copiloto-vendas-ia-atendimento-cliente-fys](https://github.com/digitalinnovationone/copiloto-vendas-ia-atendimento-cliente-fys) (`knowledge/transcricao-live-fys.txt` e `README.md`).

> **Importante:** este agente **não inventa** margens de lucro do varejista, metas internas, descontos, bonificações ou dados não confirmados na base. Quando uma informação comercial não está disponível, ele deixa isso claro e indica o que confirmar com o distribuidor ou time da **HEINEKEN**.

---

## 📝 Licença e uso

Projeto educacional desenvolvido como proposta de solução para o desafio **Copiloto de Vendas com IA para Atendimento ao Cliente** (Bootcamp **HEINEKEN** — Inteligência Artificial Aplicada a Vendas, na [DIO](https://dio.me)).
