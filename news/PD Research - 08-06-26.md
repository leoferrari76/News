---
tags:
  - pd-research
  - product-design
  - curadoria
data: 2026-06-08
---

# PD Research — 8 de junho de 2026

## Artigos encontrados

---

### 1. The Four Design Jobs AI Created (So Far)
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/design-jobs-ai-created/ | **Tema:** IA no Design / Product Design

**A tese central:**
"AI design" é um rótulo único que cobre quatro trabalhos completamente distintos — gerar variações de design system, projetar interfaces de chat, estruturar dados para agentes parsearem e definir o comportamento de um LLM — e confundir esses quatro é um problema estratégico real nos times de produto.

**Por que isso importa (ou não):**
O diagnóstico é cirúrgico: quando alguém diz "precisamos de uma estratégia de AI design", cada pessoa na sala concorda enquanto imagina uma coisa completamente diferente. O artigo nomeia um problema de alinhamento que está bloqueando times inteiros — não por falta de skill, mas por falta de vocabulário. Para um PD Sênior em consultoria, isso é ouro: chegar em um cliente com essa distinção é diferencial imediato. Os quatro tipos exigem competências diferentes, entregáveis diferentes e critérios de sucesso diferentes. Tratar como uma coisa só garante mediocridade em todas as quatro.

**Vale aprofundar?**
→ Sim — leitura obrigatória para qualquer projeto que envolva "IA" no brief. Serve como mapa de navegação antes de qualquer conversa estratégica com cliente.

---

### 2. How To Make Your Design System AI-Ready
**Fonte:** Smashing Magazine | **Link:** https://www.smashingmagazine.com/2026/06/how-make-design-system-ai-ready/ | **Tema:** Tech + Produto / Design Systems

**A tese central:**
Protótipos gerados por IA são inconsistentes porque design systems documentam decisões para humanos, não para máquinas — e a solução é criar "spec files": arquivos markdown estruturados que descrevem regras de espaçamento, tokens, uso de componentes e prioridades, para que IA sempre leia as mesmas diretrizes antes de gerar qualquer output.

**Por que isso importa (ou não):**
O problema que o artigo resolve é real e subestimado: IA não "lê" um design system visual como um designer lê. Ela precisa de texto estruturado. Spec files são a camada de tradução. O detalhe sobre token layer é particularmente valioso — ao forçar a IA a escolher dentro de um conjunto fechado de variáveis nomeadas, você elimina a invenção de valores ad hoc que torna os outputs inconsistentes. A sync routine (que avisa quando o spec file está desatualizado) resolve o problema de manutenção. É um artigo de implementação, não de teoria.

**Vale aprofundar?**
→ Sim — aplicável imediatamente em qualquer projeto que use Figma Make, Claude Code ou Cursor junto com um design system. É infra de qualidade, não feature.

---

### 3. Intent by Discovery: Designing the AI User Experience
**Fonte:** Jakob Nielsen on UX (jakobnielsenphd.substack.com) | **Link:** https://jakobnielsenphd.substack.com/p/intent-ux | **Tema:** IA no Design

**A tese central:**
Com IA capaz de gerar mil soluções competentes por minuto, a necessidade primária do usuário migrou de produção para descoberta — e o UX precisa ser inteiramente redesenhado para exploração de espaço latente, não para execução de comandos.

**Por que isso importa (ou não):**
Nielsen está propondo uma mudança de paradigma de três eras: era dos computadores (usuário opera), era da intenção (usuário especifica resultado), era da descoberta (usuário explora possibilidades que a IA cria). O insight central é contraintuitivo: quando um sistema pode gerar tudo, o problema não é mais criar — é descobrir o que você queria antes de saber que existia. Para design de produto, isso inverte a lógica de onboarding, de pesquisa e de feedback. O usuário não sabe o que quer até ver as opções. Isso muda fundamentalmente como você estrutura fluxos, apresenta resultados e mede satisfação.

**Vale aprofundar?**
→ Sim — framework conceitual com implicações diretas para qualquer produto que gere conteúdo, opções ou recomendações via IA. Publicado em março de 2026 e ainda subutilizado pelo campo.

---

### 4. The Capability Maturity Model for AI in Design
**Fonte:** Jakob Nielsen on UX (jakobnielsenphd.substack.com) | **Link:** https://jakobnielsenphd.substack.com/p/ai-maturity | **Tema:** IA no Design / Product Design

**A tese central:**
Existe um modelo de maturidade de 5 níveis para integração de IA no design (Limited → Reactive → Developing → Embedded → Leading); a maioria dos times está no nível 1-2, e alcançar o nível 5 — onde IA é parte estável do processo, não novidade — é o teto realista para 2026.

**Por que isso importa (ou não):**
O modelo cobre dois eixos: uso de IA no processo de design e uso de IA no produto resultante. A distinção é crucial — você pode ter um time Level 5 no processo (usando IA para gerar e iterar) e Level 1 no produto (sem saber como projetar para agentes). O dado mais perturbador vem do contexto: a maioria das organizações adotou IA sem redefinir o papel do designer júnior. Com IA automatizando trabalho fundacional (pesquisa, wireframes, variações), quem forma a próxima geração? Esse é o problema que o modelo não resolve mas nomeia com precisão.

**Vale aprofundar?**
→ Sim — o modelo é uma ferramenta de diagnóstico direta. Use para mapear onde o cliente está e onde precisa ir antes de vender qualquer projeto de IA.

---

### 5. Designing for AI Means Designing Like It's 1999
**Fonte:** UX Collective (uxdesign.cc) | **Link:** https://uxdesign.cc/designing-for-ai-means-designing-like-its-1999-da9c53d24644 | **Tema:** Product Design / IA no Design

**A tese central:**
Demos de IA são os 80% fáceis — o produto real está nos outros 20%, exatamente como acontecia com as intros em Flash de 1999: deslumbrantes na demonstração, inúteis quando um usuário real tentava fazer algo.

**Por que isso importa (ou não):**
O artigo levanta três alertas que o campo está ignorando. Primeiro: interfaces de chat escondem o produto real — designers precisam ir além do log de conversa e projetar para o que o usuário está tentando fazer, não para o que a IA pode responder. Segundo: os subsídios da OpenAI e Anthropic não durarão — features que parecem gratuitas hoje vão ter preço, e designs que dependem disso vão quebrar. Terceiro: a distinção entre demo e produto é mais difícil do que antes porque IA torna o demo impressionante com zero esforço. Quem não percebe a armadilha vai entregar Flash moderno — bonito e inútil.

**Vale aprofundar?**
→ Sim — serve como antídoto para clientes que ficam animados com demos de IA e confundem isso com produto. Argumento concreto para desacelerar antes de construir.

---

### 6. The Return of the UX Generalist
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/return-ux-generalist/ | **Tema:** Product Design / Carreira

**A tese central:**
Após uma década de pressão por especialização, IA inverte essa tendência ao servir como "skill boost" em áreas fora da expertise principal — e o generalista de UX volta a ser valorizado porque consegue reconhecer padrões que especialistas perdem ao operar em silos.

**Por que isso importa (ou não):**
O argumento econômico é sólido: times com orçamento pressionado precisam de pessoas que cubram mais terreno. IA reduz o custo de ser competente fora da área principal. Mas o NNGroup faz uma distinção importante: generalista não é quem "dabbles" em múltiplas disciplinas — é quem tem uma forma fundamentalmente diferente de pensar e conectar domínios. Para um PD Sênior em consultoria que transita entre clientes de setores diferentes, isso é validação direta do modelo de trabalho. O risco é outro: sem profundidade em nenhuma área, o generalista vira commodity de nível médio com uma lista longa de skills.

**Vale aprofundar?**
→ Depende — essencial se você está revisando seu posicionamento de carreira. Menos urgente se a questão atual é operacional.

---

### 7. Why AI Is Exposing Design's Craft Crisis
**Fonte:** UX Collective (uxdesign.cc) | **Link:** https://uxdesign.cc/why-ai-is-exposing-designs-craft-crisis-434bcb652848 | **Tema:** Product Design

**A tese central:**
IA não criou a crise de craft do design — ela expôs uma lacuna de literacia técnica que vinha erodindo a influência estratégica dos designers há uma década, desde que o campo decidiu coletivamente que "designers não precisam saber programar".

**Por que isso importa (ou não):**
Os dados são duros: entry-level design no Big Tech caiu para 7% das contratações — uma queda de 50% desde 2019. 62% dos desenvolvedores reportam gastar tempo significativo refazendo designs por falhas de comunicação (designs tecnicamente impossíveis, ou que ignoram constraints relevantes). A ironia é precisa: ferramentas vendidas como democratização exigem mais conhecimento técnico do que os workflows tradicionais, não menos. Você precisa de prompt engineering, debugging de output, reconhecimento de alucinação e avaliação de viabilidade técnica. Design engineers — que mantiveram literacia técnica — são o padrão de referência que o mercado está selecionando.

**Vale aprofundar?**
→ Sim — diagnóstico que explica por que "junior designer com IA" não substitui sênior com julgamento técnico. Útil para conversas de posicionamento de valor com clientes.

---

### 8. How to Design Agentic Tools for Work
**Fonte:** Figma Blog | **Link:** https://www.figma.com/blog/how-to-design-agentic-tools-for-work/ | **Tema:** IA no Design / Product Design

**A tese central:**
O princípio central para projetar ferramentas agenticas em contexto corporativo é que o foco do usuário deve estar sempre no objetivo, nunca no gerenciamento da IA — aprendizado documentado pela equipe do Google Cloud AI ao construir o Gemini Enterprise.

**Por que isso importa (ou não):**
O artigo tem o que falta na maioria da literatura sobre AI UX: um caso de estudo real com nome, empresa e decisões concretas. A equipe do Gemini Enterprise precisava equilibrar poder e acessibilidade num produto de alta complexidade (workflows multi-agente para negócios). A solução para gerenciar isso foi o "AI Inbox" — uma interface centralizada para acompanhar e intervir em processos que correm em paralelo sem demandar atenção constante. O princípio de que "o usuário não deve gerenciar a IA" é simples de enunciar e difícil de implementar. O artigo mostra as trade-offs reais.

**Vale aprofundar?**
→ Sim — referência prática imediata para qualquer projeto com componentes de IA que operam de forma autônoma. Complementa os padrões mais abstratos da literatura.

---

### 9. Agents, Meet the Figma Canvas
**Fonte:** Figma Blog | **Link:** https://www.figma.com/blog/the-figma-canvas-is-now-open-to-agents/ | **Tema:** Tech + Produto / IA no Design

**A tese central:**
O Figma MCP server agora permite que agentes de IA (Claude Code, Codex e outros) escrevam diretamente no canvas do Figma usando o design system real da equipe — e Skills (arquivos markdown de instrução) são o mecanismo para que o agente entenda intenção, decisões e contexto de design.

**Por que isso importa (ou não):**
Isso não é feature — é mudança de arquitetura. Até agora, IA trabalhava com design systems de forma genérica, produzindo resultados que "pareciam" design mas não pertenciam ao sistema real da equipe. Com o MCP, o agente lê os componentes, tokens e variantes reais. O conceito de "Skills como markdown" fecha o loop com o artigo #2 desta edição (spec files da Smashing): a direção do campo é clara — design system como artefato legível por máquina, não só por humanos. O alerta: feature em beta, usage-based e ainda instável. Explorar, não apostar em produção.

**Vale aprofundar?**
→ Sim — especialmente para quem usa Claude Code ou Codex em projetos com design system definido. Experimento com alto potencial de ganho.

---

### 10. AI Use in the Real World: AI's Design Problem Is Organizational, Not Technological
**Fonte:** Jakob Nielsen on UX (jakobnielsenphd.substack.com) | **Link:** https://jakobnielsenphd.substack.com/p/ai-use | **Tema:** IA no Design / Product Design

**A tese central:**
O principal obstáculo à adoção madura de IA no design não é tecnológico — é organizacional: estruturas, incentivos e modelos mentais das empresas não foram redesenhados para acomodar IA, e dados do Stanford HAI AI Index 2026 mostram que IA está escalando mais rápido do que as instituições conseguem adaptar.

**Por que isso importa (ou não):**
Nielsen está usando o Stanford HAI para confirmar o que muitos sentiam empiricamente: a IA está pronta, as organizações não estão. O dado sobre "adoção não é maturidade" é o mais relevante — ter acesso a ferramentas de IA e ter processos redesenhados em torno delas são coisas diferentes. Para consultores, isso é diagnóstico e proposta ao mesmo tempo: se o problema do cliente não é tecnológico, a solução não começa com ferramentas. Começa com redesenho organizacional — e isso é trabalho de design.

**Vale aprofundar?**
→ Sim — especialmente para preparar conversas com clientes que já compraram ferramentas de IA mas não estão vendo resultado. O problema está na camada acima da ferramenta.

---

## 🔍 Deep Dive: O Redesenho do Papel do Designer na Era da IA

*Fontes cruzadas: NNGroup (The Four Design Jobs AI Created), NNGroup (The Return of the UX Generalist), Jakob Nielsen (Capability Maturity Model for AI in Design), UX Collective (Why AI Is Exposing Design's Craft Crisis), Jakob Nielsen (AI's Design Problem Is Organizational)*

---

### O que as fontes dizem juntas

Cinco fontes independentes — três delas do NNGroup e Jakob Nielsen, duas da UX Collective — convergem para um diagnóstico que o campo ainda não processou completamente: **o papel do designer se fragmentou em múltiplas especialidades antes de o campo ter tempo de perceber**.

O NNGroup identifica 4 trabalhos distintos sob o rótulo "AI design". O modelo de maturidade de Nielsen mostra que a maioria dos times está nos primeiros dois níveis de cinco. A crise de craft da UX Collective documenta como a base técnica que sustentava a influência estratégica do designer foi deliberadamente descartada na última década. O artigo sobre o generalista mostra que o mercado está tentando compensar isso chamando de volta um perfil que foi progressivamente eliminado. E o artigo sobre o problema organizacional explica por que nenhuma dessas soluções individuais vai funcionar sem redesenho sistêmico.

O consenso é perturbador: **o campo está tentando se adaptar a uma transformação que aconteceu mais rápido do que sua capacidade de atualizar sua identidade**.

---

### O que o campo está descobrindo além dos artigos

Buscas adicionais revelam um padrão que não aparece explicitamente em nenhum dos artigos mas emerge do conjunto: o problema de formação de designers está em crise estrutural. Com IA automatizando o trabalho de entrada (wireframes, variações, pesquisa básica), o nível 1 de experiência profissional desapareceu — mas o nível 5 não está mais acessível sem passar pelo nível 1 primeiro. A academia ainda forma para o modelo anterior. As empresas cortaram programas de junior. E o "design engineer" emerge como o novo perfil de alta demanda precisamente porque é quem manteve literacia técnica suficiente para trabalhar em ambos os mundos.

Paralelamente, o Stanford HAI lançou em maio de 2026 o AI and Organizations Lab — um laboratório dedicado a estudar como IA está reshaping estruturas organizacionais, tomada de decisão e colaboração. O timing confirma que a academia está começando a olhar para o que o design deveria ter olhado antes.

---

### As tensões que ninguém resolve

**Tensão 1: Especialização vs. generalismo, ao mesmo tempo**
NNGroup diz que o generalista voltará a ser valorizado (AI como skill boost). Mas o mesmo NNGroup documenta que AI design são 4 especialidades distintas que exigem competências diferentes. O mercado não está escolhendo entre os dois — está pedindo ambos simultaneamente: generalistas suficientemente profundos para se especializar em cada um dos 4 tipos quando necessário. Isso não é um perfil — é uma expectativa impossível mascarada por labels flexíveis.

**Tensão 2: O problema é organizacional, mas a solução é individual**
Nielsen diz claramente que o problema de adoção de IA é organizacional. Mas todos os outros artigos oferecem soluções individuais: aprenda spec files, aprenda MCP, desenvolva literacia técnica, pense como generalista. Ninguém está dizendo às organizações o que mudar — estão dizendo aos designers o que se tornar para sobreviver. Isso transfere para o indivíduo o custo de uma falha que é estrutural.

---

### Minha posição

O campo está em negação produtiva: todos os artigos reconhecem que algo fundamental mudou, mas nenhum está disposto a nomear o custo real da transição. O designer sênior de 2026 está sendo pedido para fazer simultaneamente o que antes levava uma carreira inteira: ser generalista estratégico, especialista em 4 tipos de AI design, ter literacia técnica suficiente para trabalhar com agentes, e fazer tudo isso enquanto redesenha seus próprios processos de trabalho em tempo real.

A boa notícia para quem trabalha em consultoria: esse excesso de expectativa é uma vantagem competitiva de curto prazo. Enquanto o mercado ainda não sabe o que quer dos designers de IA, quem chegar com um framework claro (como os 4 tipos do NNGroup) e conseguir articular qual dos quatro problemas o cliente tem — e qual habilidade é necessária para cada um — está um passo à frente.

O risco real não é ser substituído por IA. É aceitar contratos que assumem um perfil impossível e entregar mediocridade em todos os quatro tipos porque não houve a conversa de escopo que precisava acontecer antes.

---

### Perguntas para o Leonardo

1. **Nos seus projetos de consultoria atuais, qual dos 4 tipos de "AI design" você está realmente fazendo?** Gerar variações de design system? Projetar interfaces de chat? Estruturar dados para agentes? Definir comportamento de LLM? Se a resposta é "depende do sprint", o brief provavelmente está misturando os quatro — e isso é diagnóstico de escopo antes de ser problema de execução.

2. **Você tem um spec file — ou equivalente — do design system de algum cliente atual?** O artigo da Smashing e o anúncio do Figma MCP apontam para a mesma direção: design system legível por máquina é a infra que vai separar quem consegue usar agentes de forma consistente de quem vai continuar corrigindo output manualmente. Se não tem, o que falta para começar?

3. **Quando um cliente diz que o problema deles com IA é "tecnológico", você concorda ou redireciona?** O Nielsen e o Stanford HAI sugerem que o problema quase sempre é organizacional. Chegar com esse reframe — e com o modelo de maturidade de 5 níveis para diagnóstico — pode transformar um projeto de "implementar IA" em um projeto de "redesenhar como o time trabalha", que é um engajamento muito mais valioso (e mais difícil de commoditizar).
