---
tags:
  - pd-research
  - product-design
  - curadoria
data: 2026-06-12
---

# PD Research — 12 de junho de 2026

## Artigos encontrados

---

### 1. The Four Design Jobs AI Created (So Far)
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/design-jobs-ai-created/ | **Tema:** IA no Design

**A tese central:**
"AI design" virou um guarda-chuva que abriga 4 tipos de trabalho completamente distintos — e times que não separam esses 4 tipos estão tendo conversas improdutivas e estratégias inconsistentes.

**Por que isso importa (ou não):**
Os 4 tipos são: (1) usar IA para gerar variações de componentes em design system, (2) projetar uma interface de chat, (3) estruturar dados para que um agente de IA consiga interpretá-los, (4) definir o comportamento de um LLM. Quando alguém diz "precisamos definir nossa estratégia de AI design", cada pessoa na sala imagina algo diferente — e o NNGroup está nomeando isso com precisão cirúrgica. Para PDs em consultoria, esse é o framework de diagnóstico para a primeira conversa com qualquer cliente que quer "fazer design com IA". Publicado em 5 de junho.

**Vale aprofundar?**
→ Sim — taxonomia prática e imediata. Use como pergunta de abertura em qualquer conversa sobre estratégia de AI design.

---

### 2. How To Make Your Design System AI-Ready
**Fonte:** Smashing Magazine | **Link:** https://www.smashingmagazine.com/2026/06/how-make-design-system-ai-ready/ | **Tema:** Tech + Produto

**A tese central:**
Design systems sem "spec files" estruturados, camada de tokens sólida e rotina de sincronização com IA vão degradar silenciosamente — porque LLMs inventam valores quando não têm um conjunto fechado para consultar, e o drift se acumula a cada iteração.

**Por que isso importa (ou não):**
O problema é concreto e documentado: ferramentas como Figma Make e Claude Code são probabilísticas — sem restrições claras, cada output é levemente diferente, e ao longo de dezenas de iterações o design system erode por dentro. A solução proposta (spec files como "fontes de verdade legíveis por IA" que descrevem regras, não só listam componentes) é aplicável imediatamente. Para consultores que orientam clientes sobre design systems, este é o artigo de referência para 2026. Publicado em 3 de junho — muito fresco.

**Vale aprofundar?**
→ Sim — alto valor prático. Qualquer cliente que usa AI tools para design sem esta estrutura está acumulando dívida de design invisível.

---

### 3. Design Changing from Artifact-Production to Intent-Shaping
**Fonte:** Jakob Nielsen on UX (jakobnielsenphd.substack.com) | **Link:** https://jakobnielsenphd.substack.com/p/artifact-to-intent | **Tema:** IA no Design / Product Design

**A tese central:**
A contribuição mais valiosa do designer deixou de ser a produção de UI e passou a ser o design de intenção: definir o que significa "bom", codificar julgamento em sistemas vivos, estabelecer limites para comportamento agentico e preservar propósito humano quando o software começa a agir em vez de esperar.

**Por que isso importa (ou não):**
Nielsen nomeia um shift estrutural que vai além de "designers usam IA para fazer mais telas": se agentes produzem UI autonomamente, o designer que ainda se define por outputs visuais está no lugar errado. A frase mais densa é "codificar julgamento em sistemas vivos" — uma descrição nova de uma responsabilidade antiga (processo de design) que agora tem consequências sistêmicas e é difícil de reverter. Publicado em 21 de maio, dentro da janela dos 30 dias.

**Vale aprofundar?**
→ Sim — artigo de posicionamento. Boa referência para argumentar com clientes por que design sênior importa em projetos de IA.

---

### 4. My Team of Agents: How I Get Claude to Do Tasks While I'm Away from the Computer
**Fonte:** Product Talk (producttalk.org) | **Link:** https://www.producttalk.org/my-team-of-agents/ | **Tema:** Tech + Produto / IA no Design

**A tese central:**
Teresa Torres — a autora de "Continuous Discovery Habits" e maior referência em product discovery — passou 60% do tempo construindo agentes de IA com Claude Code; hoje eles fazem tarefas de PM/PD para ela enquanto dorme: resumem entrevistas, preparam reuniões, geram relatórios de sessão.

**Por que isso importa (ou não):**
O que torna este artigo especial não é a tecnologia — é quem está fazendo isso. Torres é a pessoa que mais rigorosamente defende o valor do trabalho humano em discovery. Quando ela começa a delegar tarefas de discovery para agentes, isso não é hype: é evidência de que a fronteira entre "trabalho de humano" e "trabalho de agente" está se movendo mais rápido do que o campo esperava. Para PDs em consultoria, isso é tanto uma ameaça (o que você faz que um agente poderia fazer?) quanto uma oportunidade direta (como multiplicar capacidade de discovery sem contratar mais pessoas). Publicado em 20 de maio.

**Vale aprofundar?**
→ Sim — philosophically important AND immediately practical. Torres também publicou uma série de "Claude Code Recipes" no Product Talk que merece leitura em sequência.

---

### 5. Behind the Scenes: Building AI-Generated Opportunity Solution Trees
**Fonte:** Product Talk (producttalk.org) | **Link:** https://www.producttalk.org/behind-the-scenes-ai-osts/ | **Tema:** IA no Design / Product Design

**A tese central:**
Torres construiu dois serviços com IA para Vistaly — geração automática de "interview snapshots" e de Opportunity Solution Trees a partir de entrevistas — comprimindo de horas para minutos um dos processos mais trabalhosos do continuous discovery.

**Por que isso importa (ou não):**
O OST é um dos artefatos mais densos do discovery: exige síntese de entrevistas, mapeamento de oportunidades e estruturação hierárquica. Se IA consegue gerar isso a partir de transcrições, o volume de discovery que um único PD processa aumenta radicalmente. A ressalva da própria Torres é o dado mais honesto do artigo: ela avisa que IA pode criar uma ilusão de rigor — um OST bonito não prova que a pesquisa foi feita adequadamente. O artefato não substitui o julgamento. Publicado em 13 de maio.

**Vale aprofundar?**
→ Sim — leitura técnica e estratégica. Conecta diretamente a ferramenta central do continuous discovery com IA generativa.

---

### 6. 7 Things That Vibe Design Can't Replicate
**Fonte:** UX Collective (uxdesign.cc) | **Link:** https://uxdesign.cc/7-things-that-vibe-design-cant-replicate-014e3089f86e | **Tema:** Product Design / IA no Design

**A tese central:**
Vibe design (geração de UI por prompts, como Google Stitch) tem um usuário genérico embutido no modelo de treinamento — não o seu usuário específico — e isso cria um teto estrutural que nenhuma melhoria de modelo vai resolver.

**Por que isso importa (ou não):**
Arin Bhowmick é Chief Design Officer na SAP — não é um designer resistindo à mudança, é alguém que usa IA extensivamente e ainda assim identifica os limites com precisão. A frase mais útil: "AI makes weak UX look polished — judgment, taste, and accountability are the responsibility of the designer." Os 7 itens incluem entendimento profundo do usuário real, conhecimento tácito não documentado, gosto/julgamento de designer, e responsabilização pelos resultados. Para PDs que precisam articular valor diferenciado, este artigo dá vocabulário preciso. Publicado em maio de 2026.

**Vale aprofundar?**
→ Sim — bom para usar diretamente em conversas com stakeholders que acreditam que IA torna PD sênior dispensável.

---

### 7. The Hidden Why: Behavioral Economics for UX
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/behavioral-economics-for-ux/ | **Tema:** Product Design / UX Research

**A tese central:**
Behavioral economics ajuda designers a investigar por que a intenção falha em se tornar ação — e permite ir além de "o usuário consegue completar a tarefa" para entender o que molda motivação, atenção, confiança e decisão ao longo do fluxo.

**Por que isso importa (ou não):**
Num contexto em que discovery está sendo acelerado por IA, este artigo lembra que o trabalho de UX research mais valioso ainda é o qualitativo-comportamental — entender por que usuários agem como agem, não só o que fazem. Behavioral economics tem décadas de evidência e se encaixa perfeitamente em contextos de consultoria onde os dados são ambíguos e o cliente quer "por quês", não apenas métricas. É o tipo de framework que diferencia um research estratégico de um research operacional. Publicado em 5 de junho.

**Vale aprofundar?**
→ Depende — se você já aplica behavioral economics no trabalho, o artigo consolida frameworks existentes. Se não, é uma introdução com alto retorno como ferramenta de consultoria.

---

### 8. The Design Process Is Dead. Here's What's Replacing It.
**Fonte:** Lenny's Newsletter | **Link:** https://www.lennysnewsletter.com/p/the-design-process-is-dead | **Tema:** Product Design / IA no Design

⚠️ Publicado em 1 de março de 2026 — fora da janela de 30 dias, mas incluído pela excepcionalidade da fonte: Jenny Wen é head of design do Claude (Anthropic).

**A tese central:**
O processo clássico discovery → mock → iterate está mudando de proporção: o que antes era 60-70% mocking e prototipação agora é 30-40%, substituído por "jamming e pairing direto com engenheiros" — porque engenheiros com IA geram protótipos funcionais antes mesmo do designer finalizar o mock.

**Por que isso importa (ou não):**
O dado de proporção é mais concreto do que qualquer outra afirmação sobre "o futuro do design" que apareceu este mês. Vem de dentro da empresa que constrói o principal agente de IA do mundo. Jenny Wen não está especulando — está descrevendo o presente operacional da equipe de design que trabalha nos produtos da Anthropic. Para PDs em consultoria, a pergunta prática é direta: quanto do seu tempo você ainda dedica a mocking quando poderia estar fazendo pairing com engenheiro? A resposta depende do cliente, mas a pergunta precisa ser feita.

**Vale aprofundar?**
→ Sim — episódio de podcast com resumo escrito. A densidade de informação é alta. Comece pelo artigo, depois ouça o episódio se o tema for urgente.

---

## 🔍 Deep Dive: A Redefinição do Trabalho do Designer na Era dos Agentes

*Fontes cruzadas: NNGroup (The Four Design Jobs AI Created), Jakob Nielsen/Substack (Design Changing from Artifact to Intent), Product Talk/Torres (My Team of Agents + AI-Generated OSTs), UX Collective/Bhowmick (7 Things Vibe Design Can't Replicate), Lenny's Newsletter/Wen (The Design Process Is Dead)*

---

### O que as fontes dizem juntas

Seis fontes independentes convergem para o mesmo diagnóstico: o trabalho de design está se bifurcando, e a bifurcação está acontecendo mais rápido do que a maioria dos profissionais percebe.

**Side A — O trabalho que está sendo automatizado:**
- Mocking e prototipação (caiu de 60-70% para 30-40% do processo de design, segundo Jenny Wen)
- Geração de variações de componentes para design systems (Job Type 1 do NNGroup)
- Produção de Opportunity Solution Trees a partir de transcrições de entrevistas (Torres, maio)
- Tarefas recorrentes de discovery: resumir entrevistas, preparar reuniões, gerar relatórios (Torres, maio)

**Side B — O trabalho que está ficando mais valioso:**
- Definir o que significa "bom" e codificar esse julgamento em sistemas (Nielsen)
- Entender o usuário específico que as ferramentas de vibe design não conhecem (Bhowmick)
- "Jamming e pairing direto com engenheiros" para moldar direção de produto em tempo real (Jenny Wen)
- Definir restrições comportamentais para agentes de IA — o que eles podem e não podem fazer (NNGroup Job Type 4)

O padrão é claro: designers estão migrando de produzir artefatos para definir restrições e intenções. O artefato ainda é produzido — cada vez mais por IA, sob o julgamento do designer.

---

### O que o campo está descobrindo além dos artigos

A migração de "fazer" para "decidir" cria uma lacuna de habilidade que a maioria dos cursos de design ainda não endereça. A habilidade mais escassa emergente pode ser chamada de "constraint design" — saber escrever regras precisas para sistemas de IA de forma que produzam outputs consistentemente bons. Isso é diferente de design visual, design de interação ou estratégia de produto. É uma disciplina nova que exige tanto julgamento de design quanto pensamento sistêmico.

Simultaneamente, o volume de artefatos de research está explodindo. OSTs gerados por IA significam que um único PD pode processar dez vezes mais entrevistas — mas a própria Torres avisa: um OST bonito não é evidência de que a pesquisa foi feita rigorosamente. O artefato fica barato; o julgamento que o avalia fica caro.

A busca por novas fontes revelou que o tema "AI-native designer" está gerando subgênero próprio de publicações (Verified Insider, Evangelina Ng's substack), mas ainda sem consistência editorial suficiente para recomendar como fonte regular.

---

### As tensões que ninguém resolve

**Tensão 1: Velocidade de processo vs. profundidade de entendimento**
Jenny Wen diz que o processo de design está mais rápido (menos mocking, mais pairing). Torres está processando mais entrevistas com IA. Mas Bhowmick diz que o que vibe design não consegue replicar é exatamente o entendimento profundo do usuário real — que vem de exposição lenta e cumulativa, não de processamento rápido de transcrições. Se o campo acelera discovery AND production ao mesmo tempo, quando acontece o contato genuíno com o usuário que gera o julgamento insubstituível? Nenhuma fonte responde.

**Tensão 2: O designer como "guardrail upstream" vs. "parceiro de pairing inline"**
Nielsen pede que designers codifiquem julgamento em regras e restrições — guardrails antes do sistema operar. Jenny Wen pede que designers façam "jamming direto com engenheiros" — participação ativa durante a construção. São dois modelos diferentes de onde o valor do designer está: um é upstream (definir antes) e outro é inline (participar durante). Ambos são válidos, exigem habilidades diferentes, e os dois estão se tornando mais críticos ao mesmo tempo. Ninguém está dizendo como fazer os dois simultaneamente sem que um sofra.

---

### Minha posição

O dado mais revelador da semana é a justaposição dos dois artigos da Torres: ela está delegando tarefas de discovery para agentes enquanto, na mesma semana, adverte que artefatos gerados por IA podem criar ilusão de rigor. Isso é uma confissão e um aviso ao mesmo tempo — e vem de quem mais defende o valor do discovery humano.

O campo está descobrindo os limites do que pode ser automatizado pelo próprio processo de tentar automatizar. Este é um sinal importante: o limite não é técnico, é epistêmico. Não é que a IA não consegue gerar um OST — ela consegue. É que um OST gerado por IA não substitui o entendimento que o designer desenvolve ao longo do processo de construção daquele OST.

Para um PD Sênior em consultoria, a implicação mais prática: o que você faz precisa ser categorizado como Side B. Se você está gastando a maior parte do tempo em Side A (mocking, artefatos repetitivos, relatórios de padronização), há uma oportunidade urgente de reposicionamento — ou de automação da sua própria rotina para liberar espaço para o trabalho que só você pode fazer.

O framework mais imediatamente utilizável desta sessão é o dos 4 Design Jobs do NNGroup: quando um cliente pede "AI design", qual dos 4 jobs ele realmente quer? A resposta muda tudo sobre como estruturar o engajamento.

---

### Perguntas para o Leonardo

1. **No seu trabalho atual, qual porcentagem do tempo é Side A (produção de artefatos) vs. Side B (julgamento, restrições, intent-shaping)?** Jenny Wen diz que a proporção de mocking caiu de 60-70% para 30-40% nos melhores times de design do mundo. Onde você está nessa distribuição — e onde deveria estar dado o contexto dos seus clientes?

2. **Quando você entrega recomendações de design para um cliente, você está codificando essas recomendações de um jeito que um agente de IA poderia enforçar?** Nielsen está pedindo que designers transformem julgamento em regras. Se suas recomendações existem só na sua cabeça ou em apresentações PowerPoint, elas não vão sobreviver à sua saída do projeto — e nenhum agente vai conseguir aplicá-las.

3. **A Teresa Torres passou 60% do tempo construindo ferramentas de discovery com IA. Você está usando IA só para acelerar tarefas existentes — ou está construindo sistemas que multiplicam sua capacidade de discovery sem aumentar proporcionalidade o seu tempo?** A diferença entre os dois é exatamente a diferença entre "ganho de 5%" e "redesenho de processo" que Jakob Nielsen documentou na sessão de maio.
