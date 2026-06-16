---
tags:
  - pd-research
  - product-design
  - curadoria
data: 2026-06-16
---

# PD Research — 16 de junho de 2026

## Artigos encontrados

---

### 1. AI in Design 2026: The Inflection Point Is Here
**Fonte:** Designer Fund / Foundation Capital | **Link:** https://stateofaidesign.com/ | **Tema:** IA no Design

🆕 **Nova fonte descoberta** — Designer Fund e Foundation Capital publicam relatório anual próprio (stateofaidesign.com), baseado em survey com 900+ designers de 60 países e 25+ entrevistas em profundidade, com estudos de caso de Anthropic, Framer, Linear, Notion, Shopify, Sierra e Stripe.

**A tese central:**
Em 12 meses, o campo cruzou o ponto de não retorno: uso semanal de IA entre designers saltou de 54% para 91%, a metade já fez deploy de código gerado por IA em produção, e o toolstack médio passou de 3 para 7 ferramentas.

**Por que isso importa (ou não):**
O dado mais revelador não é a adoção — é o mix de ferramentas: Claude ultrapassou ChatGPT como a IA mais usada por designers (52% → 78% em um ano). Isso sugere que o tipo de trabalho que designers estão fazendo mudou de geração de imagem/texto para raciocínio complexo e integração com código. O dado de "50% fizeram deploy de código AI em produção" muda a conversa: não é mais sobre "designers que sabem codificar" como diferencial — está virando norma. Para um PD Sênior em consultoria, esse é o benchmark do novo padrão de mercado.

**Vale aprofundar?**
→ Sim — relatório com dados primários e escala global. Referência obrigatória para posicionamento de carreira e para conversas com clientes sobre capacidades de time de design.

---

### 2. The Four Design Jobs AI Created (So Far)
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/design-jobs-ai-created/ | **Tema:** IA no Design / Product Design

**A tese central:**
"AI design" não é um trabalho — são quatro trabalhos distintos que exigem habilidades e estruturas organizacionais diferentes: (1) usar IA para gerar variações de componentes de design system, (2) projetar interfaces conversacionais (chat, voz), (3) estruturar dados para que agentes de IA possam interpretá-los corretamente, e (4) definir o comportamento de LLMs.

**Por que isso importa (ou não):**
O NNGroup está nomeando um problema organizacional real: quando um time fala em "estratégia de AI design", cada pessoa imagina uma das quatro coisas diferentes. Seis meses depois, o projeto não avançou e ninguém sabe por quê. A taxonomia é mais útil como ferramenta de diagnóstico do que de execução — ela força a pergunta: "De qual dos quatro trabalhos estamos falando?" Para um PD Sênior em consultoria, isso é ferramenta imediata para estruturar escopo com clientes e evitar projetos de AI que naufragam por desalinhamento de expectativa.

**Vale aprofundar?**
→ Sim — taxonomia prática, aplicável na próxima reunião de kickoff de projeto com componente de IA.

---

### 3. The Core Skill of Design in the AI Era: Critique
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/ai-era-critique/ | **Tema:** IA no Design / Product Design

**A tese central:**
Construir produtos de IA de qualidade exige codificar o julgamento de design em critérios de avaliação explícitos — sem definir o que é "bom" antes de gerar, você não consegue iterar. O framework proposto é Judge-Evaluate-Iterate.

**Por que isso importa (ou não):**
O exemplo do artigo é cirúrgico: um LLM que responde "é improvável chover" quando há 30% de chance — tecnicamente abaixo de 50%, mas alto o suficiente para a maioria das pessoas querer saber. Esse não é um bug de engenharia: é uma decisão de design que ninguém tomou explicitamente. Para designers acostumados a validar outputs visuais, a mudança exigida é profunda: agora você precisa definir critérios para comportamentos probabilísticos em sistemas que variam a cada run. O shift de "como isso parece?" para "isso está correto dado o contexto do usuário?" é o núcleo do novo trabalho de design.

**Vale aprofundar?**
→ Sim — muda a forma de pensar processos de QA e iteração em produtos de IA. O framework Judge-Evaluate-Iterate tem aplicação direta.

---

### 4. Context Architecture
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/context-architecture/ | **Tema:** IA no Design / Tech + Produto

**A tese central:**
Arquitetura de contexto aplica os princípios de arquitetura de informação a sistemas de IA: labels consistentes, estrutura clara e memória bem organizada são o que permite que agentes raciocinem corretamente — um prompt bem escrito não consegue compensar contexto mal estruturado.

**Por que isso importa (ou não):**
É um campo emergente sem nome consolidado no mercado ainda. A analogia com IA (Information Architecture) é precisa e útil: assim como um IA ruim de website faz o usuário se perder, um "context architecture" ruim faz o agente de IA tomar decisões erradas ou incoerentes. Para designers que estão construindo produtos com RAG, agentes ou memória persistente, isso reposiciona um problema que parecia técnico como problema de design. A pergunta prática: quem no seu time está responsável por decidir o que entra e como está estruturado no contexto que o agente recebe?

**Vale aprofundar?**
→ Sim — artigo fundacional de um campo que vai crescer. Chegar cedo nessa discussão é vantagem competitiva de consultoria.

---

### 5. How To Make Your Design System AI-Ready
**Fonte:** Smashing Magazine | **Link:** https://www.smashingmagazine.com/2026/06/how-make-design-system-ai-ready/ | **Tema:** Tech + Produto / Design Systems

**A tese central:**
Design systems precisam de "spec files" — arquivos Markdown estruturados com regras explícitas de espaçamento, cores, uso de componentes e prioridades — mais uma camada de tokens atualizada, para que IA gere protótipos consistentes sem inventar valores.

**Por que isso importa (ou não):**
O problema que o artigo resolve é imediato: protótipos gerados por IA que violam o design system porque a IA não tem acesso às regras de forma que consiga interpretar. A solução não depende de ferramentas específicas — é um modelo de documentação. O detalhe mais valioso é a "sync routine": quando o design system é atualizado, o processo precisa identificar quais spec files ficaram desatualizados, caso contrário a IA continua gerando outputs baseados em versões antigas. Para consultores que entregam design systems, isso muda o que precisa ser incluído no handoff.

**Vale aprofundar?**
→ Sim — guia prático com implementação imediata. Essencial para qualquer projeto que usa Claude Code, Cursor ou similares com design system de cliente.

---

### 6. Designing for AI Means Designing Like It's 1999
**Fonte:** UX Collective | **Link:** https://uxdesign.cc/designing-for-ai-means-designing-like-its-1999-da9c53d24644 | **Tema:** IA no Design / Product Design

**A tese central:**
O momento atual de design para IA se parece com 1999 na web: convenções não estão consolidadas, os demos enganam, e o julgamento do designer importa mais — não menos — exatamente porque o padrão ainda não está hardened.

**Por que isso importa (ou não):**
O argumento central é contraintuitivo e valioso: a interface conversacional de IA parece democratizante e "natural", mas pode estar escondendo o problema real de produto em vez de resolvê-lo. A frase mais útil: "The demo is the easy 80%. The product lives in the other 20%." A analogia com Flash intros de 1999 — deslumbrantes em demo, inutilizáveis no produto real — é direta. Para um PD Sênior em consultoria, isso é enquadramento cirúrgico para a conversa com clientes que acham que um chatbot bonito resolve o problema de produto. Também é argumento para por que o julgamento de designer ainda tem valor diferencial quando o mercado está se enchendo de outputs gerados por IA.

**Vale aprofundar?**
→ Sim — bom argumento de posicionamento de carreira e de consultoria. Aplicável imediatamente em conversas com clientes empolgados com demos.

---

### 7. The Hidden Why: Behavioral Economics for UX
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/behavioral-economics-for-ux/ | **Tema:** Product Design / UX Research

**A tese central:**
Economia comportamental ajuda UX a investigar por que a intenção do usuário não vira ação — e provê um vocabulário (vieses cognitivos, heurísticas, efeitos de ancoragem) para projetar experiências que reduzem esse gap.

**Por que isso importa (ou não):**
Não é assunto novo, mas o NNGroup está publicando isso em junho de 2026 por um motivo implícito: produtos de IA estão cheios de problemas de "gap intenção-ação" que ferramentas de IA sozinhas não resolvem. Um agente que toma uma ação "tecnicamente correta" que o usuário não esperava é um problema de economia comportamental, não de engenharia. Conhecer esses frameworks aumenta a capacidade de projetar sistemas de IA que reduzem surpresas indesejadas. O risco do artigo é ser genérico demais — vale a leitura para quem não tem base em BE, mas não traz dado novo para quem já tem.

**Vale aprofundar?**
→ Depende — leitura de base sólida. Valioso se você não tem familiaridade com behavioral economics aplicado a UX. Se já tem, o artigo provavelmente não traz novidade suficiente.

---

### 8. "Design rápido que não entrega nada é o próximo problema das empresas"
**Fonte:** Product Guru's 🇧🇷 | **Link:** https://www.productgurus.com.br/p/design-rapido-que-nao-entrega-nada | **Tema:** Product Design

**A tese central:**
Protótipo bonito não é entrega — e a capacidade de gerar design rápido com IA está criando um novo tipo de dívida: design que parece feito, foi validado em demo, mas nunca foi adotado.

**Por que isso importa (ou não):**
A perspectiva vem de AJ, Head of Design do The Times of London, operando em escala real de produto jornalístico. O diagnóstico é direto: empresas estão confundindo velocity de design com valor entregue, e o resultado é sprint infinita que não move métrica nenhuma. O ponto sobre "synthetic personas com 97% de precisão mudando a pesquisa" é o mais interessante e também o menos desenvolvido — precisaria de fonte adicional. Para consultores, a tese é difícil de comunicar mas crítica: como você demonstra que entregou design com adoção real, não só design bonito?

**Vale aprofundar?**
→ Sim — perspectiva prática de quem opera em escala. Útil para calibrar conversas com clientes sobre o que conta como progresso e como definir sucesso de um projeto de design.

---

### 9. Por que usuários abandonam seu produto após o onboarding
**Fonte:** Product Guru's 🇧🇷 | **Link:** https://www.productgurus.com.br/p/por-que-usuarios-abandonam-seu-produto | **Tema:** Product Design

**A tese central:**
O problema de ativação não está no onboarding em si, mas no gap entre o que o produto promete e o Time to Value real — e demos interativos falsos (fake interactive demos) pioram esse gap ao criar expectativas que o produto real não sustenta.

**Por que isso importa (ou não):**
Artigo operacional que resolve um problema recorrente: produto entregue que não é adotado. A crítica a fake interactive demos é diretamente relevante agora — essa prática explodiu com IA e está sistematicamente criando expectativas que o produto real não consegue cumprir. Para um PD Sênior em consultoria, o risco é claro: entrega visualmente aprovada em sprint review, queda de retenção 30 dias depois, e o time de design leva culpa por um problema que foi criado no momento de fazer o demo. Saber nomear esse padrão antes de acontecer é trabalho de consultoria sênior.

**Vale aprofundar?**
→ Depende — relevante se você trabalha com produtos em fase de crescimento ou ativação. Menos urgente para projetos em discovery ou redesign estratégico.

---

## 🔍 Deep Dive: O Design Está se Especializando na Era da IA — e o Mercado Ainda Não Sabe Contratar Isso

*Fontes cruzadas: Designer Fund AI in Design 2026 (stateofaidesign.com), NNGroup (The Four Design Jobs AI Created), NNGroup (The Core Skill of Design in the AI Era: Critique), NNGroup (Context Architecture), UX Collective (Designing for AI means designing like it's 1999)*

---

### O que as fontes dizem juntas

Cinco fontes independentes publicadas no último mês convergem para o mesmo diagnóstico: o design para IA não é uma nova camada sobre o design tradicional — é um conjunto de disciplinas distintas que estão se separando rapidamente, com habilidades, critérios de qualidade e estruturas organizacionais diferentes entre si.

O NNGroup nomeia isso de forma mais direta: são quatro trabalhos diferentes que o mercado ainda está agrupando sob um mesmo título. O Designer Fund confirma com dados: o toolstack do designer triplicou em um ano (3→7 ferramentas) e Claude — ferramenta de raciocínio complexo — ultrapassou ChatGPT — ferramenta de geração rápida — como a mais usada. Isso não é acidente: sugere que os designers que estão gerando mais valor são os que usam IA para pensar, não só para gerar.

O artigo "Designing for AI means designing like it's 1999" conecta os pontos: quando convenções não estão consolidadas, o julgamento humano pesa mais — e agora as convenções de design para IA ainda não existem. Quem está definindo esses padrões agora é quem vai ter influência desproporcional sobre o campo pelos próximos 5-10 anos.

A "Context Architecture" do NNGroup empurra um passo além: há uma disciplina emergindo que não tem nome, não tem cargo, e não tem processo estabelecido — e ela é crítica para a qualidade de qualquer produto com IA.

---

### O que o campo está descobrindo além dos artigos

O dado do Designer Fund que mais chama atenção não é o óbvio (91% de adoção) — é o que ele implica: a metade dos designers que fizeram deploy de código em produção está operando em um papel que não existia formalmente dois anos atrás. Não há job description para isso. Não há trilha de carreira. Não há benchmark de salário consolidado.

Simultaneamente, o NNGroup está publicando três artigos em sequência sobre habilidades específicas para design de IA (critique, context architecture, os quatro trabalhos). Isso não é coincidência — é resposta à demanda do mercado por frameworks que ainda não existem.

O campo está descobrindo em tempo real: qual é a habilidade mais escassa? Não é executar com IA. É avaliar o que a IA gerou. O framework "Judge-Evaluate-Iterate" do NNGroup tenta estruturar isso, mas ainda está no nível de artigo de blog, não de prática estabelecida.

---

### As tensões que ninguém resolve

**Tensão 1: Especialização vs. fungibilidade**

O relatório do Designer Fund mostra designers se tornando mais técnicos (code em produção) e mais estratégicos (acesso a dados de negócio) ao mesmo tempo. O NNGroup diz que existem quatro trabalhos distintos. As duas coisas não podem ser verdade: ou o designer está se especializando em um dos quatro trabalhos, ou está se tornando um generalista expandido. O mercado parece querer os dois — e o designer individual que tenta atender os dois vira mediocre nos dois. Ninguém está resolvendo esse trade-off explicitamente.

**Tensão 2: Velocidade de geração vs. qualidade de julgamento**

Designer Fund: 75% usam IA diariamente. NNGroup (Core Skill: Critique): a habilidade mais importante agora é avaliar o que a IA produziu. As duas afirmações são compatíveis em teoria, mas na prática o mercado está recompensando velocidade de output — e a habilidade de julgamento se desenvolve devagar, com prática deliberada, não com adoção de ferramenta. Quem está usando IA para ir rápido está potencialmente atrofiando a habilidade de julgamento que é o único diferencial defensável de longo prazo.

---

### Minha posição

O mercado está cometendo o erro de 2012 com mobile: todo mundo "adotou" mobile, mas poucos redesenharam o produto para o contexto de uso mobile real. A maioria encolheu a interface. O resultado foram 5 anos de "mobile-first" como buzzword sem mudar o que precisava mudar.

Agora a versão IA desse erro é: todo mundo "adotou" IA, mas a maioria está usando para acelerar o que já fazia. O dado do Designer Fund (toolstack 3→7 ferramentas) parece positivo mas pode ser o sintoma: cada ferramenta nova foi adicionada para fazer a mesma coisa mais rápido, não para fazer algo diferente.

O NNGroup está mais próximo do diagnóstico correto: o trabalho que realmente importa agora é definir critérios de avaliação (critique), estruturar contexto para que agentes raciocinem bem (context architecture), e clarear qual dos quatro trabalhos de AI design você está de fato fazendo. Essas três coisas exigem julgamento profundo de produto — não velocidade de execução.

Para um PD Sênior em consultoria, o posicionamento mais valioso em 2026 não é "eu uso IA para entregar mais rápido". É "eu sei avaliar o que IA gera, estruturar contexto para que agentes trabalhem bem, e distinguir qual tipo de AI design o seu problema exige". Isso não está nos job descriptions ainda — mas vai estar.

---

### Perguntas para o Leonardo

1. **Nos seus projetos atuais, quando você usa IA para gerar algo — um fluxo, um texto, uma análise — você tem critérios explícitos para saber se o output é bom?** O NNGroup diz que a habilidade de critique é a mais crítica do momento. Se você avalia "na intuição", isso não escala para times e não se transfere para clientes.

2. **Dos quatro tipos de "AI design" que o NNGroup identificou (variações de DS, interfaces conversacionais, estruturação de dados para agentes, definição de comportamento de LLM), qual você está sendo contratado para fazer?** E qual você está preparado para fazer? O gap entre os dois é onde está o próximo investimento de desenvolvimento.

3. **Você já adicionou "spec files" ou algum tipo de documentação estruturada para que ferramentas de IA gerem outputs consistentes com o design system do seu cliente?** Se não, o que está impedindo — é processo, é ferramentas, ou é falta de demanda do cliente? A resposta revela onde a resistência está no seu contexto específico.
