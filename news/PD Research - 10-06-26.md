---
tags:
  - pd-research
  - product-design
  - curadoria
data: 2026-06-10
---

# PD Research — 10 de junho de 2026

## Artigos encontrados

---

### 1. The Four Design Jobs AI Created (So Far)
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/design-jobs-ai-created/ | **Tema:** IA no Design

**A tese central:**
"AI design" deixou de ser uma categoria única e se bifurcou em quatro tipos de trabalho fundamentalmente distintos — e confundir os quatro é o maior erro de carreira que um designer pode cometer agora.

**Por que isso importa (ou não):**
Os quatro papéis identificados pela NNGroup são: (1) usar IA para gerar variações de componentes de design system; (2) desenhar interfaces de chat/conversa; (3) estruturar dados para que agentes de IA consigam interpretá-los; (4) definir o comportamento de um LLM. São disciplinas diferentes, com critérios de qualidade diferentes, em estruturas organizacionais diferentes. Para um PD Sênior em consultoria, isso tem implicação direta de posicionamento: qual dos quatro você domina? Em qual você está sendo contratado sem perceber? Qual cobra mais? Publicado em 5 de junho de 2026 — fresco e urgente.

**Vale aprofundar?**
→ Sim — artigo de orientação de carreira publicado em junho de 2026. Leitura essencial para qualquer designer que trabalha ou pretende trabalhar com IA.

---

### 2. Prompt Is Not Interface — UI Patterns That Won't Survive, and How to Make Claude Follow Your Design System
**Fonte:** UX Collective (uxdesign.cc) | **Link:** https://uxdesign.cc/prompt-is-not-interface-ui-patterns-that-wont-survive-how-to-make-claude-follow-your-design-0ce6ac741796 | **Tema:** Prompts para Product Design / IA no Design

**A tese central:**
O prompt de texto não é uma interface — é a ausência de uma interface — e designers precisam aprender a injetar seu design system em ferramentas como o Claude para que a IA entregue outputs coerentes com a identidade do produto.

**Por que isso importa (ou não):**
Fabricio Teixeira (editor do UX Collective) cobre três coisas em um artigo: (1) o prompt de texto como regressão de interface, não evolução — "os sistemas de IA mais avançados da história pedem que nos comuniquemos por um cursor piscando em uma caixa de texto vazia. Voltamos atrás no sentido mais literal"; (2) quais padrões de UI atuais não vão sobreviver à IA; (3) como fazer o Claude seguir seu design system na prática. O ponto sobre Claude e design system é diretamente aplicável para quem já usa Claude Code ou ferramentas similares em projetos reais. Para um PD Sênior que usa IA no workflow, este é o artigo mais operacional da sessão.

**Vale aprofundar?**
→ Sim — leitura obrigatória para quem já usa Claude, Cursor ou qualquer LLM no processo de design ou entrega.

---

### 3. Intent by Discovery: Designing the AI User Experience
**Fonte:** Jakob Nielsen on UX (jakobnielsenphd.substack.com) | **Link:** https://jakobnielsenphd.substack.com/p/intent-ux | **Tema:** IA no Design

**A tese central:**
A IA mudou o paradigma fundamental de UX: o usuário não mais opera um sistema dando comandos, mas delega uma intenção — e designers precisam aprender a projetar para esse novo contrato, onde o usuário reconhece soluções em vez de especificá-las.

**Por que isso importa (ou não):**
Nielsen descreve o shift de "command-based" para "intent-based" como a maior mudança de paradigma de UX em 60 anos. Em sistemas de intenção, o usuário não especifica como — só o quê e por quê. O designer, nesse contexto, não projeta a interface que o usuário opera, mas a "camada de orquestração" que interpreta a intenção e age. O conceito de "navegação de espaço latente de soluções" é especialmente provocador: em vez de clicar em opções predefinidas, o usuário vai reconhecer soluções que a IA sugere — o que muda o que é prototipagem, onboarding e "flow" de ponta a ponta. Artigo de março de 2026, fora da janela de 30 dias, mas fundacional para entender tudo o que está acontecendo no campo.

**Vale aprofundar?**
→ Sim — talvez o artigo mais importante de Nielsen dos últimos meses. Recomendo ler junto com "The Four Design Jobs AI Created" para ter o diagnóstico completo.

---

### 4. Designing for AI Means Designing Like It's 1999
**Fonte:** UX Collective (uxdesign.cc) | **Link:** https://uxdesign.cc/designing-for-ai-means-designing-like-its-1999-da9c53d24644 | **Tema:** IA no Design / Tech + Produto

**A tese central:**
O ambiente de design para IA hoje é idêntico ao design para a web em 1999: plataforma instável, protocolos improvisados, e o risco real de que o trabalho cuidadoso de hoje seja silenciosamente invalidado em meses pela evolução do próprio sistema.

**Por que isso importa (ou não):**
Patrick Neeman usa uma analogia precisa: em 1999, designers apostavam em Netscape ou IE e construíam com table aninhadas. Hoje, apostam no Model Context Protocol — lançado pela Anthropic em 2024, adotado rapidamente por ChatGPT, Cursor e Gemini — sem saber o que vem depois. O detalhe mais perturbador: modelos de fronteira estão dobrando sua capacidade de completar tarefas a cada 7 meses. Isso invalida silenciosamente o design construído em torno das limitações do modelo anterior. Para designers em consultoria, isso é um argumento concreto para evitar lock-in de arquitetura: não construa para o modelo de hoje, construa para a intenção do usuário.

**Vale aprofundar?**
→ Sim — perspectiva histórica valiosa e argumento estratégico para evitar over-engineering em produtos de IA.

---

### 5. Agentic AI, Design Systems & Figma: A Practical Guide
**Fonte:** UX Collective (uxdesign.cc) | **Link:** https://uxdesign.cc/agentic-ai-design-systems-figma-a-practical-guide-6ab0b681718d | **Tema:** Tech + Produto / IA no Design

**A tese central:**
Design systems no Figma já são a fundação técnica para que agentes de IA construam features inteiras de forma consistente — e designers que dominam isso têm poder arquitetural real sobre o produto, não apenas sobre a interface.

**Por que isso importa (ou não):**
Christine Vallaure (fundadora da moonlearning.io) descreve uma demo real com Brad Frost e Dominic Nguyen: um agente recebeu o prompt "Adicione um componente de reviews do cliente" e — sem que existisse componente de reviews no design system — encontrou os componentes Star, Typography e Avatar, leu seus props e estados, compôs algo novo, e escreveu o código e os testes. Tudo isso no tempo de escrever um ticket do Jira. O que isso significa: quem define o design system define o que o agente pode e não pode fazer. Isso é poder real de arquitetura de produto, não apenas consistência visual. Publicado em março de 2026 — fora da janela de 30 dias, mas prático demais para ignorar.

**Vale aprofundar?**
→ Sim — especialmente para quem mantém ou orienta design systems. Muda o critério de qualidade de um DS: não é só "consistência visual", é "legibilidade por agentes".

---

### 6. Practical Interface Patterns for AI Transparency (Part 2)
**Fonte:** Smashing Magazine | **Link:** https://www.smashingmagazine.com/2026/05/practical-interface-patterns-ai-transparency/ | **Tema:** IA no Design

**A tese central:**
Spinners de loading falham em produtos de IA agentica porque não comunicam a natureza do "pensamento" — e há padrões específicos de microcopy e feedback de status que constroem confiança onde spinners destroem.

**Por que isso importa (ou não):**
Victor Yocco (UX Researcher na ServiceNow, autor do livro em desenvolvimento "Designing Agentic AI Experiences") argumenta que a solução para o problema de "o agente sumiu por 30 segundos" não é técnica — é editorial: microcopy claro e simples que explica o que está acontecendo, etapa por etapa. A distinção entre "pensando" e "baixando" é invisível para o usuário sem design deliberado. Este é o artigo mais diretamente aplicável da sessão para quem está desenhando produtos com IA agentica. A Parte 1 (mapear decision nodes para saber onde comunicar, abril de 2026) complementa: https://www.smashingmagazine.com/2026/04/identifying-necessary-transparency-moments-agentic-ai-part1/

**Vale aprofundar?**
→ Sim — leia as duas partes juntas. Parte 1 mapeia onde comunicar; Parte 2 ensina como comunicar.

---

### 7. The Hidden Why: Behavioral Economics for UX
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/behavioral-economics-for-ux/ | **Tema:** Product Design / UX Research

**A tese central:**
Behavioral economics oferece frameworks estruturados (COM-B, Fogg Behavior Model, 3B Framework, EAST) para diagnosticar por que a intenção do usuário não se transforma em ação — um problema que UX padrão frequentemente não consegue identificar.

**Por que isso importa (ou não):**
Publicado em 5 de junho de 2026, o artigo não é revolucionário — behavioral economics para UX é tema de pelo menos 5 anos. O que o NNGroup faz aqui é consolidar os frameworks mais aplicáveis com atenção especial ao 3B (Behavior → Barriers → Benefits) como ferramenta de diagnóstico para consultores. Para quem trabalha em consultoria, isso é um playbook de discovery: começa pelo comportamento desejado, mapeia os obstáculos, entende os motivadores. Menos glamouroso que IA, mas mais consistentemente útil para diagnosticar problemas de produto que não são de interface.

**Vale aprofundar?**
→ Depende — se você já usa frameworks de behavioral economics, é revisão. Se não, é fundação. Leitura de 6 minutos que pode mudar como você estrutura conversas de discovery com clientes.

---

### 8. Dieter Rams Avoids Computers. His Ten Rules Still Fit Designing for AI.
**Fonte:** UX Collective (uxdesign.cc) | **Link:** https://uxdesign.cc/dieter-rams-avoids-computers-his-ten-rules-still-fit-designing-for-ai-499229fd049e | **Tema:** Product Design / IA no Design

**A tese central:**
Os 10 princípios de Dieter Rams — desenvolvidos para produtos físicos nos anos 1970, por um homem que nunca usou computador — se aplicam integralmente ao design de IA porque bom design nunca foi sobre tecnologia, mas sobre clareza e respeito pelo humano.

**Por que isso importa (ou não):**
Patrick Neeman usa Rams como contraponto deliberado ao hype: enquanto todo o campo debate novos frameworks para IA, um homem na casa dos 90 anos que nunca usou computador tem os princípios mais relevantes do campo. "Bom design é o mínimo necessário" e "bom design é honesto" são exatamente os princípios que a maioria dos produtos de IA violam ao adicionar personalidade desnecessária, animações decorativas e falsa empatia. Publicado em junho de 2026, é um antídoto bem-vindo à complexidade excessiva — e um argumento simples para apresentar a clientes que querem "IA com personalidade" antes de resolver problemas básicos de usabilidade.

**Vale aprofundar?**
→ Depende — bom para perspectiva e argumentação, não para framework novo. Útil se você precisa defender simplicidade em projetos de IA com stakeholders que querem "features de IA" antes de ter UX básico resolvido.

---

### 9. Vibe Designing with AI
**Fonte:** Design with AI — Xinran Ma (designwithai.substack.com) | **Link:** https://designwithai.substack.com/p/vibe-designing-with-ai | **Tema:** IA no Design / Prompts para Product Design

🆕 **Nova fonte descoberta** — Design with AI by Xinran Ma (designwithai.substack.com) tem 50.000+ assinantes e publica artigos semanais práticos sobre design com IA. Merece estar no radar permanente como fonte de workflows aplicáveis.

**A tese central:**
"Vibe designing" é um novo modo de ideação com IA onde o designer não é prescritivo na entrada — deixa a IA mostrar o que pode fazer primeiro e então aprofunda ou pivota, em vez de tentar especificar o output desde o início.

**Por que isso importa (ou não):**
O conceito inverte o fluxo padrão de "prompt detalhado → output controlado". Em vez disso: intenção ampla → exploração do que a IA produz → refinamento baseado no que surgiu. A distinção crucial de Xinran Ma é precisa: "vibe coding é linear, mas design não é" — o processo de ideação é iterativo e exploratório por natureza, e a IA se encaixa melhor como explorador do que como executor de especificações. Para um PD Sênior, isso muda como usar IA em discovery: menos controle inicial, mais capacidade de reconhecer a solução certa quando ela aparece. Há um artigo de seguimento sobre "vibe designing a partir de um design existente" que também vale verificar.

**Vale aprofundar?**
→ Sim — especialmente se você usa IA na fase de ideação e se frustra com a rigidez do prompt-output tradicional. O approach complementa bem o "Intent by Discovery" de Nielsen (artigo #3 desta sessão).

---

## 🔍 Deep Dive: O Design que Projeta o que Age — IA Como Sistema de Comportamento, Não de Interface

*Fontes cruzadas: NNGroup (The Four Design Jobs AI Created), UX Collective / Fabricio Teixeira (Prompt Is Not Interface), Jakob Nielsen (Intent by Discovery), Patrick Neeman (Designing Like 1999), Christine Vallaure (Agentic AI + Design Systems), Smashing Magazine / Victor Yocco (AI Transparency Patterns), Design with AI / Xinran Ma (Vibe Designing)*

---

### O que as fontes dizem juntas

Sete fontes independentes publicadas entre março e junho de 2026 convergem para um diagnóstico que ainda não tem nome consensual mas é muito claro em retrospecto: **o objeto do design mudou**.

Antes, designers projetavam interfaces — telas, fluxos, componentes, interações. O usuário olhava para o que o designer criou e clicava, tocava, navegava.

Agora, designers estão sendo chamados a projetar **sistemas que agem**: que tomam decisões, compõem componentes, executam tarefas, comunicam raciocínio. O usuário não opera mais — ele delega e supervisiona.

Isso implica três mudanças concretas:
- O critério de qualidade muda: não é "essa tela está clara?", é "esse agente está agindo de forma transparente e no momento certo?"
- O campo de trabalho do designer se expande: não é mais só Figma — é também design system (fundação para o agente), microcopy de transparência (durante a ação), e definição de intenção (o que o agente deve e não deve fazer)
- A IA dentro do produto já não é feature — é o produto. E o designer que não entender isso vai ser chamado para "polir a interface" enquanto engenharia toma as decisões que importam

---

### O que o campo está descobrindo além dos artigos

Dados emergentes mostram um gap crescente entre o que designers entendem como "trabalho de design" e o que está sendo exigido nos produtos de IA. A maioria dos designers ainda pensa em IA como "ferramenta" (aceleração de tarefas), não como "material de design" (algo com comportamento próprio que precisa ser projetado).

Os quatro papéis identificados pela NNGroup são evidência disso: times de produto estão criando esses papéis independentemente, sem nomenclatura, sem critérios de qualidade acordados, e muitas vezes sem envolver o designer. Os papéis existem nas organizações — o que não existe é o reconhecimento de que são trabalho de design.

Simultaneamente, a tensão entre "o prompt de texto como interface suficiente" e "a necessidade de projetar experiências de IA que vão além do prompt" está se materializando em dados de abandono: produtos de IA com apenas a caixa de texto têm taxas de abandono na primeira sessão significativamente maiores (cf. Death of the Empty State, sessão de 28/05/26).

---

### As tensões que ninguém resolve

**Tensão 1: O designer como dono do comportamento vs. o designer como consultor da interface**
Christine Vallaure e a NNGroup afirmam que o designer que controla o design system controla o que o agente pode e não pode fazer — poder real e concreto. Mas Fabricio Teixeira e Patrick Neeman documentam que as interfaces atuais de IA estão regredindo: o prompt de texto é mais primitivo que qualquer GUI de 1995. Quem fica responsável por projetar essa camada de interação? A maioria dos times ainda não tem resposta — e por default ela vai para produto ou engenharia.

**Tensão 2: Exploração vs. especificação na ideação com IA**
Xinran Ma (vibe designing) e Jakob Nielsen (intent-based UX) apontam que o usuário deveria poder explorar soluções sem especificar o output — a intenção é suficiente. Mas Victor Yocco e a Smashing documentam que agentes precisam de transparência proativa — o usuário precisa entender o que o agente está fazendo, mesmo sem ter pedido para ver. Quanto de espaço de exploração pode um agente ter antes de perder a confiança do usuário? Nenhuma fonte tem resposta. É a pesquisa de UX mais importante do momento.

---

### Minha posição

O campo está descobrindo que design de IA não é uma especialização — é uma reorganização de todas as especialidades existentes em torno de um novo objeto: o comportamento de sistema. Um designer de design system que entende como agentes consomem seus componentes é mais valioso do que um "AI designer" que sabe prompting mas não entende arquitetura de produto. Um UX researcher que sabe mapear decision nodes para transparência de IA vale mais do que alguém com "AI" no título mas sem métodos sólidos.

A janela de oportunidade para se posicionar nesses quatro papéis identificados pela NNGroup ainda está aberta — mas não por muito tempo. Dentro de 12 meses, esses papéis vão ter job descriptions, salários de referência e candidatos treinados especificamente para eles. Quem mapear sua expertise existente para o papel mais próximo agora tem vantagem de tempo sobre quem vai fazer isso quando o mercado já tiver precificado.

---

### Perguntas para o Leonardo

1. **Dos quatro papéis de "AI designer" identificados pela NNGroup, qual deles está mais próximo do que você já faz?** (1: geração de variações de design system com IA; 2: design de interfaces conversacionais; 3: estruturação de dados para agentes; 4: definição de comportamento de LLM.) O mapeamento consciente é o primeiro passo para comunicar esse valor para clientes — e cobrar por ele.

2. **Você já tentou fazer o Claude ou algum LLM seguir seu design system?** O artigo de Fabricio Teixeira (#2 desta sessão) traz o "como" disso — mas antes do como, vale perguntar se você já sentiu a dor do "por quê": outputs inconsistentes com a identidade do produto, componentes que o agente ignora, linguagem que não combina com o tom de voz. Se sim, esse artigo é leitura imediata.

3. **Nos seus projetos atuais de consultoria, quem está definindo o comportamento dos agentes de IA — você, produto, ou engenharia?** Se não for você, provavelmente não é porque não é trabalho de design. É porque ninguém ainda nomeou isso como trabalho de design — e esse gap é exatamente o que esses sete artigos estão documentando de ângulos diferentes.
