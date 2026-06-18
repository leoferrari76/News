---
tags:
  - pd-research
  - product-design
  - curadoria
data: 2026-06-18
---

# PD Research — 18 de junho de 2026

## Artigos encontrados

---

### 1. The Four Design Jobs AI Created (So Far)
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/design-jobs-ai-created/ | **Tema:** IA no Design

**A tese central:**
"AI design" deixou de ser um único campo e se bifurcou em pelo menos 4 orientações distintas — com habilidades diferentes, estruturas organizacionais diferentes e definições completamente distintas de o que é "fazer bem".

**Por que isso importa (ou não):**
As quatro formas identificadas pelo NNGroup são: (1) usar IA para gerar variações de componentes de design system; (2) projetar interfaces conversacionais; (3) estruturar dados para que agentes de IA possam parsear; (4) definir o comportamento de LLMs. O problema é que o mercado trata todas como "IA design" como se fossem a mesma coisa — e isso causa mal-entendidos em contratações, projetos e avaliações de qualidade. Para um PD Sênior em consultoria, o diagnóstico é imediato: qual dessas quatro orientações o cliente realmente precisa? Confundir as quatro é o erro mais comum em projetos de "adicionar IA ao produto".

**Vale aprofundar?**
→ Sim — leitura essencial para posicionamento. Dá vocabulário para conversar com clientes sobre que tipo de design de IA eles precisam antes de começar a trabalhar.

---

### 2. The Core Skill of Design in the AI Era: Critique
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/ai-era-critique/ | **Tema:** IA no Design

**A tese central:**
Em sistemas de IA probabilísticos, o trabalho central do designer migra de criar para avaliar — e isso exige um loop estruturado de Judge-Evaluate-Iterate onde o designer define critérios explícitos de qualidade antes de gerar qualquer output.

**Por que isso importa (ou não):**
O shift de sistemas determinísticos (mesma entrada → mesma saída) para probabilísticos (mesma entrada → outputs variados) não é apenas técnico — é epistemológico. O NNGroup argumenta que sem critérios explícitos de "o que é bom", o designer que usa IA está no escuro: cada output parece razoável mas nenhum tem base para ser preferido. O loop Judge-Evaluate-Iterate é prático: primeiro defina o critério, depois gere, depois avalie contra o critério, depois itere. O artigo é de 12 de junho — muito fresco. Para quem já usa Claude Design, Figma AI ou similares no dia a dia, isso é o que diferencia uso eficiente de uso aleatório.

**Vale aprofundar?**
→ Sim — muda a prática imediatamente. O critério explícito antes de gerar é um hábito de design que a maioria não tem ainda.

---

### 3. Context Architecture
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/context-architecture/ | **Tema:** IA no Design / Tech + Produto

**A tese central:**
Context architecture é a nova arquitetura de informação da era de IA — e o trabalho do designer migra de "o que dizer ao modelo" para "projetar o ambiente no qual ele pensa e age".

**Por que isso importa (ou não):**
O artigo foi publicado em 12 de junho de 2026 e está alinhado com uma tendência que o mercado de infraestrutura de IA já documentou: context architecture está substituindo RAG como abordagem dominante para sistemas agenticos. O NNGroup está trazendo esse conceito para o vocabulário de design — e o enquadramento é poderoso: um agente raciocina melhor quando o ambiente de informação que o designer criou é bem estruturado. Para PDs em consultoria, isso expande o escopo de trabalho de "projetar telas" para "projetar como o sistema de IA vai entender e responder ao contexto do usuário". É uma forma de justificar trabalho de design mais cedo no processo de desenvolvimento.

**Vale aprofundar?**
→ Sim — é um artigo de definição que vai aparecer em specs e discussões de produto nos próximos 12 meses. Vale estar um passo à frente.

---

### 4. Designing for AI Means Designing Like It's 1999
**Fonte:** UX Collective | **Link:** https://uxdesign.cc/designing-for-ai-means-designing-like-its-1999-da9c53d24644 | **Tema:** IA no Design / Product Design

**A tese central:**
Estamos no momento de 1999 do design para IA — convenções não endureceram, as decisões de design importam mais agora do que vão importar em 3 anos, e designers que entenderem isso (incluindo os custos econômicos reais da IA) têm vantagem estrutural.

**Por que isso importa (ou não):**
O artigo de Patrick Neeman tem duas teses que se reforçam. A primeira é inspiradora: em 1999, designers que inventaram o "carrinho de compras" e o "feed de notícias" definiram o padrão para décadas. Agora é o mesmo momento — mas com IA. A segunda é mais urgente: até o início de 2026, Anthropic passou de margem de -94% para +40%, mas a OpenAI ainda queima ~$14 bilhões por ano. As experiências de IA que existem hoje são subsidiadas. Designers precisam saber o custo por interação do produto que estão projetando — e criar experiências que sobrevivam se o preço dos modelos dobrar. "Não projete a caixa de prompt para a capacidade de modelo que você tem hoje. Projete para a capacidade que você vai ter em duas ou três gerações de modelo, e faça as partes que vão mudar as mais fáceis de substituir." Isso é pensar como arquiteto de sistema, não como desenhista de tela.

**Vale aprofundar?**
→ Sim — especialmente a segunda tese sobre custo por interação. Raramente discutida no contexto de design, mas vai se tornar urgente quando os subsídios acabarem.

---

### 5. A2UI Under the Hood: Designing for the New Era of Radically Adaptive UI
**Fonte:** UX Collective | **Link:** https://uxdesign.cc/a2ui-under-the-hood-designing-for-the-new-era-of-radically-adaptive-ui-cebbf5f32fbe | **Tema:** Tech + Produto / IA no Design

**A tese central:**
A2UI é um protocolo emergente onde agentes de IA enviam descrições declarativas de componentes que são renderizados com os widgets nativos do cliente — e isso representa uma mudança de paradigma: interfaces não são mais projetadas uma vez para todos, mas geradas no momento para cada pessoa e cada contexto.

**Por que isso importa (ou não):**
O artigo é de junho de 2026 e documenta algo que ainda está acontecendo em tempo real: a Google especificou o protocolo A2UI, e a ideia central é radicalmente diferente do design de produto tradicional. Em vez de uma tela projetada para o usuário médio, o agente decide qual componente enviar e o frontend renderiza usando o design system existente. "Você pergunta, a tela que você precisa aparece, e depois dá lugar à próxima." Para PDs, o impacto é duplo: (1) a importância do design system aumenta porque é ele que define o vocabulário de componentes que o agente vai usar; (2) a definição de "projetar uma experiência" muda — você está projetando os componentes e as regras que governam como eles aparecem, não o fluxo completo. Ainda emergente, mas se consolidar, redefine o trabalho.

**Vale aprofundar?**
→ Depende — se você trabalha com produtos que têm agentes de IA ou que vão ter, sim. Se o foco atual é produto mais tradicional, pode esperar 6 meses para a tendência consolidar.

---

### 6. Designing for AI, the Permalink Problem, Vibe Designing
**Fonte:** UX Collective (newsletter) | **Link:** https://uxdesign.cc/designing-for-ai-the-permalink-problem-vibe-designing-5a13e857b6a3 | **Tema:** IA no Design / Product Design

**A tese central:**
Produtos de IA têm problemas de design não resolvidos que são específicos do meio — o mais subestimado é o "problema do permalink": conversas de IA são efêmeras por padrão, e isso quebra padrões fundamentais de colaboração e referência que toda interface anterior resolvia.

**Por que isso importa (ou não):**
Fabricio Teixeira (editor do UX Collective) identifica dois problemas de design que ainda não têm solução estabelecida. O primeiro é o "permalink problem": URLs existem desde o início da web justamente porque referenciar e compartilhar é fundacional para colaboração. Conversas de IA desaparecem — e isso é um defeito de design, não uma característica. O segundo é a "delegação cognitiva": "verificar a qualidade do trabalho de IA costuma ser cognitivamente mais difícil do que produzir o trabalho diretamente." Isso gera Review Fatigue — humanos aprovam ações de agentes sem supervisão real porque o custo de auditar é maior do que o tempo economizado. Para consultores que vendem produtos com IA, esses são problemas que vão aparecer em retrospectivas de clientes. Melhor nomear antes de entregar.

**Vale aprofundar?**
→ Sim — o "permalink problem" e a "delegação cognitiva" são frameworks úteis para diagnóstico em projetos. Chegam antes que o cliente formule a queixa.

---

### 7. How To Make Your Design System AI-Ready
**Fonte:** Smashing Magazine | **Link:** https://www.smashingmagazine.com/2026/06/how-make-design-system-ai-ready/ | **Tema:** Tech + Produto

**A tese central:**
Design systems precisam de "spec files" — arquivos Markdown estruturados com regras de espaçamento, escolhas de cor, diretrizes de componentes e prioridades — para que IA gere protótipos consistentes, porque IA lê texto mais bem do que decifra padrões visuais em mocks.

**Por que isso importa (ou não):**
O problema que o artigo resolve é real e cada vez mais frequente: times que usam IA para gerar protótipos recebem resultados inconsistentes porque a IA não tem acesso às decisões de design que nunca foram documentadas em formato legível por máquina. A solução proposta — spec files em Markdown — é a mesma lógica do CLAUDE.md do Claude Code: você escreve as regras, a IA as executa. O artigo também menciona um "script de auditoria" que escaneia o protótipo gerado e sinaliza valores hard-coded. Para PDs que já trabalham com design systems e começam a usar IA na geração de protótipos, isso é um passo operacional imediato. A falta de spec files explica por que "a IA gerou uma bagunça" na maioria dos casos.

**Vale aprofundar?**
→ Sim — aplicação imediata para quem já tem design system estabelecido e quer introduzir geração de protótipos com IA.

---

### 8. The Hidden Why: Behavioral Economics for UX
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/behavioral-economics-for-ux/ | **Tema:** Product Design / UX Research

**A tese central:**
Behavioral economics oferece frameworks para descobrir por que usuários não completam tarefas mesmo quando querem — e isso é a fricção invisível que a pesquisa de UX padrão (que foca em "o usuário consegue completar?") costuma perder.

**Por que isso importa (ou não):**
O artigo é de 5 de junho e representa uma direção que o NNGroup está empurrando: ir além de usabilidade (o usuário consegue?) para motivação, atenção e confiança (o usuário faz?). A distinção importa especialmente em produtos com baixa taxa de conversão onde o design parece funcionar mas os números não aparecem. Para consultores, behavioral economics é um diferencial de repertório — poucos times de produto sabem aplicar frameworks como viés de presente, custo afundado ou aversão à perda em diagnósticos de UX. O risco é que o artigo seja mais survey de campo do que deep dive — sem os detalhes, vale buscar a leitura completa antes de aplicar.

**Vale aprofundar?**
→ Depende — se o projeto atual envolve produto com baixa conversão ou mudança de comportamento do usuário, sim, urgente. Caso contrário, é leitura de repertório a fazer num momento de menor pressão.

---

🆕 **Nova fonte descoberta: AI for UX — Patrick Neeman (aiforux.substack.com)**

Patrick Neeman publica um Substack dedicado exclusivamente à interseção de IA e UX design, com artigos práticos sobre ferramentas, workflows e princípios de design aplicados à era dos agentes. O conteúdo de junho de 2026 inclui análises de ferramentas de IA para designers e aplicação dos princípios de Dieter Rams no contexto de IA. Substack com foco mais operacional do que teórico — relevante para quem quer conteúdo aplicado semana a semana.

---

## 🔍 Deep Dive: O Campo Redefinindo o que Significa Ser Designer

*Fontes cruzadas: NNGroup (The Four Design Jobs AI Created), NNGroup (Core Skill: Critique), NNGroup (Context Architecture), UX Collective (Designing Like It's 1999), UX Collective (A2UI), UX Collective (Permalink Problem)*

---

### O que as fontes dizem juntas

Seis fontes independentes de junho de 2026 convergem para o mesmo diagnóstico, desta vez com mais precisão do que nas semanas anteriores: a IA não está apenas mudando *como* designers trabalham — está mudando *o que conta como trabalho de design*.

As convergências são três:

**1. O objeto de trabalho mudou.** Projetar telas para humanos ainda é parte do trabalho, mas está se tornando a menor parte. O trabalho central agora inclui: projetar o ambiente de contexto em que a IA pensa (Context Architecture), definir critérios explícitos de qualidade para avaliar outputs de IA (Critique), estruturar spec files que orientam geração de protótipos (AI-Ready Design Systems) e definir os parâmetros que governam como interfaces adaptativas aparecem (A2UI).

**2. O verbo central mudou de "criar" para "avaliar".** O NNGroup é explícito: em sistemas probabilísticos, criar é barato e rápido (IA faz isso); avaliar — com critério, com julgamento, com conhecimento de usuário — é o trabalho que a IA não consegue substituir. Crítica com critério é a habilidade mais valiosa de 2026.

**3. A interface está se tornando efêmera.** A2UI e o "permalink problem" apontam para o mesmo lugar: interfaces não serão mais fixas. O que o designer define são regras, vocabulários e componentes — e a instância específica é gerada no momento para cada usuário/contexto. Isso é um shift de produto → sistema.

---

### O que o campo está descobrindo além dos artigos

Pesquisas adicionais mostram que a indústria está começando a criar novos títulos e funções em resposta a essa mudança. "Prompt Designer", "AI UX Engineer" e "Experience Architect" aparecem em job descriptions de empresas tech de médio e grande porte desde o início de 2026. O que o NNGroup documentou como "quatro tipos de trabalho" está começando a aparecer como funções distintas em organogramas reais.

Ao mesmo tempo, o mercado de design systems está respondendo: ferramentas como Supernova e Zeroheight começaram a oferecer funcionalidades de exportação de "design tokens para contexto de IA" — o equivalente prático dos spec files do artigo da Smashing Magazine.

---

### As tensões que ninguém resolve

**Tensão 1: Avaliação vs. volume de output**
O NNGroup diz que o trabalho do designer é avaliar (Critique). A realidade de times sob pressão é que IA gera dezenas de variações por minuto. Não há framework que resolva como um designer avalia 40 variações de componente geradas por IA em uma sprint de 2 semanas sem se tornar um gargalo — ou sem baixar o padrão de avaliação. O Judge-Evaluate-Iterate loop funciona para outputs individuais; não escala para a velocidade que a própria IA habilita.

**Tensão 2: Interfaces adaptativas vs. consistência de produto**
A promessa do A2UI é que cada usuário recebe a interface que precisa, gerada no momento. O problema é que produtos constroem confiança por consistência — usuários esperam que o botão esteja no mesmo lugar, que o fluxo funcione do mesmo jeito. Uma interface que se reconstrói a cada interação pode ser mais relevante mas menos confiável. Ninguém nos artigos desta semana resolve como balancear personalização radical com familiaridade como fundamento de confiança.

---

### Minha posição

O campo está convergindo para uma tese correta mas subestimando o custo de transição. "Projetar critérios em vez de telas" é o trabalho novo — mas critério exige conhecimento profundo de usuário, de negócio e de possibilidades técnicas. Esse conhecimento não vem de prompts; vem de anos de prática de discovery, de entrevistas, de observação. A ironia é que a era de IA está tornando os fundamentos de UX — pesquisa real, critério de qualidade, contexto de negócio — mais valiosos do que nunca, justamente porque são o que a IA não tem.

O dado econômico do artigo "1999" é o mais ignorado da semana: experiências de IA são subsidiadas. Quando os subsídios diminuírem, o design vai precisar ser defensável pelo custo que gera. Designers que sabem calcular o valor de uma experiência em termos de custo por interação vs. conversão estarão em posição de negociação completamente diferente dos que apenas entregam telas.

---

### Perguntas para o Leonardo

1. **Qual das quatro "orientações de design de IA" identificadas pelo NNGroup você está sendo chamado a fazer nos seus projetos atuais?** Você está gerando variações de componentes, projetando interfaces conversacionais, estruturando dados para agentes, ou definindo comportamentos de LLMs? Saber qual dessas é o foco real ajuda a avaliar se você tem as ferramentas e o vocabulário certos — ou se está sendo contratado para um tipo de trabalho com a descrição de outro.

2. **Você tem critérios explícitos de qualidade antes de avaliar qualquer output de IA?** O NNGroup diz que critério antecede geração. Na prática, a maioria dos times gera primeiro e avalia depois com "parece certo?". Se você ainda está no modo de avaliação intuitiva, o artigo de Critique tem um framework prático para mudar isso.

3. **Nos seus projetos com design systems, as decisões de design estão documentadas em formato que uma IA consiga ler?** Spacing rules, prioridades, exceções, context de uso de cada componente. Se isso só existe como Figma file ou conhecimento tácito da equipe, você está deixando metade do valor dos spec files na mesa — e vai continuar recebendo protótipos inconsistentes de IA.
