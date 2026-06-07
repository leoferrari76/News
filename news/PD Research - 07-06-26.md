---
tags:
  - pd-research
  - product-design
  - curadoria
data: 2026-06-07
---

# PD Research — 7 de junho de 2026

## Artigos encontrados

---

### 1. How To Make Your Design System AI-Ready
**Fonte:** Smashing Magazine | **Link:** https://www.smashingmagazine.com/2026/06/how-make-design-system-ai-ready/ | **Tema:** IA no Design / Tech + Produto

**A tese central:**
Design systems com inconsistências pequenas — valores hard-coded nunca limpos, decisões não documentadas, dependência de mockups para o agente "interpretar" — causam drift sistemático em protótipos gerados por IA; a solução é estruturar o design system como "spec files" em Markdown que o agente lê antes de gerar qualquer coisa.

**Por que isso importa (ou não):**
Este é o artigo mais prático publicado sobre design systems e IA em 2026 — e o primeiro que trata o Markdown como o formato nativo de comunicação entre designer e agente (não o Figma, não o Zeroheight, não o Storybook). A ideia de "audit scripts que escaneiam o protótipo e sinalizam valores hard-coded" é um ritual de QA que qualquer time pode implementar hoje. Para consultores, isso muda o entregável: a especificação de design system passa a ser um arquivo que a IA lê, não um documento que humanos folheiam.

**Vale aprofundar?**
→ Sim — leitura imediata e aplicável para qualquer projeto que já usa Claude Code, Cursor ou similares. Publicado há 4 dias.

---

### 2. How to Get Research Recommendations on the Roadmap
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/research-recommendations-roadmap/ | **Tema:** Product Design

**A tese central:**
O melhor momento para influenciar o roadmap é antes que alguém o chame de roadmap — quando as conversas ainda são informais e as opiniões ainda não estão cristalizadas; entrar depois da formalização é recuperar terreno perdido.

**Por que isso importa (ou não):**
Artigo cirúrgico para quem trabalha em consultoria e chega sempre depois que muitas decisões já foram tomadas. A tática de "pedir para participar do problem framing, não da reunião de handoff de specs" é um reposicionamento de entrada que pode ser proposto desde o primeiro contrato. O insight sobre "ligar research a métricas de PM" como forma de criar aliança antes da formalização do roadmap é especialmente útil para quem não tem poder hierárquico no cliente. Publicado em 29 de maio.

**Vale aprofundar?**
→ Sim — tática de influência aplicável imediatamente em qualquer engajamento de consultoria.

---

### 3. My Team of Agents: How I Get Claude to Do Tasks While I'm Away from the Computer
**Fonte:** Product Talk — Teresa Torres | **Link:** https://www.producttalk.org/my-team-of-agents/ | **Tema:** IA no Design

**A tese central:**
Um knowledge worker pode montar uma equipe de agentes Claude que executam tarefas rotineiras de forma autônoma — podcast-manager agent, sales-admin agent — de forma que ao acordar, a lista de tarefas do dia já está parcialmente construída pela IA.

**Por que isso importa (ou não):**
Teresa Torres é a inventora do framework de Opportunity Solution Trees e uma das vozes mais influentes em product discovery. O fato dela documentar publicamente como está construindo seus próprios agentes com Claude — e que isso funciona — é um sinal de maturidade de adoção que vai além do hype. O detalhe mais útil: cada agente tem uma persona definida ("podcast manager") com contexto específico, não é um prompt genérico. Para um PD Sênior em consultoria, isso levanta uma pergunta prática: quais tarefas repetitivas do seu workflow poderiam ser delegadas a um agente hoje?

**Vale aprofundar?**
→ Sim — o artigo é concreto e replicável, não aspiracional. Inclui exemplos de como os agentes estão configurados. Publicado em 20 de maio.

---

### 4. Becoming an AI-native designer
**Fonte:** UX Collective | **Link:** https://uxdesign.cc/becoming-an-ai-native-designer-828365b71109 | **Tema:** IA no Design

**A tese central:**
"AI-native" não significa usar IA para fazer o mesmo trabalho mais rápido — significa substituir entregáveis estáticos por demos funcionais e operar como condutor de agentes: emitindo direção, convertendo intenção em tarefas que a IA executa, e aplicando julgamento sênior para avaliar o que retorna.

**Por que isso importa (ou não):**
Jenny Wen, Design Lead do Claude, é citada dizendo que o processo de design tradicional está morto porque a velocidade de engenharia superou os workflows lineares de design. O autor Sen Lin documenta sua própria transição: Claude Code + Figma Make substituíram seus flows de prototipagem em Figma. A distinção crucial é que ele não está "usando IA para prototipar mais rápido" — está "deixando de prototipar em Figma e gerando interfaces diretamente via agente". Isso é uma mudança de stack, não de velocidade. O risco que ninguém menciona: quando o demo gerado pela IA é o entregável, quem é responsável pela qualidade da decisão de design que levou àquele demo?

**Vale aprofundar?**
→ Sim — um dos artigos mais honestos sobre o que "ser AI-native" significa na prática, não na teoria. Publicado em abril de 2026.

---

### 5. Using RAS to Guide UX Research Resource Allocation and Strategy
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/ras-research-resource-allocation/ | **Tema:** Product Design

**A tese central:**
O RAS (Research Allocation Strategy) é um framework para alocar recursos de UX research baseado em impacto real sobre decisões de produto, não em demanda interna ou outputs gerados — e a tendência temporal do score revela saúde da relação entre research e produto.

**Por que isso importa (ou não):**
Para consultores que precisam justificar investimento em research, esse framework transforma a negociação: de "quantas horas você quer?" para "qual o impacto que precisamos alcançar e como alocamos recursos para atingi-lo?". O dado de tendência temporal é o mais valioso — um RAS alto mas decrescente é um sinal de alerta antes que o problema vire crise de relação com o cliente. Complementa diretamente o Recommendation-Adoption Score publicado na sessão de 28/05. Publicado em 29 de maio.

**Vale aprofundar?**
→ Depende — muito útil se você está estruturando ou defendendo uma prática de UX research em um cliente. Pode ser combinado com o artigo #2 desta sessão para uma abordagem completa de influência de roadmap via research.

---

### 6. Closing the Loop: What to Do After a Design Critique Ends
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/after-design-critique/ | **Tema:** Product Design

**A tese central:**
A maioria dos designers investe em conduzir críticas bem, mas pula o followup — e esse passo ausente é a razão pela qual cultura de feedback silenciosamente se desfaz: quando pessoas contribuem e nunca ouvem o que aconteceu com o input delas, aprendem a parar de contribuir.

**Por que isso importa (ou não):**
Simples mas subestimado. A tática é concreta: uma mensagem no Slack depois da critique dizendo "isso mudou por causa do seu feedback, isso não mudou e por quê" fecha o loop de forma que leva menos de 10 minutos e tem efeito desproporcionalmente alto na cultura de colaboração. Para consultores externos — onde você não tem autoridade formal e precisa construir credibilidade via colaboração — essa é uma alavanca de relacionamento com o time de cliente. Publicado em 22 de maio.

**Vale aprofundar?**
→ Depende — conceito simples, mas o artigo provavelmente tem táticas adicionais que valem leitura rápida (5 min).

---

### 7. Designers: Prompts for Claude Code You Should Run on Your Application, Every Time
**Fonte:** Medium — Patrick Neeman | **Link:** https://medium.com/@usabilitycounts/claude-code-prompts-you-should-run-on-your-application-every-time-90ca4234eb56 | **Tema:** Prompts para Product Design

**A tese central:**
Prompts para Claude Code não devem ser descartáveis — devem ser rituais recorrentes de manutenção de produto, como uma revisão de acessibilidade automatizada, auditoria de performance, cheque de theming e cobertura de SEO, rodados toda vez que há mudança significativa.

**Por que isso importa (ou não):**
A ideia de "prompt como ritual de manutenção" é original e prática. Neeman é UX Sênior no Workday e está documentando uma prática real, não hipotética. Para designers que já usam Claude Code, isso reposiciona os prompts de "perguntas ad hoc" para "checklist sistemático de qualidade". O paralelo com "revisão de oil" e "manutenção preventiva" é eficaz — e o artigo provavelmente entrega uma lista de prompts concretos e prontos para copiar. Publicado em 22 de março de 2026.

**Vale aprofundar?**
→ Sim — leitura de 10 minutos com output imediato: um conjunto de prompts aplicável no próximo projeto. Especialmente útil para quem usa Claude Code em revisões de produto.

---

### 8. Behind the Scenes: Building AI-Generated Opportunity Solution Trees
**Fonte:** Product Talk — Teresa Torres | **Link:** https://www.producttalk.org/behind-the-scenes-ai-osts/ | **Tema:** IA no Design / Product Design

**A tese central:**
Teresa Torres está construindo e documentando o processo de gerar Opportunity Solution Trees com IA a partir de entrevistas com clientes — automatizando o framework de discovery que ela própria inventou.

**Por que isso importa (ou não):**
Tem algo significativo quando a pessoa que inventou um framework começa a automatizá-lo com IA. O OST é um dos frameworks mais importantes para product discovery — e ver como sua criadora está delegando partes do processo a agentes diz algo sobre até onde a IA já chegou em trabalho cognitivo complexo. O contraponto necessário: OSTs gerados por IA ainda precisam de julgamento humano para priorização e conexão com contexto real do produto. A IA acelera a síntese; não substitui o julgamento sobre o que importa. Publicado em 13 de maio.

**Vale aprofundar?**
→ Sim — especialmente se você usa OSTs no seu processo de discovery. O artigo anterior de Teresa na mesma série ("From Customer Interviews to an Opportunity Solution Tree—In Minutes") também vale a leitura paralela.

---

### 9. Rethinking The Experience Of System Tools
**Fonte:** Smashing Magazine | **Link:** https://www.smashingmagazine.com/2026/05/rethinking-experience-system-tools/ | **Tema:** Tech + Produto

**A tese central:**
Ferramentas de sistema e software utilitário não podem mais se dar ao luxo de ignorar experiência — a pergunta deixou de ser "por que melhorar a UX de utilidades?" e passou a ser "você pode se dar ao luxo de não melhorar?", especialmente quando alternativas com melhor experiência estão a um clique de distância.

**Por que isso importa (ou não):**
Kyrylo Levashov, Lead Product Designer da MacPaw, está fazendo um argumento econômico, não estético, para UX em produtos de utilidade. O dado implícito: com IA lowering the bar para criar alternativas, qualquer software utilitário que ignorar experiência vai perder mercado para concorrentes que não ignoram. Para consultores que trabalham em B2B, enterprise ou tooling — contextos onde o argumento histórico era "nosso usuário é técnico, não precisa de boa UX" — este artigo fornece a contra-narrativa atualizada. Publicado em 5 de maio.

**Vale aprofundar?**
→ Depende — muito relevante se você trabalha em produtos B2B, enterprise ou developer tools. Menos urgente para consumer products onde o argumento já era aceito.

---

### 10. The Rise of the Orchestrated User Interface (OUI)
**Fonte:** UX Collective | **Link:** https://uxdesign.cc/the-rise-of-the-orchestrated-user-interface-oui-ac4202d1777d | **Tema:** Tech + Produto / IA no Design

**A tese central:**
OUI (Orchestrated User Interface) é um paradigma emergente onde o usuário expressa intenção e o sistema orquestra dinamicamente a interface — diferente de IA embutida em UI tradicional, o OUI elimina navegação estruturada em favor de "intent resolution" em tempo real.

**Por que isso importa (ou não):**
Esse artigo nomeia algo que já estava acontecendo sem nome. "Chatbot-first" é uma implementação fraca de OUI. A versão madura é: o usuário não navega menus, não preenche formulários, não segue fluxos — ele expressa o que quer e o sistema compõe a interface que resolve aquilo. Para product designers, isso é uma virada de paradigma: você não projeta mais o estado do produto, projeta os princípios que governam como o produto se compõe em resposta à intenção do usuário. O desafio prático que ninguém resolveu ainda: como fazer discovery e teste de usabilidade em uma interface que muda a cada interação? Publicado em 28 de janeiro de 2026.

**Vale aprofundar?**
→ Sim — artigo fundacional para quem está pensando em arquitetura de produtos com IA. A pergunta que abre no final é mais valiosa do que as respostas que oferece.

---

🆕 **Nova fonte descoberta: Design Spells** — newsletter biweekly dedicada a micro-interações, easter eggs, hover states e detalhes que fazem produtos digitais parecerem vivos. Relançada em março de 2026. Disponível em: https://www.fundament.design/ e https://substack.com/top/design.

---

## 🔍 Deep Dive: O Designer como Engenheiro de Agentes

*Fontes cruzadas: Smashing Magazine (Design System AI-Ready), Product Talk/Teresa Torres (My Team of Agents), UX Collective/Sen Lin (AI-native designer), Medium/Patrick Neeman (Prompts for Claude Code), Product Talk/Teresa Torres (AI-Generated OSTs)*

---

### O que as fontes dizem juntas

Cinco fontes independentes, publicadas entre março e junho de 2026, convergem para o mesmo diagnóstico operacional: o trabalho do designer sênior está migrando de "criar artefatos" para "engenheirar os sistemas que criam artefatos".

Três padrões concretos emergem:

1. **O design system como linguagem de agente** (Smashing): o Figma deixa de ser o sistema de registro; spec files em Markdown passam a ser o que o agente lê antes de gerar qualquer coisa. Quem não documentar o design system nesse formato vai ter outputs de IA que derivam do brand.

2. **O workflow como time de agentes** (Teresa Torres): conhecimento workers seniores estão deixando de executar tarefas rotineiras manualmente e passando a definir personas de agentes que executam por eles. O trabalho é construir e calibrar os agentes — não fazer as tarefas.

3. **O entregável como demo funcional, não artefato estático** (Sen Lin): designers AI-native conectam design system ao Claude Code e geram interfaces diretamente, substituindo o ciclo Figma → handoff → desenvolvimento por design system → agente → código.

---

### O que o campo está descobrindo além dos artigos

O padrão que está emergindo mas ainda não virou artigo canônico: **a documentação de design está se tornando infraestrutura de IA, não documentação para humanos**. Isso muda profundamente o público-alvo dos artefatos de design — e quem não perceber vai produzir documentação que nem humanos leem nem máquinas entendem.

Há também um padrão de "prompt como ritual" (Patrick Neeman) que está aparecendo em várias conversas: designers experientes estão criando bibliotecas de prompts recorrentes — não ad hoc, mas sistemáticos — para revisões de acessibilidade, consistência de design system, cobertura de estados vazios. Isso é o equivalente de "code review automático" para design.

---

### As tensões que ninguém resolve

**Tensão 1: Velocidade de geração vs. responsabilidade pela decisão**
Sen Lin descreve que "demos substituem specs estáticas" como evolução. Mas quando um agente gera o demo, a decisão de design que levou àquele resultado é difusa — foi o prompt do designer? Foi a interpretação do agente? Foi o design system que o alimentou? Nenhum dos artigos endereça o problema de rastreabilidade de decisão de design em workflows AI-native. Em auditoria de produto, em handoff entre consultores, em post-mortem de problema de UX — quem foi responsável?

**Tensão 2: Agentes que executam vs. designers que julgam**
Teresa Torres descreve acordar com tarefas já feitas por agentes. Patrick Neeman descreve auditorias de produto rodando automaticamente. O campo está romantizando a delegação sem discutir o threshold de qualidade — quando o output do agente é bom o suficiente para ser aceito sem revisão humana? Nenhuma das fontes oferece critérios. Na prática, "aceitar sem revisar" e "revisar superficialmente" são comportamentos que vão coexistir com consequências diferentes — mas o campo ainda está no otimismo da novidade.

---

### Minha posição

O campo está descrevendo corretamente o que está acontecendo mas chamando de "evolução natural" o que é, na prática, uma transferência não planejada de responsabilidade. Quando um designer AI-native entrega um demo gerado por agente, e esse demo vai direto para desenvolvimento sem passar por design critique — quem fez o design? A pergunta não é filosófica. Tem impacto direto em como você cobra pelo trabalho, como você defende suas decisões em frente ao cliente, e como você explica um erro de UX que foi para produção.

A posição mais inteligente para um PD Sênior em consultoria: adotar AI-native workflows para ganhar velocidade, mas criar rituais explícitos de julgamento humano nos pontos onde o agente não pode substituir — research interpretation, trade-off de negócio vs. experiência, e avaliação de consistência estratégica. O agente faz 80% do trabalho; o sênior faz os 20% que determinam se os 80% foram na direção certa.

---

### Perguntas para o Leonardo

1. **No seu workflow atual, quais são as tarefas que você faz repetidamente mas que poderiam ser delegadas a um agente configurado uma vez?** O artigo da Teresa Torres sugere começar com tarefas de prep e síntese — não com as decisões criativas. Onde estaria o threshold para você?

2. **Você tem um design system documentado em formato que um agente conseguiria ler e seguir?** Não em Figma, não em Notion — em Markdown estruturado com regras explícitas. Se não, o artigo da Smashing é o ponto de partida. Isso pode ser uma proposta de valor nova para clientes: "entrego o design system em formato que o time de engenharia pode alimentar ao Claude Code".

3. **Quando você usa Claude Code ou similar para gerar interfaces, qual é o seu ritual de revisão?** Se não tem um ritual explícito, você está assumindo que o agente está tomando decisões de design por você sem um check. O artigo de Patrick Neeman sugere uma resposta: prompts de auditoria como manutenção preventiva.
