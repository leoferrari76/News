---
tags:
  - pd-research
  - product-design
  - curadoria
data: 2026-06-14
---

# PD Research — 14 de junho de 2026

## Artigos encontrados

---

### 1. The Core Skill of Design in the AI Era: Critique
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/ai-era-critique/ | **Tema:** IA no Design

**A tese central:**
Projetar sistemas de IA úteis e usáveis exige que designers codifiquem seu julgamento como critérios de avaliação concretos — e o loop Judge-Evaluate-Iterate substitui o ciclo tradicional de design em sistemas probabilísticos.

**Por que isso importa (ou não):**
Este é o artigo mais relevante da semana. Publicado em 12 de junho de 2026, ele nomeia com precisão o que mudou estruturalmente no design de IA: sistemas probabilísticos (LLMs) não têm comportamento determinístico, então não basta projetar uma tela — você precisa definir o que "bom" significa para que o sistema possa ser avaliado e iterado. O shift conceitual é de "design de interface" para "design de critério de avaliação". Para consultores que trabalham com produtos de IA, isso muda o entregável: você não apresenta um fluxo aprovado, você apresenta um conjunto de critérios de qualidade de output. Isso reposiciona o designer como guardião do julgamento, não do pixel.

**Vale aprofundar?**
→ Sim — leitura obrigatória para qualquer designer trabalhando com produtos que usam LLMs. O loop Judge-Evaluate-Iterate é um framework de trabalho imediato.

---

### 2. How To Make Your Design System AI-Ready
**Fonte:** Smashing Magazine | **Link:** https://www.smashingmagazine.com/2026/06/how-make-design-system-ai-ready/ | **Tema:** Tech + Produto

**A tese central:**
AI-generated prototypes derivam e entregam inconsistências porque design systems são documentados para humanos, não para agentes — a solução são "spec files": arquivos Markdown estruturados com tokens, regras de espaçamento, diretrizes de componente e prioridades que a IA lê como input.

**Por que isso importa (ou não):**
Publicado em 3 de junho, este artigo conecta dois problemas que antes viviam separados: qualidade de IA generativa e governança de design system. A ideia do "spec file" é concretamente acionável: você cria um arquivo .md com regras do sistema que serve tanto de documentação humana quanto de contexto para agentes. O problema que resolve é real — qualquer designer que já usou Figma Make ou Claude Code para gerar UI sabe que o output ignora tokens, usa valores hardcoded e desrespeita espaçamentos. A solução não é melhorar o prompt — é melhorar o que você alimenta o agente de forma estruturada.

**Vale aprofundar?**
→ Sim — artigo prático e imediatamente aplicável. Se você usa AI para prototipar, este framework economiza horas de correção.

---

### 3. AI in Design 2026: The Inflection Point Is Here
**Fonte:** Designer Fund + Foundation Capital | **Link:** https://designerfund.com/blog/ai-in-design-2026 | **Tema:** IA no Design

🆕 **Nova fonte descoberta** — Designer Fund (https://designerfund.com) é uma referência de mercado para dados sobre a prática de design em tech. O relatório anual em parceria com Foundation Capital reúne 900+ designers e líderes de design de empresas como Anthropic, Framer, Linear, Notion, Shopify, Stripe e Sierra.

**A tese central:**
O uso semanal de IA entre designers saltou de 54% para 91% em um ano; 50% dos designers já subiram código gerado por IA para produção; o stack médio de ferramentas de IA dobrou de 3 para 7 — mas 96% ainda são autodidatas no uso dessas ferramentas.

**Por que isso importa (ou não):**
Os dados são o maior valor aqui. O salto de 54% para 91% em adoção semanal é um salto de maioria para quase unanimidade — a fase de "early adopter" acabou. O dado mais perturbador é o de 50% subindo código gerado por IA para produção, combinado com 96% autodidatas: estamos generalizando uma prática sem construir nenhuma estrutura de qualidade em torno dela. Para consultores, esses dados são combustível para conversas sobre processo, critérios de qualidade e governança de adoção de IA — não apenas para vendas, mas para gestão de risco.

**Vale aprofundar?**
→ Sim — o relatório completo está em stateofaidesign.com. Leitura do executivo é suficiente para ter os dados de referência que vão aparecer em conversas com clientes nos próximos meses.

---

### 4. Designing for AI Means Designing Like It's 1999
**Fonte:** UX Collective | **Link:** https://uxdesign.cc/designing-for-ai-means-designing-like-its-1999-da9c53d24644 | **Tema:** IA no Design

**A tese central:**
Designers de IA enfrentam o mesmo problema de designers de web em 1999: a plataforma subjacente evolui mais rápido do que o ciclo de design — modelos frontier dobram de capacidade a cada ~7 meses, tornando obsoletas as decisões de design feitas em torno das limitações do modelo atual.

**Por que isso importa (ou não):**
O argumento de Patrick Neeman é contraintuitivo e preciso: designers de IA cometem o mesmo erro de designers de 1999 que otimizavam para conexões de 56k. Os handoffs para humanos que você desenhou, as tarefas que você descartou como "além do que o modelo consegue" — essas decisões estão baseadas num modelo que vai deixar de existir antes do produto chegar ao mercado. A recomendação prática é projetar para as capacidades que o modelo terá em 2-3 gerações, não para as limitações atuais. Para consultores que trabalham com roadmaps de produto de IA, essa perspectiva muda como você justifica investimentos de design para clientes.

**Vale aprofundar?**
→ Sim — argumento novo que não apareceu nas sessões anteriores. Muda a forma de pensar escopo de design em projetos de IA.

---

### 5. The Figma Design Agent Is Here
**Fonte:** Figma Blog | **Link:** https://www.figma.com/blog/the-figma-agent-is-here/ | **Tema:** IA no Design / Tech + Produto

**A tese central:**
O Figma lançou em 20 de maio de 2026 um agente nativo de design que vive dentro do canvas, lê o design system do arquivo e edita como um colaborador real — não como uma caixa de chat separada.

**Por que isso importa (ou não):**
A distinção técnica é relevante: o agente do Figma opera *dentro* do arquivo, conhece seus componentes, tokens e estilos. Quando gera uma variação, ela respeita o sistema porque foi gerada dentro do sistema. Isso é diferente de ferramentas externas que geram UI genérica. O dado complementar da pesquisa é que durante o beta o uso não consome créditos de IA — o Figma está disposto a subsidiar adoção para criar dependência. Para designers que trabalham com clientes que ainda não adotaram Figma AI, este lançamento muda a conversa: o agente não é uma feature opcional, é uma mudança de como o Figma funciona como produto.

**Vale aprofundar?**
→ Depende — se você já usa Figma AI, a leitura do blog + o que está disponível na interface é suficiente. Se você está tomando decisão de ferramenta para um cliente, este é o artigo de referência.

---

### 6. Closing the Loop: What to Do After a Design Critique Ends
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/after-design-critique/ | **Tema:** Product Design

**A tese central:**
O passo mais ignorado no processo de critique de design é o follow-up: comunicar o que mudou por causa do feedback, o que não mudou e por quê — e isso é exatamente o que faz a cultura de feedback evoluir ou morrer.

**Por que isso importa (ou não):**
Publicado em 22 de maio, este artigo toca num problema que aparece especialmente em consultoria: você faz uma critique, coleta feedback, e então... silêncio. O NNGroup está nomeando o "closing the loop" como disciplina de design, não como cortesia. O insight mais valioso é sobre tendência ao longo do tempo: uma cultura de feedback que funciona cria expectativa de resposta — e quebrar essa expectativa sistematicamente destrói confiança mais rápido do que nunca ter pedido feedback. Para consultores que dependem de buy-in contínuo de stakeholders, este é o comportamento que separa projetos com influência real de projetos que geram relatórios que ninguém lê.

**Vale aprofundar?**
→ Sim — artigo curto, tese simples, impacto prático alto. Muda um hábito de processo que quase todo designer ignora.

---

### 7. Designing How Designers Master AI
**Fonte:** UX Collective | **Link:** https://uxdesign.cc/designing-how-designers-master-ai-642d8751d945 | **Tema:** IA no Design

**A tese central:**
"Dominar uma ferramenta de IA não é aprender o uso correto. É aprender a dobrá-la para como você já pensa" — e designers que tentam aprender IA de forma genérica estão desperdiçando o único diferencial que têm sobre alguém que começou ontem.

**Por que isso importa (ou não):**
Amber Bouabdallah levanta um ponto que parece óbvio mas raramente é operacionalizado: IA não é uma ferramenta com manual correto. Designers que desenvolvem um "estilo de trabalho com IA" — prompts idiossincrásicos, sequências pessoais, formas de dividir problemas — geram outputs mais consistentes e diferenciados do que designers que seguem tutoriais genéricos. O risco que o artigo identifica é real: se os tutoriais de "como usar IA para design" convergem para os mesmos workflows, a saída também converge. Diferenciação vem de como você usa, não de se você usa.

**Vale aprofundar?**
→ Depende — o insight central é sólido, mas o artigo pode não ir além do que o título já entrega. Vale a leitura se você está estruturando como apresentar IA para um time.

---

## 🔍 Deep Dive: O Julgamento do Designer como Ativo Central da Era da IA

*Fontes cruzadas: NNGroup (Core Skill: Critique), Smashing Magazine (Design System AI-Ready), Designer Fund + Foundation Capital (AI in Design 2026 Report), UX Collective (Designing for AI Like 1999), Figma Blog (Design Agent is Here), UX Collective (Designing How Designers Master AI)*

---

### O que as fontes dizem juntas

Seis fontes publicadas nas últimas 3 semanas convergem para o mesmo diagnóstico a partir de ângulos completamente diferentes: **a IA se tornou operacionalmente dependente do julgamento explicitado do designer**.

- O NNGroup diz: designers precisam codificar julgamento como critérios de avaliação porque LLMs são probabilísticos.
- A Smashing diz: spec files são a forma de codificar regras do design system para que agentes não derivem.
- A Designer Fund/Foundation Capital diz: 96% dos designers são autodidatas no uso de IA — adoção generalizada sem estrutura.
- O UX Collective (1999) diz: o modelo muda mais rápido do que o ciclo de design — projete para capacidades futuras, não limitações atuais.
- O Figma diz: o agente agora está dentro do canvas e conhece seu sistema — mas só se o sistema foi bem documentado.
- O UX Collective (Master AI) diz: a diferenciação vem de dobrar a IA para como você pensa, não de usar a IA corretamente.

O fio que conecta tudo: **IA não entrega qualidade sozinha — ela amplifica o que o designer já codificou**. Um sistema sem critérios de avaliação gera outputs sem critérios. Um design system sem spec files gera protótipos que derivam. Um designer sem estilo de trabalho definido gera outputs genéricos.

---

### O que o campo está descobrindo além dos artigos

O dado da Designer Fund/Foundation Capital é o mais revelador aqui: 91% de adoção semanal + 96% autodidatas + 50% subindo código para produção. Isso significa que o campo generalizou uma prática antes de construir qualquer infraestrutura de qualidade. O paralelo com 1999 do artigo do Neeman vai além da plataforma: em 1999, todo mundo tinha um site porque era fácil de ter um site, mas a maioria era inutilizável. Em 2026, todo mundo usa IA no design porque é fácil de usar IA, mas a maioria não definiu critérios de qualidade, spec files, ou estilo de trabalho. A explosão quantitativa não gerou qualidade sistêmica.

Há um padrão emergindo nas empresas mais avançadas (Stripe, Linear, Shopify — citadas no relatório da Designer Fund): elas construíram infraestrutura de julgamento antes de escalar uso de IA. Isso inclui critérios de avaliação de output, documentação estruturada de design system para agentes, e workflows personalizados por função (não tutoriais genéricos).

---

### As tensões que ninguém resolve

**Tensão 1: Julgamento codificado vs. Velocidade de plataforma**
O NNGroup e a Smashing pedem que designers invistam em codificar julgamento (critérios de avaliação, spec files, documentação estruturada). O UX Collective (1999) avisa que a plataforma vai mudar esse julgamento em 7 meses. Como você investe em infraestrutura de julgamento para uma plataforma que se reconfigura antes de você terminar de construir essa infraestrutura? Nenhum artigo resolve isso. A resposta intuitiva é modularidade — construir critérios de avaliação separados do modelo subjacente — mas isso ainda não tem framework consolidado.

**Tensão 2: 96% autodidatas vs. necessidade de infraestrutura**
O relatório da Designer Fund documenta que adoção de IA é grassroots: designers aprendem por pares, redes sociais e curiosidade pessoal. Mas os artigos da NNGroup e Smashing pedem práticas institucionais (design critique com critérios, spec files sincronizados). Práticas institucionais não emergem de aprendizado grassroots — elas exigem liderança que decida investir. Há um gap entre como a adoção está acontecendo (bottom-up, informal) e como precisaria acontecer para gerar qualidade (top-down, estruturado). Ninguém está dizendo como cruzar esse gap.

---

### Minha posição

O campo está correndo o risco de repetir o erro dos primeiros anos da web: construir muito, documentar pouco, e depois gastar anos consertando o que foi construído sem estrutura. O dado de 50% subindo código gerado por IA para produção sem nenhuma infraestrutura de qualidade generalizada é o sinal de alarme desta semana.

Para um PD Sênior em consultoria, o posicionamento estratégico está claro: você não vende "uso de IA" como diferencial — todo mundo usa. Você vende **infraestrutura de julgamento**: critérios de avaliação de output de IA, spec files de design system, workflows personalizados por contexto de produto. Essa é a prática que separa times que usam IA com qualidade de times que usam IA e depois passam semanas consertando o que foi gerado.

A analogia com 1999 do Neeman é a mais útil aqui: os designers que prosperaram após a bolha não foram os que tinham o site mais bonito — foram os que entenderam a plataforma estruturalmente e construíram para além das limitações do momento.

---

### Perguntas para o Leonardo

1. **Você tem algum equivalente de "spec file" nos seus projetos — algo que codifica as regras do design system de forma estruturada o suficiente para que um agente possa seguir?** Se não, o que está impedindo: falta de tempo, falta de processo, ou o cliente ainda não tem design system suficientemente maduro?

2. **Quando você usa IA no trabalho, você consegue identificar seu estilo pessoal de trabalho com a ferramenta — prompts idiossincrásicos, sequências que funcionam, formas de dividir problemas?** Ou você ainda segue tutoriais e workflows genéricos? A distinção importa porque é o que vai diferenciar sua saída da de qualquer outro designer com as mesmas ferramentas.

3. **Nos projetos de consultoria atuais, quem define os critérios de avaliação de qualidade de output de IA?** Design? Produto? Engenharia? Ou ninguém ainda? O NNGroup está dizendo que isso é território de design — mas na maioria dos times essa conversa ainda não aconteceu.
