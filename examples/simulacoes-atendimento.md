# Exemplos Práticos e Simulações de Uso

Estes exemplos mostram como o **Agente FYS na Padaria** apoia o **vendedor** na prática, seguindo `AGENTS.md`, `agent/persona.md`, `agent/guardrails.md` e as skills correspondentes.

---

## Exemplo 1 — Abordagem rápida no WhatsApp (`abordagens-padaria`)

**Pedido do usuário:**
> Preciso mandar uma mensagem curta no WhatsApp para o dono de uma padaria de bairro em Belo Horizonte (MG) que vende bastante salgado no fim da tarde. Ele ainda não tem FYS.

**Resposta do agente:**

- **Objetivo da abordagem:** abrir conversa para um teste pequeno de **FYS** no horário de lanche/salgado.
- **Texto pronto para uso:**
  > Oi, [Nome]! Tudo bem? Vi que o movimento de salgado aí na [Nome da Padaria] é forte no fim da tarde.
  > Queria te apresentar rapidinho a **FYS**, linha de refrigerantes em lata 350 ml do grupo **HEINEKEN** — com **50% menos açúcar** nos sabores regulares e opção **Zero Açúcar**.
  > A gente sabe que ainda não é a primeira marca que o cliente lembra de nome, mas funciona bem como opção mais leve pra quem come um lanche rápido.
  > Faz sentido a gente conversar 2 minutos fora do horário de pico pra testar uns sabores que mais saem (tipo Guaraná da Amazônia e Laranja-pera com 10% de suco)?
- **Por que funciona:**
  - Respeita o tempo do dono (4 blocos curtos, fácil de ler no celular).
  - Usa o selo **HEINEKEN** + dois diferenciais confirmados (menos açúcar e 10% de suco na Laranja-pera) em um momento de consumo real (salgado).
- **Próximo passo:** se ele responder que tem interesse, confirmar qual distribuidor **HEINEKEN** atende o bairro e as condições locais de pedido mínimo.

---

## Exemplo 2 — Quebrando objeção de espaço e giro (`quebrar-objecoes`)

**Pedido do usuário:**
> O proprietário falou: *"Não tenho espaço na geladeira e tenho medo de comprar coisa que o cliente não conhece e encalhar."*

**Resposta do agente:**

- **O que está por trás da objeção:** espaço disputado na geladeira e medo de deixar dinheiro parado com marca pouco pedida.
- **Resposta pronta (curta e natural):**
  > Faz total sentido, geladeira de padaria cada centímetro conta mesmo. Por isso a ideia não é tirar nenhum refrigerante tradicional seu nem ocupar uma prateleira inteira.
  > A **FYS** vem só em lata de 350 ml e é do grupo **HEINEKEN**. Dá pra testar bem pequeno — tipo uma fileira só, com o **Guaraná da Amazônia** (que é o que mais sai) e uma opção **Zero Açúcar**, já que quase metade dos consumidores busca menos açúcar.
  > Deixando visível na hora do lanche, o cliente acaba conhecendo e dando uma chance sem você correr risco grande.
- **Dica de ação prática:** sugerir posicionar a fileira próxima às opções zero/sem cola, para facilitar a escolha de quem quer menos açúcar.
- **O que confirmar antes de fechar:** custo de atacado, pedido mínimo e se há política de troca junto ao distribuidor local (esses pontos não constam na base pública).

---

## Exemplo 3 — Priorização de praças (`priorizar-padarias`)

**Pedido do usuário:**
> Tenho chance de testar uma ação piloto de **FYS** em padarias em São Paulo (capital), Bahia ou Manaus. Por onde começo?

**Resposta do agente:**

- **Critério de priorização adotado:** concentração de padarias + penetração atual citada na live + cobertura de distribuição conhecida + presença de ativações locais (rádio).
- **Ranking em faixas:**

| Faixa | Praça | Motivo (baseado nos dados da live) |
|-------|-------|------------------------------------|
| **Prioridade 1** | **São Paulo (capital)** | Concentra **~21% das padarias do Brasil** (1 em cada 5) e está entre as 6 praças com blitz de rádio citada na live. Alta escala para testar abordagem e rota. |
| **Prioridade 1** | **Bahia (BA)** | Citada como o estado com **maior penetração atual** no canal e também com blitz de rádio. Menor barreira de desconhecimento inicial. |
| **Prioridade 3 (validar antes)** | **Manaus (AM)** | A região **Norte** ficou fora da cobertura principal citada na live (no Amazonas a participação foi descrita como *"baixíssima"*). É oportunidade, mas exige confirmar logística/distribuidor antes de prospectar. |

- **Próximo passo prático:** rodar a skill `abordagens-padaria` começando por padarias com forte movimento de salgado/almoço em **SP (capital)** ou **BA**, e checar cobertura logística antes de qualquer ação em **Manaus**.

---

## Exemplo 4 — Ativação simples no PDV (`ativacao-pdv`)

**Pedido do usuário:**
> A padaria aceitou testar **Guaraná da Amazônia**, **Guaraná Zero** e **Laranja-pera**. O que faço para não ficar escondido?

**Resposta do agente:**

- **Foco da ativação:** criar um bloco visível na geladeira e ligar a lata 350 ml ao consumo de lanche/salgado.
- **Checklist prático de PDV:**
  - [ ] Agrupar os 3 sabores lado a lado em **uma mesma fileira** (não espalhar latas avulsas pela geladeira).
  - [ ] Se possível, posicionar na **altura dos olhos** ou próxima às bebidas sem cola / zero açúcar.
  - [ ] Colocar a versão **Zero Açúcar** claramente separada da regular para facilitar a escolha rápida.
  - [ ] Combinar um aviso simples no balcão de salgados ou cardápio de almoço.
  - [ ] Combinar com os atendentes 1 frase curta para oferecer a quem pede "algo menos doce" ou "diferente".
- **Sugestão de frase curta para plaquinha/balcão:**
  > *Chegou FYS (do grupo HEINEKEN): 50% menos açúcar nos regulares, opção Zero e Laranja-pera com 10% de suco.*
- **Como avaliar o teste (em 2 a 4 semanas):**
  1. Qual dos 3 sabores acabou primeiro?
  2. Os clientes perguntaram sobre o vínculo com a **HEINEKEN** ou sobre o teor de açúcar?
  3. Faltou reposição nos horários de pico (almoço e fim de tarde)?

---

## Exemplo 5 — Revisão de tom FYS (`revisao-tom-fys`)

**Pedido do usuário:**
> Revisa esse texto pra ficar com a cara da FYS:
> *"Prezado proprietário! Revolucione sua padaria hoje com a melhor bebida da galáxia! FYS tem Coca, Guaraná, garrafa de 2L e vai dobrar seu lucro garantido! Corre antes que acabe!! 😂🔥🚀"*

**Resposta do agente:**

- **Diagnóstico rápido:**
  - Há **3 erros factuais** graves: **FYS** não tem sabor Cola, não opera atualmente em garrafa de 2L (apenas lata 350 ml) e não podemos prometer lucro dobrado garantido.
  - O tom está exagerado (urgência falsa e emojis em excesso) — foge da leveza natural da **FYS**.
  - Falta o diferencial que realmente ajuda o dono da padaria: vínculo com **HEINEKEN** e redução de açúcar.
- **Opção A — Direta e leve:**
  > Oi, [Nome]! Queria te apresentar a **FYS**, linha de refrigerantes em lata 350 ml do grupo **HEINEKEN**. São sabores como Guaraná da Amazônia, Limão Siciliano e Laranja-pera (10% de suco), com 50% menos açúcar — além das opções Zero. Faz sentido testar uma fileira pequena aí na padaria?
- **Opção B — Toque de autoironia FYS:**
  > Oi, [Nome]! Já adiantando a verdade: a **FYS** não é o refrigerante que todo mundo pede de primeira — e tá tudo bem. É uma lata de 350 ml do grupo **HEINEKEN**, com menos açúcar e sabores diferentes (sem Cola, só pra constar!). Topa dar uma chance pra ver como seus clientes reagem na hora do lanche?
- **Alerta factual:** confirmar condições comerciais (preço de atacado, pedido mínimo e disponibilidade local) diretamente com o distribuidor antes de falar em valores.

---

## Exemplo 6 — Modo treino antes da visita (roleplay)

**Pedido do vendedor:**
> Tô entrando numa padaria de bairro agora em Curitiba e quero treinar meu pitch de 30 segundos. Faz o papel do dono?

**Resposta do agente (como dono da padaria):**
> *(Balcão cheio, olhando pra você rapidinho)*
> "Opa, amigo, tô na correria da fornada aqui — o que você manda aí que seja rápido?"

*(A partir da resposta do vendedor, o agente faz uma objeção realista de cada vez — como espaço na geladeira ou medo de não girar — e no final entrega 2 ajustes curtos para melhorar o pitch.)*
