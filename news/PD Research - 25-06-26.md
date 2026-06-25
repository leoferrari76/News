---
tags:
  - pd-research
  - product-design
  - curadoria
data: 2026-06-25
---

# PD Research — 25 de junho de 2026

## Artigos encontrados

---

### 1. The Four Design Jobs AI Created (So Far)
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/design-jobs-ai-created/ | **Tema:** IA no Design

**A tese central:**
"AI design" se fragmentou em 4 tipos distintos de trabalho: gerar variações de componentes para design systems, projetar interfaces de chat, estruturar dados para que agentes de IA consigam processar, e definir o comportamento de LLMs — cada um com habilidades, estruturas organizacionais e critérios de sucesso diferentes.

**Por que isso importa (ou não):**
É o tipo de taxonomia que só parece óbvia depois que existe. A maioria dos times confunde esses 4 papéis, o que leva a contratar a pessoa errada, treinar errado e medir errado. Para um PD Sênior em consultoria, este é um mapa de diagnóstico: quando um cliente diz "preciso de design para nosso produto de IA", este artigo ajuda a perguntar o que exatamente está sendo pedido — e revela que provavelmente são 3 coisas diferentes ao mesmo tempo. O 4º tipo (definir comportamento de LLMs) é o que menos designers reconhecem como design — e é onde mais impacto pode ser gerado.

**Vale aprofundar?**
→ Sim — taxonomia diretamente aplicável para diagnosticar e posicionar trabalho de design de IA com clientes.

---

### 2. Context Architecture
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/context-architecture/ | **Tema:** IA no Design / Tech + Produto

**A tese central:**
Há uma nova disciplina emergindo — Context Architecture — que aplica princípios de Arquitetura de Informação a sistemas de IA: em vez de organizar navegação para humanos, o designer organiza o contexto em que um agente pensa e age.

**Por que isso importa (ou não):**
A progressão é clara: prompt engineering → context engineering → context architecture. O salto do NNGroup é nomear isso como disciplina de design, não de engenharia. O problema que resolve: agentes produzem outputs ruins não porque o modelo é ruim, mas porque o contexto que receberam era mal estruturado. Para quem trabalha com produtos de IA, isso reposiciona a expertise de IA do designer de "saber escrever prompts" para "saber arquitetar o contexto de informação que alimenta o sistema". É a mesma habilidade de IA que moldou menus de navegação — aplicada ao que os agentes precisam saber para agir bem.

**Vale aprofundar?**
→ Sim — framework fundacional para qualquer projeto que envolva agentes de IA. Especialmente relevante para consultores que precisam traduzir requisitos de negócio em contexto para sistemas de IA.

---

### 3. A2UI Under the Hood: Designing for the New Era of Radically Adaptive UI
**Fonte:** UX Collective (uxdesign.cc) | **Link:** https://uxdesign.cc/a2ui-under-the-hood-designing-for-the-new-era-of-radically-adaptive-ui-cebbf5f32fbe | **Tema:** Tech + Produto / IA no Design

**A tese central:**
A2UI (protocolo aberto do Google para comunicação entre agentes e interfaces) significa que interfaces serão montadas em tempo real para cada usuário. O designer não projeta a tela — projeta o catálogo de componentes de onde a IA monta a tela. A inteligência decide o que mostrar. O design system decide como isso parece e funciona.

**Por que isso importa (ou não):**
Este é o shift de paradigma mais radical da semana. Se A2UI escalar, o artefato de design muda de "screen flow" para "constraint language" — um conjunto de componentes, regras de combinação e limites que definem o espaço de possibilidades que o agente pode preencher. Design Systems deixam de ser guias de estilo e se tornam gramáticas para montagem dinâmica. O risco: interfaces que nenhum designer projetou, mas que foram montadas a partir de componentes que designers definiram. A responsabilidade migra de "o que a tela diz" para "o que o sistema pode montar". Artigo publicado em junho 2026 — muito fresco.

**Vale aprofundar?**
→ Sim — paradigma novo que ainda não chegou à maioria dos times, mas chegará. Quem entrar cedo nessa conversa terá vantagem competitiva de consultoria.

---

### 4. The Core Skill of Design in the AI Era: Critique
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/ai-era-critique/ | **Tema:** Product Design / IA no Design

**A tese central:**
Em sistemas de IA probabilísticos, a habilidade central do design é critique — codificar o julgamento de design e as necessidades do usuário em critérios de avaliação bem definidos. O framework é Judge-Evaluate-Iterate: julga o output, avalia contra critérios, itera no sistema.

**Por que isso importa (ou não):**
O NNGroup está descrevendo uma inversão de papel: o designer que antes criava agora primariamente avalia. Com IA gerando outputs, o design se torna o processo de definir o que é "bom" e verificar se o sistema chega lá. O exemplo do weather é preciso: a IA pode dar informação demais (temperatura, umidade, chuva, vento, índice UV) ou de menos ("faz frio"). O designer não ajusta a UI — define o critério de avaliação que guia o modelo. Para consultores, isso é um shift de skill: não basta saber projetar telas, é preciso saber definir critérios de avaliação de output de IA.

**Vale aprofundar?**
→ Sim — o framework Judge-Evaluate-Iterate é imediatamente aplicável. É o núcleo operacional de qualquer processo de design de produtos de IA.

---

### 5. Designing With Uncertainty: How AI Supercharges Probabilistic Thinking
**Fonte:** Smashing Magazine | **Link:** https://www.smashingmagazine.com/2026/06/designing-uncertainty-how-ai-supercharges-probabilistic-thinking/ | **Tema:** Product Design / IA no Design

**A tese central:**
O risco central de projetar com IA é embrulhar outputs probabilísticos em interfaces determinísticas — a IA oferece uma estimativa, a interface apresenta como verdade, o usuário age como se fosse certeza. Probabilistic Design é a mudança de mindset: pense em intervalos, não pontos; teste premissas, não features; construa para adaptação, não para perfeição.

**Por que isso importa (ou não):**
Este artigo nomeia um problema que a maioria dos times ainda não consegue articular. A IA é fundamentalmente probabilística — mas UI/UX foi construída sobre a suposição de determinismo ("se o usuário clica X, acontece Y"). A tensão entre esses dois mundos explode quando a IA erra e o usuário se sente traído porque a interface prometia certeza. O Probabilistic Design não é apenas um mindset — implica mudanças concretas de design: como mostrar confiança/incerteza, como comunicar que uma resposta pode estar errada, como construir checkpoints de validação. Para consultores em projetos com features de IA, este é o vocabulário que faltava para ter conversas estruturadas sobre design de sistemas probabilísticos.

**Vale aprofundar?**
→ Sim — reframing importante. Os 3 princípios (intervalos > pontos, premissas > features, adaptação > perfeição) podem ser usados diretamente como critérios de avaliação em projetos com IA.

---

### 6. Your Design System Runs on One Person's Judgment — AI Is About to Prove It
**Fonte:** UX Collective (uxdesign.cc) | **Link:** https://uxdesign.cc/your-design-system-runs-on-one-persons-judgment-ai-is-about-to-prove-it-4e969a862765 | **Tema:** Tech + Produto / Product Design

**A tese central:**
Design systems têm dois tipos de trabalho: trabalho de máquina (checar se componentes existem, se tokens estão corretos, se padrões estão seguindo regras) e trabalho de julgamento humano (decidir se um componente deve existir, se variantes devem ser colapsadas, se alt text é significativo). Confundir os dois é o erro mais caro de governança de DS — e a IA está tornando isso visível.

**Por que isso importa (ou não):**
O artigo é cirúrgico: o DS funciona porque tem alguém que mantém um padrão alto de julgamento, não porque tem regras bem documentadas. A IA pode automatizar tudo que é verificável — mas o julgamento (o porquê de uma decisão, o que serve melhor o produto, o que protege o usuário) continua sendo humano. A contribuição prática é um framework de governança: o que pode ser automatizado vs. o que exige revisão humana. Para consultores que orientam clientes sobre estrutura de DS, este artigo dá a linguagem para separar as duas responsabilidades.

**Vale aprofundar?**
→ Sim — framework de governança imediatamente aplicável. Especialmente útil para projetos de DS que estão incorporando ferramentas de IA sem clara separação de responsabilidades.

---

### 7. How To Make Your Design System AI-Ready
**Fonte:** Smashing Magazine | **Link:** https://www.smashingmagazine.com/2026/06/how-make-design-system-ai-ready/ | **Tema:** Tech + Produto

**A tese central:**
Um design system AI-ready precisa de duas camadas: spec files (arquivos Markdown estruturados com regras, princípios, espaçamentos, uso de componentes) e design tokens (conjunto fechado de variáveis nomeadas). Com isso, a IA lê regras explícitas e escolhe entre valores definidos — em vez de inferir padrões de mockups.

**Por que isso importa (ou não):**
Vitaly Friedman torna o setup concreto e imediato. O problema que resolve: sem spec files e tokens, cada geração de IA inventa valores "plausíveis" que divergem do DS ao longo do tempo. O insight sobre dívida técnica é importante: AI não resolve dívida de design — ela amplifica o que já está lá. Quanto mais ambíguo o DS, mais divergente o output da IA. Para consultores que trabalham com DS, este é um guia de setup que pode ser levado direto para um cliente em fase de estruturação.

**Vale aprofundar?**
→ Sim — conteúdo operacional. Diferente dos outros artigos desta semana que falam de paradigmas, este fala de como fazer.

---

### 8. Vibe Architects: Agentic Vibe Coders
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/vibe-architects/ | **Tema:** IA no Design / Tech + Produto

**A tese central:**
Não-desenvolvedores estão construindo sistemas agenticos complexos por intuição — acumulada via YouTube, Reddit e experimentação. O NNGroup os chama de "vibe architects": pessoas que estão projetando como informação flui entre agentes, como tarefas são coordenadas e como trabalho acontece, sem formação técnica ou de design formal.

**Por que isso importa (ou não):**
A pesquisa foi inspirada pelo Claude Cowork, que mirou explicitamente em não-programadores. O achado é perturbador: os sistemas que mais pessoas vão usar no dia a dia estão sendo desenhados por pessoas sem metodologia de design nem de engenharia — mas com muita experimentação e intuição. O risco de governança é real: esses sistemas não passaram por nenhum processo de discovery, nenhuma consideração de acessibilidade, nenhuma avaliação de consequências. Para PD Sênior em consultoria, há uma oportunidade aqui: ser o parceiro de governança que traz rigor para o que "vibe architects" constroem. Problema com futuro garantido.

**Vale aprofundar?**
→ Sim — especialmente relevante para clientes que estão construindo automações e agentes internos sem envolvimento de design ou produto.

---

### 9. UX Roundup: AI vs Mythical Man-Month
**Fonte:** Jakob Nielsen on UX (Substack) | **Link:** https://jakobnielsenphd.substack.com/p/ux-roundup-20260622 | **Tema:** IA no Design / Tech + Produto

**A tese central:**
Nielsen argumenta que IA pode finalmente derrotar a Lei de Brooks ("adicionar pessoas a um projeto atrasado o atrasa mais") porque IA escala via compute, não via comunicação entre humanos — e adicionar compute não cria overhead de coordenação.

**Por que isso importa (ou não):**
A Lei de Brooks é uma das restrições mais persistentes de desenvolvimento de software. O argumento de Nielsen é sedutor: agentes de IA não têm as ineficiências de comunicação que humanos têm, logo você pode escalar sem degradar a velocidade. Mas a crítica é igualmente sólida: agentes precisam de "onboarding" — receber todo o contexto do projeto, o que é tarefa de arquitetos sêniors e consome tempo relevante. O debate está vivo e sem resolução. Para PD Sênior, o valor não é ter a resposta — é entrar em conversas com clientes sobre adoção de IA agentica com os argumentos certos de ambos os lados.

**Vale aprofundar?**
→ Depende — útil se você está em projetos com times que adotam desenvolvimento agentico. Menos relevante se o foco é exclusivamente UX/produto.

---

### 10. Let the AI Have the Pixels. Practical Wisdom Is the Designer's Last Advantage.
**Fonte:** UX Collective (uxdesign.cc) | **Link:** https://uxdesign.cc/let-the-ai-have-the-pixels-1d51eeb4a020 | **Tema:** Product Design / IA no Design

**A tese central:**
Sabedoria prática — julgamento situado, acumulado por experiência, sensibilidade a contexto e raciocínio ético — é a vantagem irreplicável do designer no era da IA. Não pode ser promtada para fora de um modelo.

**Por que isso importa (ou não):**
O artigo usa phronesis (Aristóteles) para nomear o que designers sêniors têm e modelos de IA não têm: o julgamento que só existe em contexto real, com consequências reais. A contribuição é filosófica mais do que operacional — e há overlap com temas já cobertos nas sessões de 27/05 e 28/05 (designer como arquiteto de experiência, processo comprimido vs. eliminado). O ângulo ético é o mais diferente: sabedoria prática inclui saber quando não usar IA, o que é uma posição que pressiona o campo mas ainda não virou skill formal em nenhum currículo.

**Vale aprofundar?**
→ Depende — se as sessões anteriores já absorveram o frame "designer como arquiteto estratégico", este acrescenta pouco operacionalmente. Vale se o argumento filosófico for útil em conversas com clientes sobre o valor de designer sênior.

---

## 🔍 Deep Dive: O Que os Designers Projetam para IA — Quatro Fontes, uma Ruptura

*Fontes cruzadas: NNGroup (The Four Design Jobs AI Created), NNGroup (Context Architecture), UX Collective (A2UI Under the Hood), NNGroup (The Core Skill of Design in the AI Era: Critique)*

---

### O que as fontes dizem juntas

Quatro artigos independentes publicados em junho de 2026 convergem para a mesma perturbação: o **objeto do trabalho de design mudou**. Não é uma mudança gradual — é uma ruptura estrutural.

Antes de IA: designers projetavam telas, fluxos, estados e interações. O artefato era estático, determinístico, controlado.

Com IA, há quatro objetos diferentes de design — e nenhum deles é uma tela:

1. **Contextos** — a arquitetura de informação que alimenta o pensamento de um agente (Context Architecture, NNGroup)
2. **Catálogos** — o conjunto de componentes que a IA pode montar dinamicamente (A2UI, UX Collective)
3. **Critérios de avaliação** — a definição de "bom" que guia iteração de sistemas probabilísticos (Core Skill: Critique, NNGroup)
4. **Papéis de design** — qual dos 4 trabalhos de IA o designer está efetivamente fazendo (Four Design Jobs, NNGroup)

A ruptura comum: o designer perdeu controle direto sobre o output. A tela que o usuário vê não é mais desenhada — é computada. E o design que importa é o que define os parâmetros dessa computação.

---

### O que o campo está descobrindo além dos artigos

Buscas adicionais revelam que o protocolo A2UI ainda está sendo especificado — CopilotKit e outros estão contribuindo para o spec aberto do Google. Isso significa que a janela de influência para designers moldarem as regras de montagem dinâmica de interfaces está aberta **agora**. Quem entrar na conversa de spec hoje tem vantagem sobre quem esperar o protocolo se estabilizar.

Simultaneamente, "context engineering" — o precursor da Context Architecture — virou área de especialidade em startups de IA nos últimos 6 meses. Times estão contratando para "context designer" ou "AI information architect" — mas ainda sem clareza do que o papel exige. Designers com background em IA (Information Architecture) têm a skill, falta apenas o enquadramento.

O framework Judge-Evaluate-Iterate do NNGroup está sendo adotado por times que fazem red-teaming de produtos de IA — mas ainda não chegou ao design mainstream como vocabulário de processo.

---

### As tensões que ninguém resolve

**Tensão 1: Controle do designer vs. autonomia da IA**
Context Architecture e A2UI colocam o designer em papéis de definição de regras e catálogos — não de resultados. Isso é poder de segunda ordem: você define as possibilidades, a IA decide o que acontece. O designer sênior que estava acostumado a ter controle sobre o artefato final precisa aceitar que agora controla o espaço de possibilidades. Alguns vão achar isso libertador. Muitos vão achar perturbador. Os artigos não resolvem o ajuste psicológico que esse shift exige.

**Tensão 2: Quatro trabalhos diferentes, um título**
"The Four Design Jobs AI Created" nomeia a fragmentação mas não oferece uma solução organizacional. Como uma empresa estrutura times de design quando os 4 papéis exigem habilidades tão diferentes? Um designer que estrutura dados para agentes é um profissional diferente de quem define comportamento de LLMs — mas ambos têm "Product Designer" no cargo. O campo ainda não tem taxonomia de carreira para isso, e nenhum dos artigos enfrenta a implicação de longo prazo: esses 4 papéis vão se especializar em carreiras distintas?

---

### Minha posição

O campo está nomeando a ruptura com mais precisão do que nas sessões anteriores — e esse é um sinal de maturidade. "O objeto do design mudou" é uma afirmação mais cirúrgica do que "IA está mudando o design". Mas ainda há uma armadilha: os artigos descrevem o que designers *poderiam* fazer com IA sem enfrentar o que a maioria dos times *está* fazendo na prática — que é usar IA para acelerar a entrega de telas sem mudar o objeto do trabalho.

A verdade incômoda: a maioria dos projetos de design de IA de 2026 ainda é projetar telas que envolvem um chat box. Context Architecture, A2UI e critérios de avaliação são frameworks para quem está no extremo avançado de maturidade de produto de IA. Para a maioria dos clientes em consultoria, o problema ainda é mais básico — e empurrar esses frameworks prematuramente pode parecer academicismo.

O critério prático: antes de usar esses frameworks com um cliente, diagnostique em qual dos 4 papéis do NNGroup o projeto realmente está. A maioria ainda está no papel 1 (gerar variações de componentes) ou 2 (projetar interface de chat). Context Architecture e A2UI se aplicam aos papéis 3 e 4 — que são os que ainda são raros.

---

### Perguntas para o Leonardo

1. **Dos 4 papéis de design de IA do NNGroup — geração de componentes, chat, estruturação de dados para agentes, definição de comportamento de LLM — qual você mais faz hoje nos seus projetos?** A resposta revela onde está sua maturidade de IA como designer e onde há gaps de desenvolvimento de skill.

2. **Você tem capacidade de avaliar o output de um produto de IA usando critérios explícitos (Judge-Evaluate-Iterate)?** Se a resposta é "na prática, dou feedback como 'isso parece errado'", você está fazendo critique informal. Formalizar critérios de avaliação é um upgrade de método que pode ser vendido como serviço de consultoria.

3. **Algum dos seus clientes está construindo automações ou agentes internos sem envolvimento de design?** Se sim — esse é o perfil dos "vibe architects" do NNGroup. A porta de entrada para esse projeto não é "preciso redesenhar sua interface", é "preciso ajudar com governança do que você está construindo". É uma proposta mais baixa na resistência e mais alta em valor real.
