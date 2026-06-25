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
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/design-jobs-ai-created/ | **Tema:** IA no Design / Product Design

**A tese central:**
O campo de "AI design" se bifurcou silenciosamente em 4 tipos de trabalho completamente distintos — e o mercado ainda trata todos como a mesma coisa, gerando confusão de expectativas e desalinhamento organizacional.

**Por que isso importa (ou não):**
Os 4 tipos identificados pelo NNGroup: (1) usar IA para gerar variações de componentes de design system; (2) projetar interface conversacional; (3) estruturar dados para que agentes de IA os interpretem; (4) definir o comportamento de um LLM. Cada um opera em estruturas organizacionais diferentes, exige competências diferentes e tem definições completamente diferentes de "bom resultado". O ponto mais crítico do artigo: alguns desses trabalhos ainda são tratados como território de engenharia — mas envolvem decisões de design fundamentais. Se você está em um projeto de IA sem clareza sobre qual dos 4 tipos está em jogo, a chance de retrabalho é alta.

**Vale aprofundar?**
→ Sim — este artigo dá vocabulário imediato para alinhar expectativas com clientes e times antes de iniciar qualquer projeto com AI design.

---

### 2. Context Architecture
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/context-architecture/ | **Tema:** Tech + Produto / IA no Design

**A tese central:**
A próxima evolução após prompt engineering e context engineering é a arquitetura de contexto — aplicar os princípios fundacionais de arquitetura da informação aos sistemas de IA, definindo estrutura, significado e comportamento ao invés de apenas pipelines técnicos.

**Por que isso importa (ou não):**
O raciocínio do NNGroup é elegante: por milênios, humanos organizaram informação para que outras pessoas pudessem entender, navegar e usar. LLMs precisam dos mesmos fundamentos — taxonomias, sistemas de rotulagem, estruturas que reduzam ambiguidade. Context engineering (cunhado por Tobi Lutke) foca em componentes técnicos: instruções, memória, ferramentas, estado. Context architecture foca no que arquitetos de informação fazem: como entidades se relacionam, como a estrutura reflete o modelo mental do usuário, como tornar a informação significativa. Esta é uma expansão direta de competências que designers e IAs já têm — e está sendo colonizada por engenheiros porque designers ainda não reivindicaram o território.

**Vale aprofundar?**
→ Sim — provavelmente o artigo mais estratégico da semana. Se IAs (arquitetura de informação) é competência de designer, então context architecture é design. Isso muda o argumento de valor do PD em projetos de IA.

---

### 3. The Core Skill of Design in the AI Era: Critique
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/ai-era-critique/ | **Tema:** Product Design / IA no Design

**A tese central:**
Na era de sistemas de IA, a tarefa central do designer deixou de ser especificar comportamentos exatos e passou a ser definir critérios de avaliação do que é "bom" — e comunicar isso através de critique rigorosa baseada em pesquisa de usuários.

**Por que isso importa (ou não):**
O shift é concreto: antes, o designer especificava "o botão deve ser azul, 44px, com texto X". Agora, o designer precisa articular "uma boa resposta do agente é aquela que reduz ansiedade do usuário sem criar dependência" — e criar mecanismos para engenharia e data science avaliarem se o comportamento do modelo adere a isso. Critique bem feita requer entendimento profundo de usuários, observação de comportamentos reais e padrões de frustração. Isso é exatamente onde o designer tem vantagem sobre engenheiros. O artigo transforma "critique" de habilidade social para competência técnica central da prática. A crítica aqui: o artigo não explica como escalar isso em times grandes, onde cada designer teria que definir centenas de critérios.

**Vale aprofundar?**
→ Sim — muda como estruturar entregas de design em projetos de IA. Em vez de especificações de UI, você entrega critérios de avaliação. Isso é um argumento de scope e pricing diferente.

---

### 4. Vibe Architects: Agentic Vibe Coders
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/vibe-architects/ | **Tema:** IA no Design / Tech + Produto

**A tese central:**
Não-desenvolvedores estão construindo sistemas agênticos complexos para equipes inteiras via vibe coding — projetando como informação flui entre agentes, como trabalho é orquestrado — sem entender o que está acontecendo por baixo, criando riscos sistêmicos invisíveis.

**Por que isso importa (ou não):**
A NNGroup foi a campo e estudou esse comportamento com usuários reais. O dado mais perturbador: conforme os "vibe architects" constroem sistemas mais complexos, a opacidade não diminui — ela se aprofunda. Eles conseguem fazer o sistema funcionar sem entender por que funciona. Em contextos corporativos, onde PMs, ops e analistas estão montando workflows agênticos que afetam times inteiros, o risco não é só técnico — é organizacional. Quando algo quebra, ninguém sabe onde ou por quê. Para um PD Sênior, isso é tanto oportunidade (você pode ser quem traz rigor a esse processo) quanto ameaça (clientes podem achar que não precisam de designer porque "qualquer um pode vibe code uma solução").

**Vale aprofundar?**
→ Sim — estudo empírico com achados que ainda não chegaram ao senso comum do mercado. Vai aparecer em conversas de cliente nos próximos meses.

---

### 5. AI Evals & Discovery: A New Continuous Discovery Habit
**Fonte:** Product Talk / Teresa Torres | **Link:** https://www.producttalk.org/ai-evals-discovery-all-things-product-podcast-with-teresa-torres-petra-wille/ | **Tema:** Product Design / IA no Design

**A tese central:**
AI evals são o novo hábito obrigatório de continuous discovery — "Se eu tivesse que reescrever meu livro hoje, adicionaria um capítulo sobre AI evals" — e times que aceitam 80% de qualidade em outputs de IA estão falhando se IA é o diferencial do produto.

**Por que isso importa (ou não):**
Teresa Torres é a autora de *Continuous Discovery Habits*, o livro mais usado para estruturar discovery em times de produto. Quando ela diz que adicionaria um capítulo inteiro sobre um novo hábito, isso é sinal de que a prática está evoluindo estruturalmente. A distinção que ela faz é precisa: construir *com* IA não é apenas uma nova feature — é uma mudança fundamental em como você arquiteta, sintetiza e define qualidade. Tipos de evals discutidos: golden datasets, dados sintéticos, análise de erros, verificações via código, LLM-as-judge. A parte mais provocadora: "good enough" é fracasso quando IA é o diferencial. Isso coloca um patamar de qualidade mais alto do que a maioria dos times está praticando.

**Vale aprofundar?**
→ Sim — se você trabalha em produtos com IA, evals se tornam uma prática de design tanto quanto de engenharia. Entender os tipos e quando usar cada um é competência emergente.

---

### 6. Design Systems and AI: Why MCP Servers Are The Unlock
**Fonte:** Figma Blog | **Link:** https://www.figma.com/blog/design-systems-ai-mcp/ | **Tema:** Tech + Produto / IA no Design

**A tese central:**
O que impede agentes de IA de gerar código de qualidade não é falta de inteligência — é falta de contexto de design system. MCP servers resolvem isso criando um flywheel: IA fortalece o design system, que alimenta melhor geração de código por IA.

**Por que isso importa (ou não):**
O argumento da Figma é que os ingredientes de um bom design system — comunicação clara, documentação extensiva, padrões e linguagens compartilhadas — são exatamente o que IA precisa para produzir output correto. O MCP server da Figma pode escanear o codebase e gerar automaticamente um arquivo de regras com token definitions, component libraries, style hierarchies e naming conventions. O que muda para designers: design systems param de ser "biblioteca de componentes" e se tornam "coeficiente de produtividade da IA". Times com design systems bem documentados têm agentes mais capazes. Times sem design systems sólidos têm agentes que geram inconsistências em escala. Para consultores, isso é um argumento de ROI concreto para investimento em design system.

**Vale aprofundar?**
→ Sim — especialmente se você está orientando clientes sobre estrutura de design ou implantando Figma com MCP. É o caso de negócio mais atual para design systems.

---

### 7. Access Is Not Mastery
**Fonte:** UX Collective Newsletter / Fabricio Teixeira | **Link:** https://newsletter.uxdesign.cc/p/access-is-not-mastery | **Tema:** Product Design

**A tese central:**
PMs, vendedores e analistas agora constroem protótipos funcionais com IA que parecem certos e até chegam à produção — mas acesso a ferramentas não é maestria em design, porque o que se perde não está na superfície.

**Por que isso importa (ou não):**
Fabricio Teixeira (fundador da UX Collective) aponta algo que a maioria dos artigos sobre "democratização do design" omite: os problemas criados por não-designers usando IA para design não são óbvios na hora da entrega. Interações ligeiramente incorretas, componentes que não se encaixam em padrões estabelecidos, fluxos que funcionam para o caso de uso do momento mas falham em edge cases. O que designers sêniors têm e ferramentas de IA não conseguem transferir: o julgamento sobre quais problemas valem ser resolvidos, quais tradeoffs importam, o que é qualidade — construído em anos de experiência com o que não funcionou. Não é que não-designers não consigam criar valor com IA; é que o teto de qualidade é diferente, e esse teto vai aparecer no momento errado.

**Vale aprofundar?**
→ Sim — leitura curta e argumentativamente forte. Boa para calibrar conversas com clientes que acham que "qualquer pessoa com Claude pode fazer o que designer faz".

---

### 8. 7 Things That Vibe Design Can't Replicate
**Fonte:** UX Collective / Arin Bhowmick (EVP e CDO, SAP) | **Link:** https://uxdesign.cc/7-things-that-vibe-design-cant-replicate-014e3089f86e | **Tema:** Product Design / IA no Design

**A tese central:**
Vibe design tem seus limites estruturais — e o mais crítico é que um modelo de IA não consegue representar o usuário com workflow não-padrão que não está em seus dados de treino.

**Por que isso importa (ou não):**
Arin Bhowmick é CDO da SAP, uma das maiores empresas de software enterprise do mundo. Quando ele escreve sobre os limites do vibe design, está falando de contexto enterprise real, não de teoria. Os 7 limites que ele levanta incluem: pesquisa com usuários reais (modelo de IA não faz isso), interpretação de nuance qualitativa, e o problema mais insidioso — o usuário com workflow atípico simplesmente não existe no training data do modelo. Isso significa que vibe design não só falha em edge cases — ele falha especificamente nos usuários mais vulneráveis e nos workflows mais críticos (os raros). Para consultores em enterprise, onde os edge cases são frequentemente o core use case do cliente, esse argumento é imediato.

**Vale aprofundar?**
→ Sim — o argumento do "usuário fora do training data" é particularmente forte em contextos enterprise e saúde. Use como ancoragem em conversas sobre valor de UX research.

---

### 9. A2UI Under the Hood: Designing for the New Era of Radically Adaptive UI
**Fonte:** UX Collective / Christine Vallaure | **Link:** https://uxdesign.cc/a2ui-under-the-hood-designing-for-the-new-era-of-radically-adaptive-ui-cebbf5f32fbe | **Tema:** Tech + Produto / IA no Design

**A tese central:**
A2UI é o protocolo emergente para interfaces geradas por agentes — e a decisão do designer passa a ser curar o catálogo de componentes, funções e estilos que o agente pode usar, não mais especificar o layout de cada tela.

**Por que isso importa (ou não):**
A2UI é um padrão aberto e conjunto de bibliotecas que permite que agentes "falem UI" — enviam JSON declarativo descrevendo a intenção da interface, e a aplicação renderiza com seus próprios componentes nativos. O que muda para designers: em vez de projetar telas, você define o que é possível construir. O catálogo (componentes permitidos, funções acessíveis, estilos e temas) é a entrega. A autora é honesta sobre onde isso está: "ainda vive em cantos de desenvolvedores, escrito sobre em código". Mas a ideia muda o trabalho de design antes de o mercado perceber — designers que não curem esse catálogo serão excluídos da arquitetura que governa o que o agente pode construir. Artigo mais técnico que os demais, mas a tese de negócio é clara.

**Vale aprofundar?**
→ Depende — leitura essencial se você trabalha em produtos com interfaces conversacionais ou agentes. Desnecessário se o foco atual é produto mais tradicional.

---

### 10. Frontier UX Research Circa May 2026
**Fonte:** General Purpose / Jess Holbrook (Head of UX Research, Microsoft AI) | **Link:** https://genpurpose.substack.com/p/frontier-ux-research-circa-may-2026 | **Tema:** Product Design / IA no Design

🆕 **Nova fonte descoberta** — General Purpose (genpurpose.substack.com), newsletter de Jess Holbrook, Head of UX Research na Microsoft AI. Baseada em pesquisa profunda e conversas com líderes de UX research em grandes empresas.

**A tese central:**
69% dos UX researchers usam IA em projetos, 88% identificam análise assistida por IA como a tendência #1 — mas a maioria está "parafusando ferramentas de IA no processo existente" em vez de redesenhar como research funciona, e isso vai ficar cada vez mais visível.

**Por que isso importa (ou não):**
Jess Holbrook faz research para Microsoft AI e fala de perspectiva de quem vê o que os times mais avançados fazem. O dado de 60-80% de redução no tempo de análise qualitativa é o mais chamativo — mas o insight mais valioso é a distinção entre adotar IA de forma aditiva (mais rápido no que já fazia) versus redesenhar o processo de research em torno de IA (fazer coisas que não eram possíveis antes). A maioria dos times está na primeira categoria. O paralelo com o que Jakob Nielsen disse em maio (90% mais receita vem de redesenho de processo, não de aceleração pontual) é direto: a mesma dinâmica se aplica a UX research.

**Vale aprofundar?**
→ Sim — perspectiva de quem vê o que os times de fronteira fazem. Útil para benchmarking e para propor transformações de research em clientes que estão apenas "usando IA para resumir entrevistas".

---

## 🔍 Deep Dive: Design System como Infraestrutura para IA

*Fontes cruzadas: NNGroup (Context Architecture), Figma Blog (Design Systems + MCP Servers), UX Collective (A2UI — Christine Vallaure)*

---

### O que as fontes dizem juntas

Três organizações completamente independentes — NNGroup (pesquisa e treinamento de UX), Figma (tooling de design), e UX Collective (publicação independente) — chegaram em junho de 2026 à mesma conclusão por caminhos diferentes:

**Design systems e arquitetura de informação são a camada fundacional que determina o que IA pode ou não fazer bem.**

A NNGroup chega por via conceitual: LLMs precisam dos mesmos fundamentos que humanos para entender informação — taxonomias, metadados, relações entre entidades, estruturas que reduzam ambiguidade. Isso é information architecture aplicada a contexto de IA. A Figma chega por via técnica: o que impede agentes de gerarem código de qualidade é ausência de contexto de design system, e MCP servers resolvem criando um canal direto entre design system e agente. A UX Collective chega por via protocolar: A2UI define que a interface gerada por agentes é construída a partir de um catálogo de componentes curado pelo designer — sem esse catálogo, o agente gera do zero, sem consistência.

As três fontes convergem: **o designer que estrutura bem o design system está, na prática, programando o que a IA consegue fazer**.

---

### O que o campo está descobrindo além dos artigos

Buscas adicionais revelam que o movimento vai além de tools e protocolos. O padrão emergente é o que a Figma chama de "efeito flywheel": IA fortalece o design system (detecta inconsistências, sugere melhorias, sincroniza tokens), que por sua vez alimenta melhor geração de código por IA, que reduz inconsistências no produto, que fortalece o design system. Times que ativam esse ciclo têm vantagem composta — cada mês que passa, o gap entre eles e times sem design system bem documentado cresce.

O lado sombrio: isso também significa que debt em design system se amplifica. Um sistema com documentação ruim, componentes inconsistentes ou tokens mal estruturados passa esses problemas para o agente — que os reproduz em escala e velocidade. O artigo de Arin Bhowmick sobre "design debt as dangerous as technical debt" (março 2026) antecipou exatamente isso.

---

### As tensões que ninguém resolve

**Tensão 1: Quem cuida do design system em contexto de IA?**
A Figma coloca o designer como responsável pelo catálogo de componentes que o agente usa. O NNGroup coloca o information architect como responsável pela context architecture. A Christine Vallaure (A2UI) fala em curador do catálogo. Na prática, em times de produto reais, essas três funções raramente existem como papéis separados — e nenhum dos artigos endereça como um time pequeno de consultoria implementa isso. O design system como infraestrutura para IA exige manutenção contínua que nenhuma das fontes quantifica em horas de trabalho ou headcount.

**Tensão 2: Especificidade versus generalidade do catálogo**
A2UI e context architecture pressupõem que o designer sabe quais componentes e contextos o agente vai precisar — e os curou com antecedência. Mas a promessa central de sistemas agênticos é que eles lidam com casos não antecipados. Quanto mais restrito o catálogo, mais consistente mas menos poderoso o agente. Quanto mais aberto, mais poderoso mas menos controlado. Nenhuma das três fontes tem resposta para onde essa linha deve ser traçada — e essa é possivelmente a decisão de design mais consequente em sistemas de IA conversacional.

---

### Minha posição

O campo está nomeando algo importante mas ainda não calculou o custo de implementação real. "Design system como infraestrutura para IA" é verdadeiro — mas implica que design systems precisam ser mantidos com rigor de engenharia, o que a maioria dos times nunca fez. 

A mudança mais consequente não está nas ferramentas (MCP, A2UI, context architecture são mecanismos). Está na mudança de mentalidade: design system deixa de ser "referência para o time" e passa a ser "instrução para o agente". Uma documentação vaga que humanos interpretam com bom senso se torna uma instrução ambígua que o agente executa mal. Isso eleva o padrão de qualidade da documentação de design para um patamar que poucos times estão preparados para sustentar.

Para consultores, isso é uma oportunidade de posicionamento clara: não vender "design system" como biblioteca de componentes, mas como infraestrutura operacional para IA — com critérios de qualidade mais altos e ROI demonstrável.

---

### Perguntas para o Leonardo

1. **Nos clientes onde você trabalha hoje, o design system (se existe) foi construído como "referência para designers" ou como "instrução operacional"?** A diferença é no nível de precisão da documentação e na estrutura de metadados. Se for apenas referência, ele provavelmente não está pronto para servir como contexto para agentes de IA.

2. **Você já usou ou considerou usar o MCP server da Figma em algum projeto?** Esse é o ponto de entrada mais baixo para o flywheel que a Figma descreve. Se o cliente tem Figma e agentes de código rodando, conectar os dois via MCP pode ser um quick win demonstrável.

3. **Quando você pensa em design system como entregável de consultoria, como você precifica a manutenção continuada?** Se design system é infraestrutura para IA, ele precisa de manutenção ativa — não é um projeto com entrega final. Isso muda o modelo de engajamento de projeto para retainer, e o argumento de valor para o cliente é diferente.
