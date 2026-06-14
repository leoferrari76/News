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

### 1. Context Architecture
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/context-architecture/ | **Tema:** IA no Design / Tech + Produto

**A tese central:**
Chegou a terceira geração de competências em IA: depois do prompt engineering (como instruir) e do context engineering (o que incluir), o context architecture aplica os princípios clássicos de arquitetura de informação a sistemas de IA para que agentes interpretem dados corretamente e produzam respostas alinhadas ao usuário.

**Por que isso importa (ou não):**
Este é o artigo mais recente e mais denso da semana — publicado em 12 de junho. A evolução que o NNGroup documenta está acontecendo mais rápido do que a maioria dos times percebe: Tobi Lutke cunhou "context engineering" em 2025, o Gartner declarou que aparecerá em 80% das ferramentas de IA até 2028 — e agora o NNGroup vai além e traz o saber acumulado de décadas de Arquitetura de Informação (hierarquia, taxonomia, relacionamentos) para estruturar o contexto que alimenta agentes. O detalhe mais perturbador: "context is never neutral." O que entra no prompt de um agente carrega vieses, dependências e decisões que moldam o output antes de qualquer interface. Para um PD Sênior, isso reposiciona o trabalho: a competência estratégica em IA não está em escrever bons prompts — está em arquitetar o contexto do sistema.

**Vale aprofundar?**
→ Sim — conceito fundacional que vai aparecer em specs de produto nos próximos 12-18 meses. Quem chegar ao cliente com esse vocabulário antes dos concorrentes tem vantagem real de posicionamento.

---

### 2. Designing beneath the surface: The layers of AiUX
**Fonte:** Shape of AI — Emily Campbell (shapeofai.substack.com) | **Link:** https://shapeofai.substack.com/p/designing-beneath-the-surface-the | **Tema:** IA no Design

🆕 **Nova fonte descoberta** — Shape of AI é o Substack de Emily Campbell, pesquisadora de padrões de UX para produtos de IA. Nível técnico alto, especialização clara no tema.

**A tese central:**
Produtos de IA são compostos de camadas altamente interdependentes — modelo, harness, contexto, políticas, comportamentos emergentes — e designers precisam se tornar "multilíngues" nessas camadas, porque a experiência é formada muito antes de chegar à interface.

**Por que isso importa (ou não):**
Campbell reformula onde começa o trabalho de design em produtos de IA. A interface é a última camada visível — mas nas camadas anteriores (contexto injetado, políticas de comportamento, o próprio modelo), as decisões mais impactantes já foram tomadas. O ponto crítico: em sistemas probabilísticos, você não controla cada output diretamente pela interface. Você projeta as condições que moldam a geração. Para um PD Sênior, isso tem duas implicações concretas: primeiro, problemas de experiência frequentemente não têm solução na camada de UI — precisam ser resolvidos mais abaixo. Segundo, o designer que não entende as camadas subjacentes vai sempre tratar sintomas, nunca causas. A metáfora "multilíngue" é precisa: não exige que o designer vire engenheiro — exige que entenda o suficiente de cada camada para diagnosticar e intervir.

**Vale aprofundar?**
→ Sim — artigo que expande o escopo do que "design de IA" exige na prática. Para consultores, é o tipo de framework que ajuda a estruturar conversas técnicas com engenheiros sem precisar ser um deles.

---

### 3. The Four Design Jobs AI Created (So Far)
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/design-jobs-ai-created/ | **Tema:** IA no Design / Product Design

**A tese central:**
"Design de IA" é um único label que agora descreve pelo menos quatro trabalhos completamente distintos: gerar variações de componentes para design systems; projetar interfaces de chat; estruturar dados para que agentes possam processá-los; e definir o comportamento de um LLM.

**Por que isso importa (ou não):**
O diagnóstico do artigo é preciso e com implicações práticas imediatas: quando alguém diz "precisamos de uma estratégia de AI design," cada pessoa na sala imagina algo completamente diferente — e o projeto fracassa seis meses depois porque ninguém estava construindo a mesma coisa. As quatro formas identificadas não são variações do mesmo trabalho: exigem competências, processos e estruturas de time distintos. Um designer que sabe estruturar contexto para agentes não é o mesmo que sabe projetar uma interface conversacional ou definir políticas de comportamento de LLM. Para consultores, este artigo é uma ferramenta de diagnóstico antes de qualquer recomendação: qual dos quatro trabalhos o cliente precisa fazer? Com frequência, eles não sabem.

**Vale aprofundar?**
→ Sim — clareza operacional de alto valor em briefings e definição de escopo com clientes que "querem fazer algo com IA" sem saber o quê.

---

### 4. How To Make Your Design System AI-Ready
**Fonte:** Smashing Magazine | **Link:** https://www.smashingmagazine.com/2026/06/how-make-design-system-ai-ready/ | **Tema:** Tech + Produto / Product Design

**A tese central:**
Protótipos gerados por IA entregam resultados inconsistentes não porque a IA é ruim, mas porque design systems acumulam inconsistências invisíveis — decisões não documentadas, valores hardcoded, dependência de contexto implícito. A solução são "spec files": arquivos Markdown estruturados com regras explícitas que a IA lê e reutiliza em cada geração.

**Por que isso importa (ou não):**
Vitaly Friedman (editor-chefe da Smashing) está documentando algo que a maioria dos times ainda não percebeu: o problema de qualidade na geração com IA não é de IA — é de documentation debt. O design system que parecia "bom o suficiente" quando era lido por humanos agora quebra quando lido por máquinas. Os spec files convergem diretamente com o que o NNGroup chama de context architecture: você está estruturando contexto explícito para agentes. A implicação prática é incômoda: times que querem usar IA generativa em seus fluxos de design precisam primeiro auditar e explicitar o que estava implícito no design system. Isso é trabalho que precisa vir antes da integração de IA — não depois.

**Vale aprofundar?**
→ Sim — implementável imediatamente em projetos que usam Figma Make, Claude Code ou cursor para prototipagem. O investimento em spec files tem retorno direto em consistência de output.

---

### 5. "Design rápido que não entrega nada é o próximo problema das empresas"
**Fonte:** Product Guru's 🇧🇷 | **Link:** https://www.productgurus.com.br/p/design-rapido-que-nao-entrega-nada | **Tema:** Product Design

**A tese central:**
AJ (Apparicio Junior), Head of Design do The Times de Londres, argumenta que velocidade de design sem entrega de valor real será o próximo problema sistêmico das organizações — e que grandes empresas usam IA de forma radicalmente diferente do que o discurso de influencers de tech descreve.

**Por que isso importa (ou não):**
A perspectiva de quem dirige design em uma organização de mídia com pressão comercial real é diferente do padrão Silicon Valley que domina a narrativa do campo. O argumento é simples e preciso: IA aumentou a velocidade de produção de artefatos de design, mas não aumentou automaticamente o valor entregue. Times que confundem velocidade de output com velocidade de aprendizado estão criando mais lixo mais rápido. O dado mencionado sobre personas sintéticas com 97% de precisão para research é relevante — e polêmico o suficiente para entrar em conversas de discovery com clientes que estão cortando orçamento de pesquisa com o argumento de que "IA faz o mesmo." Para PDs em consultoria, a perspectiva do The Times é um contraponto útil ao hype: o que conta é o que você aprende e entrega, não o quanto você produz.

**Vale aprofundar?**
→ Sim — perspectiva do mundo real de uma organização relevante. Útil para conversas com clientes que confundem velocidade de produção com valor de design.

---

### 6. The Hidden Why: Behavioral Economics for UX
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/behavioral-economics-for-ux/ | **Tema:** Product Design / UX Research

**A tese central:**
Economia comportamental oferece frameworks para entender por que intenção não vira ação — e aplicá-los ao diagnóstico de UX revela fricções ocultas que análise de usabilidade e analytics tradicionais simplesmente não capturam.

**Por que isso importa (ou não):**
O "intention-action gap" é um dos problemas mais subdiagnosticados em produto: usuários dizem que vão adotar uma feature, não adotam, e o time tira conclusões erradas sobre o que mudar. Economia comportamental (present bias, status quo bias, choice architecture) nomeia as forças que operam no espaço entre intenção e ação — e cada uma sugere intervenções de design diferentes. Para consultores que trabalham com onboarding, conversão ou adoção de produto, este artigo é um upgrade metodológico concreto: acrescenta uma camada de análise entre "o que o usuário diz" e "o que o usuário faz." O ponto mais valioso: o problema frequentemente não é a UI ser confusa — é que a psicologia humana trabalha ativamente contra a ação desejada. Projetar sem entender isso é trabalhar sobre sintomas.

**Vale aprofundar?**
→ Sim — metodologia diretamente aplicável em projetos com gap entre adoção esperada e real. Especialmente útil quando analytics mostram que usuários chegam mas não convertem.

---

### 7. UX Roundup: Empowering Users Again
**Fonte:** Jakob Nielsen on UX (jakobnielsenphd.substack.com) | **Link:** https://jakobnielsenphd.substack.com/p/ux-roundup-20260608 | **Tema:** IA no Design

**A tese central:**
IA reacende a promessa original da computação pessoal — ampliar a agência humana — em contraste com o modelo dominante de apps projetados para maximizar engajamento e reduzir a autonomia do usuário.

**Por que isso importa (ou não):**
Nielsen está recolocando em pauta uma tensão que o campo nunca resolveu: tecnologia como ferramenta de amplificação humana versus tecnologia como mecanismo de captura de atenção. O que é novo em 2026 é o contexto: o mesmo conjunto de ferramentas de IA pode ser usado para devolver controle ao usuário (agentes que executam o que o usuário quer) ou para erodí-lo ainda mais (agentes que influenciam o que o usuário quer, via marketese e design de impulso). O roundup toca em marketese e impulse buying — sinalizando que padrões manipuladores continuam presentes, agora potencialmente amplificados por IA. Para PDs, a pergunta prática que este roundup levanta é operacional: seu produto usa IA para amplificar a intenção do usuário, ou para desviá-la?

**Vale aprofundar?**
→ Depende — é um roundup com vários temas; o ângulo de empoderamento é o mais relevante e vale extrair. Leitura rápida suficiente para capturar o argumento central.

---

### 8. Designing for AI means designing like it's 1999
**Fonte:** UX Collective | **Link:** https://uxdesign.cc/designing-for-ai-means-designing-like-its-1999-da9c53d24644 | **Tema:** IA no Design / Product Design

**A tese central:**
O momento atual do design de IA é análogo à web de 1999 — sem convenções consolidadas, sem melhores práticas estabelecidas — e quem experimentar sem esperar por um guia definitivo está definindo os padrões que o campo vai adotar.

**Por que isso importa (ou não):**
Patrick Neeman (autor de uxGPT) usa a analogia com 1999 para reverter a paralisia que muitos designers sentem diante da ausência de "best practices" em AI UX: a falta de convenções não é uma limitação — é uma janela. Em 1999, quem experimentou criou os padrões. Em 2026, quem está iterando em design de IA está fazendo o mesmo. O argumento é útil em contextos de consultoria quando um cliente pergunta "qual é o padrão da indústria para X em IA?" — a resposta honesta é que ainda não existe, e quem decidir primeiro está construindo o precedente. A limitação real do artigo: permanece no nível da mentalidade e não entrega frameworks acionáveis para quem precisa tomar decisões em sprints curtos.

**Vale aprofundar?**
→ Depende — boa leitura para calibrar postura estratégica diante da incerteza do campo. Não serve para planning de sprint. Uma leitura é suficiente.

---

### 9. The Benefits Of Cognitive Inclusion In UX Research
**Fonte:** Smashing Magazine | **Link:** https://www.smashingmagazine.com/2026/06/benefits-cognitive-inclusion-ux-research/ | **Tema:** Product Design / UX Research

**A tese central:**
Incluir participantes com deficiências cognitivas em UX research não é apenas ética — é metodologia superior: os problemas que esses participantes revelam são os mesmos que afetam todos os usuários em condições de alta carga cognitiva, só mais visíveis e diagnosticáveis.

**Por que isso importa (ou não):**
O estudo rodou 30 entrevistas (10 por site, com divisão equilibrada de perfis) e confirmou empiricamente o que a comunidade de acessibilidade já defendia: deficiência cognitiva é um amplificador de problemas de UX, não um caso especial. O que confunde um usuário com dificuldade de atenção ou leitura provavelmente confunde qualquer usuário em multitarefa, sob estresse ou em mobile com baixa atenção. Para consultores com orçamento limitado de research, este é um argumento de eficiência: incluir diversidade cognitiva no recrutamento aumenta a taxa de descoberta de problemas críticos por sessão. Não como obrigação — como método mais inteligente de encontrar o que importa. O artigo inverte o enquadramento: não é "fazer pesquisa para inclusão," é "fazer pesquisa melhor incluindo."

**Vale aprofundar?**
→ Sim — argumento metodológico sólido para expandir critérios de recrutamento em pesquisas. Especialmente útil quando o orçamento de research é apertado e cada sessão precisa render mais.

---

## 🔍 Deep Dive: O campo do design de IA está sendo reescrito — e ainda não decidiu o que é

*Fontes cruzadas: NNGroup (Context Architecture), Shape of AI / Emily Campbell (Layers of AiUX), NNGroup (Four Design Jobs AI Created), UX Collective / Patrick Neeman (Designing like it's 1999), Jakob Nielsen (UX Roundup: Empowering Users Again)*

---

### O que as fontes dizem juntas

Cinco publicações independentes, publicadas na mesma semana, convergem para o mesmo diagnóstico sem se citar: o campo do design de IA não tem definição consolidada do que é, do que exige ou de quem deveria fazer. O que existe é um conjunto de trabalhos completamente diferentes agrupados sob o mesmo label — com consequências reais para projetos, times e carreiras.

O NNGroup nomeia quatro tipos de trabalho que chamamos de "design de IA" mas que são disciplinas distintas. Emily Campbell identifica as camadas do sistema onde a experiência é formada — e mostra que a interface é a última delas, não o lugar onde o design de IA acontece de verdade. O mesmo NNGroup adiciona "context architecture" como nova competência que ainda não tem nome nas job descriptions. Patrick Neeman diz que não há melhores práticas porque estamos em 1999 — a fase de invenção de convenções. E Jakob Nielsen lembra que o propósito da coisa toda ainda está em disputa: ampliar a agência humana ou capturá-la para fins comerciais?

O resultado é uma disciplina que se fragmenta enquanto tenta se consolidar.

---

### O que o campo está descobrindo além dos artigos

O mercado de trabalho está sentindo essa fragmentação antes de ter vocabulário para ela: job descriptions de "AI Designer" incluem requisitos contraditórios — de prompt engineering a conversation design, de responsible AI a data labeling. Times de produto estão criando funções como "AI Experience Designer," "AI Design Systems Lead" e "LLM Interaction Designer" sem alinhamento sobre o que cada uma faz ou como se relacionam.

Ao mesmo tempo, o conceito de "context engineering" está migrando do vocabulário de engenharia para o de produto. O Gartner projetou que aparecerá em 80% das ferramentas de IA até 2028. Isso significa que designers precisarão entender arquitetura de contexto para participar dessas decisões — ou perderão influência sobre a experiência antes de ela chegar à interface. O designer que só sabe intervir na camada de UI está chegando depois que as decisões mais impactantes já foram tomadas.

---

### As tensões que ninguém resolve

**Tensão 1: Especialização vs. responsabilidade expandida**
O NNGroup está dizendo que "design de IA" são quatro trabalhos que exigem especialistas distintos. Emily Campbell está dizendo que um único designer precisa ser "multilíngue" em todas as camadas do sistema. As duas posições são verdadeiras em contextos diferentes — e incompatíveis quando você é um único PD Sênior em consultoria que precisa cobrir múltiplos layers sem ser expert em nenhum. Nenhum dos artigos resolve como navegar isso na prática de uma consultoria de produto.

**Tensão 2: Padronização prematura vs. paralisia por falta de convenções**
Patrick Neeman celebra a ausência de convenções como janela de oportunidade. O NNGroup está ativamente criando frameworks e vocabulário. O risco de padronizar cedo é cristalizar soluções para problemas ainda incompreendidos — o que aconteceu com padrões de apps sociais que acabaram otimizando para engajamento em vez de valor. O risco de padronizar tarde é paralisar o campo enquanto a tecnologia avança. Ninguém está resolvendo o timing correto entre os dois.

---

### Minha posição

O problema não é a falta de frameworks — é que o campo está tentando consolidar teoria enquanto a tecnologia muda as premissas a cada ciclo. Context architecture hoje; outro conceito em três meses. A pergunta mais honesta para um PD Sênior não é "qual framework adotar," mas "quais princípios permanecem estáveis enquanto os detalhes mudam?"

Dois princípios que sobrevivem à turbulência a partir dos artigos desta semana: (1) Quanto mais camadas de um sistema de IA você entende, mais influência você tem sobre a experiência final — independentemente de qual delas se torna o padrão dominante. (2) A qualidade do contexto que você estrutura para um sistema de IA é diretamente proporcional à qualidade da experiência que ele entrega — seja chamado de prompt, context engineering ou context architecture.

O resto está sendo escrito agora. Quem está escrevendo tem vantagem sobre quem está esperando o campo se consolidar.

---

### Perguntas para o Leonardo

1. **Nos seus projetos com IA, você está operando em qual das quatro camadas identificadas pelo NNGroup?** Interface de chat? Estruturação de dados para agentes? Definição de comportamento de LLM? Design system com variações geradas por IA? A resposta muda completamente o que você precisa aprender — e o diferencial que você pode oferecer como consultor.

2. **Quando um cliente pede "estratégia de AI design," você começa com uma conversa de alinhamento sobre qual dos quatro trabalhos ele precisa?** Se não, existe uma boa chance de você e o cliente estarem imaginando coisas diferentes ao mesmo tempo — e o projeto vai fracassar não por execução, mas por premissa.

3. **Você tem documentado o "conhecimento implícito" dos design systems dos seus clientes de forma legível por máquina?** Os spec files da Smashing e o context architecture da NNGroup apontam para o mesmo lugar: o que não está explícito não existe para agentes de IA. Isso é um novo critério de qualidade de documentação que 95% dos times ainda não aplica — e que um consultor externo tem autoridade especial para introduzir.
