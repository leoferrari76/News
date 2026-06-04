---
tags:
  - pd-research
  - product-design
  - curadoria
data: 2026-06-04
---

# PD Research — 4 de junho de 2026

## Artigos encontrados

---

### 1. How To Make Your Design System AI-Ready
**Fonte:** Smashing Magazine | **Link:** https://www.smashingmagazine.com/2026/06/how-make-design-system-ai-ready/ | **Tema:** Tech + Produto / IA no Design

**A tese central:**
Design systems cheios de inconsistências — valores hard-coded, decisões não documentadas, tokens não padronizados — produzem resultados irregulares quando alimentados à IA. A solução são "spec files": arquivos Markdown estruturados com regras de espaçamento, paleta, uso de componentes e princípios de interação que a IA lê antes de gerar qualquer protótipo.

**Por que isso importa (ou não):**
Publicado **hoje** (4 de junho de 2026), este é o artigo mais imediatamente aplicável da semana. O problema que resolve é real e concreto: quem já tentou gerar interfaces com Claude Code, Cursor ou v0 a partir de um design system sabe que os resultados são inconsistentes. Os spec files funcionam como contexto injetável — o equivalente de um onboarding de design para a IA. O ponto crítico é o alerta final: IA não resolve dívida técnica; ela a amplifica. Um design system mal estruturado vai produzir resultados piores quando acelerado por IA, não melhores.

**Vale aprofundar?**
→ Sim — técnica implementável imediatamente. Para consultores que trabalham com design systems ou que usam IA para gerar protótipos em projetos de cliente.

---

### 2. You Are No Longer the User. You Are the Principal.
**Fonte:** UX Collective | **Link:** https://uxdesign.cc/you-are-no-longer-the-user-you-are-the-principal-3a6222e0780a | **Tema:** IA no Design / Product Design

**A tese central:**
Com o anúncio do Gemini Spark no Google I/O 2026 — um agente pessoal rodando 24h em VM dedicada no Google Cloud — o usuário deixou de ser o operador do sistema e passou a ser o principal: quem autoriza, não quem executa. O design shift consequente sai do "como ajudo alguém a fazer isso?" para "como ajudo alguém a saber se foi feito bem?" — do gulf of execution para o gulf of evaluation.

**Por que isso importa (ou não):**
Este é o artigo de definição de paradigma da semana. A distinção entre "usuário que opera" e "principal que autoriza" é a tradução de design mais precisa que já vi para o que o mundo pós-Gemini Spark implica. Mas o artigo tem um problema: é forte no diagnóstico e fraco na implicação prática. Ele nomeia o shift sem dizer o que o designer faz diferente amanhã. A contribuição mais útil é o enquadramento: projetar para avaliação é fundamentalmente diferente de projetar para execução — e isso muda métricas, pesquisa e entregáveis.

**Vale aprofundar?**
→ Sim — referência conceitual obrigatória para qualquer designer que ainda usa o vocabulário de UX em contexto de produtos agenticos.

---

### 3. The Design Process Is Dead. Here's What's Replacing It.
**Fonte:** Lenny's Newsletter | **Link:** https://www.lennysnewsletter.com/p/the-design-process-is-dead | **Tema:** Product Design / IA no Design

🆕 **Nova fonte verificada:** Este artigo é de Jenny Wen, **head of design do Claude na Anthropic** (ex-diretora de design da Figma, responsável por FigJam e Slides). É a perspectiva mais valiosa disponível sobre como design funciona dentro de uma empresa de IA de fronteira.

**A tese central:**
Times de engenharia rodando múltiplos agentes Claude simultaneamente entregam código em horas. Isso tornou o ciclo discover-diverge-converge de meses obsoleto não por escolha, mas por pressão estrutural — designers que bloqueiam engenheiros com pesquisas longas são simplesmente contornados. Dois novos tipos de trabalho substituem o processo antigo.

**Por que isso importa (ou não):**
O dado mais revelador do artigo não é a morte do processo — é a causa: **o processo de design não morreu porque a IA é boa; morreu porque a IA tornou os engenheiros muito mais rápidos.** O constraint que justificava o processo lento era o tempo de desenvolvimento. Quando código vira commodity de horas, o gargalo muda de lado. Para um PD Sênior em consultoria, o argumento "deixa eu fazer discovery primeiro" precisa de uma resposta diferente quando o cliente já tem engenheiros com Claude Code.

**Vale aprofundar?**
→ Sim — escuta obrigatória/leitura. Jenny Wen descreve o que está acontecendo dentro da Anthropic agora, não daqui a 2 anos.

---

### 4. GenUI vs. Vibe Coding: Who's Designing?
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/genui-vs-vibe/ | **Tema:** IA no Design / Tech + Produto

**A tese central:**
Existe uma diferença crítica entre GenUI (o sistema de IA decide gerar um elemento visual ou interativo sem que o usuário peça) e vibe coding (o usuário pede uma interface e a IA executa). Essa distinção determina de quem é a responsabilidade pelo design: da IA no primeiro caso, do humano no segundo.

**Por que isso importa (ou não):**
O NNGroup está resolvendo um problema de nomenclatura que estava confundindo todo o campo. Chamar tudo de "vibe coding" apagava uma distinção de responsabilidade fundamental. Quando a IA decide gerar um dashboard de análise de dados porque avaliou que seria a melhor resposta, ela fez uma **decisão de design**. Essa decisão precisa ser avaliada com pesquisa de usuário, métricas de completude de tarefas e satisfação — não apenas com "funcionou tecnicamente?" O artigo é de março de 2026, mas a tese está mais relevante do que quando foi publicado porque o volume de GenUI em produção cresceu desde então.

**Vale aprofundar?**
→ Sim — framework conceitual útil para qualquer designer que trabalha com produto que gera interfaces dinamicamente via IA.

---

### 5. What UX Consulting Clients Expect in the Age of AI
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/ux-consulting-ai/ | **Tema:** Product Design

**A tese central:**
Clientes de consultoria de UX não querem demonstrações de IA ou velocidade artificial — eles já têm acesso às ferramentas. O que falta é confiança em **quando** e **como** usá-las responsavelmente. O que o cliente compra do consultor é julgamento, gosto e capacidade de trabalhar dentro das restrições reais da organização, não ao redor delas.

**Por que isso importa (ou não):**
Este artigo é o antídoto mais direto ao "eu uso IA então entrego mais rápido" como proposta de valor de consultoria. O NNGroup documenta um comportamento real: **clientes estão desconfiados de insights superficiais gerados rápido demais.** A frase mais útil do artigo é sobre design dentro das restrições organizacionais, não ao redor delas — IA tende a gerar soluções ideais que ignoram políticas internas, legados técnicos e dinâmicas políticas que o consultor experiente conhece e navega. Isso é o valor real.

**Vale aprofundar?**
→ Sim — referência direta para posicionamento de consultoria. Ótimo para usar em conversas sobre proposta de valor com novos clientes.

---

### 6. AI Made Everyone a Creator, Not a Designer
**Fonte:** UX Collective | **Link:** https://uxdesign.cc/ai-made-everyone-a-creator-not-a-designer-e28deb6e603b | **Tema:** IA no Design / Product Design

**A tese central:**
IA democratizou a produção de artefatos (telas, protótipos, variações visuais), mas não o julgamento de design. A pergunta central mudou de "Conseguimos fazer isso?" para "Isso deveria existir dentro do nosso sistema?" — e a escassez real agora é propriedade conceitual, não capacidade de execução.

**Por que isso importa (ou não):**
A distinção criador vs. designer é mais precisa do que a maioria das formulações que o campo está usando. **Criadores produzem. Designers decidem o que deve existir e por quê.** O problema com produtos gerados por IA que "parecem polidos mas se sentem intercambiáveis" tem nome neste artigo: ausência de propriedade conceitual. Para um PD Sênior, isso reforça que o trabalho de posicionamento, estratégia e intenção de produto é mais valioso — não menos — quando qualquer pessoa pode gerar uma tela em segundos.

**Vale aprofundar?**
→ Depende — a tese é sólida mas o artigo pode ser capturado na leitura do resumo. Vale para armar argumento em apresentações de valor de design.

---

### 7. 7 Things That Vibe Design Can't Replicate
**Fonte:** UX Collective | **Link:** https://uxdesign.cc/7-things-that-vibe-design-cant-replicate-014e3089f86e | **Tema:** IA no Design / Product Design

**A tese central:**
Vibe design (usar IA generativa para criar interfaces a partir de prompts, sem processo de design formal) pode produzir artefatos rapidamente mas não substitui: pesquisa com usuários reais, compreensão de edge cases invisíveis nos dados de treino, gosto de design desenvolvido ao longo do tempo, e responsabilidade profissional de quem sustenta as consequências das decisões.

**Por que isso importa (ou não):**
O artigo é honesto sobre o ponto fraco da sua própria tese: **ele não diz que vibe design é ruim — diz que é incompleto.** Times que prosperam serão os que usam IA deliberadamente enquanto protegem as capacidades humanas que tornam produtos significativos. O argumento mais forte é sobre edge cases: o usuário com o workflow incomum, o contexto de uso extremo, a falha de acessibilidade que nenhum prompt vai revelar — isso só aparece quando você coloca o design na frente de um usuário real. Dados de treino da IA capturam o comportamento modal, não o marginal.

**Vale aprofundar?**
→ Sim — lista útil para conversas com stakeholders ou clientes que estão tentados a substituir processo por vibe design.

---

### 8. Vibe Coding Is Accelerating the Erosion of Design Authority
**Fonte:** UX Collective | **Link:** https://uxdesign.cc/vibe-coding-is-accelerating-the-erosion-of-design-authority-4dc21b233606 | **Tema:** IA no Design / Product Design

**A tese central:**
Vibe coding não erode a autoridade de design por produzir resultados ruins — erode porque **artefatos substituem arquitetura**: quando qualquer pessoa pode gerar uma tela em segundos, a percepção de que design é "fazer telas" se confirma, e o trabalho de julgamento estratégico fica invisível.

**Por que isso importa (ou não):**
Este é o artigo mais analiticamente interessante do tema vibe design. O argumento estrutural é sólido: a autoridade de design nunca dependeu de habilidade técnica exclusiva — dependia de ser o guardião do julgamento sobre o que deve existir. Quando todos podem produzir artefatos visuais, o que se perde não é a capacidade de execução — é o argumento de que design é trabalho especializado que poucos podem fazer. O problema é que o campo criou essa autoridade parcialmente sobre execução, e agora precisa reconsolidá-la sobre algo mais difícil de reivindicar: julgamento.

**Vale aprofundar?**
→ Sim — o enquadramento sobre autoridade baseada em execução vs. autoridade baseada em julgamento é o mais útil que encontrei para pensar o reposicionamento da profissão.

---

### 9. A Tendência de Product Engineers
**Fonte:** Product Gurus 🇧🇷 | **Link:** https://www.productgurus.com.br/p/a-tendencia-de-product-engineers | **Tema:** Tech + Produto

**A tese central:**
Product Engineers — engenheiros que tomam e implementam decisões de produto eles mesmos, sem passar por PM — estão crescendo como papel em empresas como PostHog, Linear, Vercel, Stripe e Anthropic. Buscas por "product engineer" cresceram 11% e "product engineer jobs" 15% nos últimos 12 meses.

**Por que isso importa (ou não):**
Para designers em consultoria, este é o sinal mais preocupante do lote. Se o triângulo produto-design-engenharia está sendo comprimido em uma única pessoa do lado técnico, o espaço de contribuição do designer externo fica mais estreito. A pergunta que o artigo não responde é: em quais tipos de empresa esse modelo funciona (startups em fase de PMF) vs. onde ele falha (produtos complexos, alta escala, contextos regulados). Para consultores, o insight é positional: se o cliente está contratando Product Engineers, a conversa de onboarding precisa incluir explicitamente o papel do design nessa estrutura.

**Vale aprofundar?**
→ Depende — relevante como radar de mercado. Menos urgente se o foco é consultoria para empresas enterprise.

---

### 10. 6% das Features do Seu Produto Respondem por 80% dos Cliques
**Fonte:** Product Gurus 🇧🇷 | **Link:** https://www.productgurus.com.br/p/6-das-features-do-seu-produto-respondem | **Tema:** Product Design / Estratégia de Produto

**A tese central:**
Análise da Pendo em milhares de produtos SaaS mostra que em média 6,4% das features de um produto geram 80% dos cliques dos usuários. Os 93,6% restantes são raramente ou nunca usados pela quase totalidade dos usuários.

**Por que isso importa (ou não):**
O dado é bem conhecido no campo de produto, mas a magnitude (93,6% irrelevante) tem impacto em sala de reunião porque é contraintuitivo. Para designers em consultoria, é argumento empírico para três conversas recorrentes: priorização de escopo em novos projetos, caso para simplificação de produtos existentes, e resistência a clientes que querem "adicionar mais features." A limitação do dado é que ele agrega categorias de produto muito diferentes — o percentual varia muito entre tipos de produto. Use com contexto, não como lei universal.

**Vale aprofundar?**
→ Depende — o dado é pronto para usar em apresentações mas o artigo provavelmente não adiciona muito além do número. Leitura rápida suficiente.

---

## 🔍 Deep Dive: Vibe Design — O Campo Está Brigando com Ele Mesmo

*Fontes cruzadas: UX Collective (GenUI vs Vibe Coding — NNGroup), UX Collective (AI Made Everyone a Creator), UX Collective (7 Things Vibe Design Can't Replicate), UX Collective (Vibe Coding Erodes Design Authority)*

---

### O que as fontes dizem juntas

Quatro artigos independentes convergem para o mesmo diagnóstico em camadas:

**Camada 1 — O que vibe design é:** IA generativa tornou a produção de artefatos visual-interativos acessível a qualquer pessoa (Radom, Bhowmick). Collins Dictionary declarou "vibe coding" palavra do ano de 2025. Isso é irreversível.

**Camada 2 — O que vibe design destrói:** Quando artefatos são fáceis de produzir, a autoridade de design baseada em execução desaparece (Buckley). O que fica invisível é o trabalho de julgamento — e invisível significa não pago e não valorizado.

**Camada 3 — O que vibe design não consegue fazer:** Pesquisa com usuários reais, compreensão de edge cases, gosto desenvolvido ao longo do tempo, responsabilidade profissional pelas consequências (Bhowmick). Esses não são argumentos sentimentais; são limitações técnicas de sistemas treinados em comportamento modal.

**Camada 4 — Onde a responsabilidade do design reaparece:** Quando a IA decide o que gerar (GenUI), ela faz uma decisão de design que precisa ser avaliada com rigor de pesquisa de usuário (NNGroup). O designer que define os parâmetros do que a IA pode gerar é co-autor das consequências.

---

### O que o campo está descobrindo além dos artigos

Pesquisas adicionais mostram que o debate sobre vibe coding está produzindo uma bifurcação real no mercado: de um lado, startups em fase de PMF adotando vibe coding como processo principal (velocidade sobre qualidade); de outro, empresas de produto maduro percebendo que o custo de reverter decisões de interface geradas por vibe coding é alto, especialmente quando essas decisões estão embedadas em sistemas de IA que gerenciam fluxos de usuário inteiros.

O dado de Pendo (6,4% de features = 80% de uso) sugere que a maioria dos produtos já tem muito mais do que precisa — e vibe design, ao reduzir a fricção de adicionar features, pode amplificar esse problema antes de resolver qualquer coisa.

---

### As tensões que ninguém resolve

**Tensão 1: O campo defende design com os mesmos argumentos que sempre usou**

Todos os artigos argumentam que pesquisa, gosto e julgamento são irreplaceable. Mas esses argumentos já eram usados quando Figma substituiu Sketch, quando a geração de wireframes ficou mais rápida, quando componentes reutilizáveis eliminaram o trabalho manual. O campo sempre reposiciona o valor para o que a ferramenta atual não consegue fazer. O problema é que a IA está avançando mais rápido do que os reposicionamentos anteriores. Nenhum dos artigos aborda diretamente: **o que acontece quando IA conseguir fazer pesquisa com usuários de forma suficientemente boa?**

**Tensão 2: Autoridade baseada em julgamento exige autonomia que consultores raramente têm**

O artigo de Buckley (autoridade de design) e o do NNGroup (o que clientes esperam) apontam que o valor real do designer sênior é julgamento, não execução. Mas exercer julgamento requer poder dizer não a coisas que o cliente quer. Em consultoria, o designer externo raramente tem essa autoridade — e vibe coding, ao colocar a ferramenta de "fazer telas" nas mãos do cliente, elimina ainda mais o argumento de que o designer precisa estar no processo. Os artigos identificam o problema mas não resolvem o paradoxo: autoridade de julgamento requer autonomia, e autonomia em consultoria é negociada, não garantida.

---

### Minha posição

O campo está usando "vibe design" como o inimigo errado. O problema não é que vibe design existe — é que a maioria dos times não tinha um processo de design defensável antes do vibe design aparecer. Se o argumento de valor do designer sênior era "eu faço telas melhores", vibe coding é de fato uma ameaça. Se o argumento era "eu entendo o problema antes de qualquer solução ser gerada", vibe coding é irrelevante.

O artigo de Buckley captura o mecanismo mais honestamente: a autoridade de design foi parcialmente construída sobre execução, e agora o campo está descobrindo que a fundação era mais frágil do que parecia. Reconstruí-la sobre julgamento estratégico e responsabilidade pelas consequências é o trabalho correto — mas requer admitir que boa parte do que chamamos de "design" era, na prática, produção de artefatos por pessoas com melhor gosto.

---

### Perguntas para o Leonardo

1. **Nos seus projetos de consultoria, qual parte do seu trabalho é execução de artefatos e qual é julgamento sobre o que deve existir?** Se uma IA gerasse seus wireframes com a mesma qualidade visual, o que do seu trabalho não seria substituível? A resposta honesta a essa pergunta define seu posicionamento real — não o desejado.

2. **Quando um cliente usa vibe coding para gerar telas antes de você entrar no projeto, o que você faz com elas?** Essa situação vai ser cada vez mais comum. Ter um protocolo claro — avaliar, reposicionar, ou aceitar como base — é mais útil do que resistir ao fato.

3. **O artigo do NNGroup diz que clientes querem design dentro das restrições organizacionais, não ao redor delas. Qual é a restrição organizacional que você mais frequentemente ignora ou contorna nos seus projetos?** Essa é provavelmente onde seu valor real como consultor está — e onde vibe design nunca vai chegar.
