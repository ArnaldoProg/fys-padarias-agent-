# Documentação do Projeto — Agente FYS na Padaria

Esta documentação organiza o projeto nos critérios de entrega do desafio **Copiloto de Vendas com IA para Atendimento ao Cliente** (Bootcamp **HEINEKEN** — Inteligência Artificial Aplicada a Vendas, na [DIO](https://dio.me)).

---

## 1. Desafio escolhido

**Cadê a FYS na padaria?** (com apoio integrado de *Objeções de balcão*, *Produto escondido não performa milagre* e *O tom FYS sem virar tiozão do pavê*).

---

## 2. Público usuário

- **Principal:** **vendedores** que atuam na rua ou pelo WhatsApp levando **FYS** até donos de padaria (preparação, abordagem, objeção, treino e pós-venda de visibilidade).
- **Apoio:** líderes comerciais e times de *trade*/expansão que queiram padronizar abordagens e checklists com o time de vendas.

---

## 3. Problema resolvido

Segundo dados apresentados pelo time de **FYS** e *trade* da **HEINEKEN** na live oficial:
- O Brasil tem cerca de **72 mil padarias**, com volume relevante de refrigerante *single serve* sem cola (**~245–246 mil hectolitros**).
- A participação de **FYS** nesse subcanal é de **0,9%**.
- Os vendedores do grupo **HEINEKEN** vendem todo o portfólio e tendem a priorizar bares, casas noturnas e baladas (maior volume de cerveja). Como resultado, as padarias ficam pouco atendidas na rotina comercial.

O **Agente FYS na Padaria** funciona como um **assistente de bolso para o vendedor**, reduzindo o atrito de preparar cada abordagem, contornar objeções de balcão, priorizar as melhores padarias e combinar visibilidade simples no PDV — aumentando a chance de **FYS** entrar nas geladeiras e ganhar popularidade.

---

## 4. Como a IA ajuda

Em vez de apenas responder perguntas soltas, a estrutura do agente combina:
- **Regras e guardrails claros (`AGENTS.md`, `agent/`):** garantem foco exclusivo no canal padarias, respeito às regras de marca (**FYS** / **HEINEKEN**) e transparência total sobre dados ausentes (sem inventar margens ou descontos).
- **Base de conhecimento curada (`knowledge/`):** transforma a transcrição bruta da live em três documentos objetivos, fáceis de consultar e atualizar.
- **5 Skills especializadas (`skills/`):** guias passo a passo que produzem saídas consistentes para priorizar padarias, criar mensagens curtas, contornar objeções, orientar exposição no PDV e calibrar o tom leve da marca.

---

## 5. Base de conhecimento utilizada

- Transcrição da live oficial de **FYS** no repositório [digitalinnovationone/copiloto-vendas-ia-atendimento-cliente-fys](https://github.com/digitalinnovationone/copiloto-vendas-ia-atendimento-cliente-fys) (`knowledge/transcricao-live-fys.txt`).
- Lista de recortes e temas de objeções descritos no `README.md` do mesmo repositório.

---

## 6. Exemplos de saída

Veja simulações reais em [examples/simulacoes-atendimento.md](../examples/simulacoes-atendimento.md).

---

## 7. Limitações conhecidas e melhorias futuras

### Limitações atuais
- Não contém tabela de preço de atacado, margem do varejista, bonificação ou estoque em tempo real por CEP/distribuidor.
- Ainda opera como agente documental/conversacional em Markdown (sem integração automática com CRM ou WhatsApp Business API).

### Próximos passos possíveis
1. **Conectar dados públicos reais de padarias** (ex.: CNPJs/CNAE, mapas de fluxo e polos comerciais em SP, BA, RS, PR e MG) para gerar listas priorizadas por bairro.
2. **Adicionar tabela comercial real** (quando fornecida pelo distribuidor) em um arquivo separado fora do repositório público, para apoiar simulações de combo e margem.
3. **Integrar com automação de atendimento** (ex.: triagem receptiva para donos de padaria no WhatsApp, encaminhando interesse real ao distribuidor local).
4. **Criar um registro simples de objeções de campo** para retroalimentar `knowledge/objecoes-e-respostas.md` com frases reais coletadas nas visitas.
