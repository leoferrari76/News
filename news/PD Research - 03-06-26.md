---
tags:
  - pd-research
  - product-design
  - curadoria
data: 2026-06-03
---

# PD Research — 3 de junho de 2026

## Artigos encontrados

---

### 1. The Figma Agent Is Here
**Fonte:** Figma Blog (figma.com/blog) | **Link:** https://www.figma.com/blog/the-figma-agent-is-here/ | **Tema:** IA no Design

**A tese central:**
O Figma lançou um agente de IA nativo dentro do canvas — e diferentemente de ferramentas externas, ele usa seu design system como fonte da verdade para gerar e editar designs via linguagem natural.

**Por que isso importa (ou não):**
O dado mais revelador é que o Figma cresceu 46% de receita enquanto lançava isso — não é experimento, é apostada estratégica com tração de mercado. A parceria simultânea com Anthropic e OpenAI para integração com Claude Code e Codex muda a natureza do produto: Figma está se posicionando como runtime de design, não só ferramenta. Para PDs em consultoria, a implicação concreta é que o agent usa *seus* componentes e tokens — o que significa que um design system mal documentado vai gerar resultados ruins, e um bem documentado vai multiplicar a velocidade de entrega. O agente ainda está em beta fechado (planos Professional, Organization, Enterprise) e não consome créditos de IA durante o beta.

**Vale aprofundar?**
→ Sim — é a mudança de produto mais significativa do Figma desde o lançamento das variáveis. Vale testar assim que o beta abrir.

---

### 2. Figma Make, Now on Your Local Code
**Fonte:** Figma Blog (figma.com/blog) | **Link:** https://www.figma.com/blog/figma-make-now-on-your-local-code/ | **Tema:** IA no Design / Tech + Produto

**A tese central:**
O Figma Make agora conecta ao codebase local do projeto, permitindo que edições no Figma se traduzam em mudanças reais de código — com abertura de branches e PRs diretamente do Make, sem terminal.

**Por que isso importa (ou não):**
Publicado em 28 de maio — na mesma semana em que o Figma Agent foi lançado. A combinação das duas features faz o Figma traversar a linha entre "ferramenta de design" e "ferramenta de engenharia de produto". O Figma MCP integration é o detalhe técnico mais importante: significa que o Make acessa seu design system real, não uma cópia estática. Para times que trabalham com design-to-dev handoff como gargalo, isso é um salto real. O risco é que isso acelera a pressão sobre designers para "entregar código funcional" — o problema que a Smashing Magazine documentou há algumas semanas como causando +23,5% de incidentes por PR.

**Vale aprofundar?**
→ Sim — especialmente se você trabalha em projetos onde o handoff entre design e dev é um problema crônico.

---

### 3. Google Stitch Launches Real-Time AI Agent, Multiplayer Editing: Figma Charges $15/Seat
**Fonte:** TechTimes | **Link:** https://www.techtimes.com/articles/316903/20260520/google-stitch-launches-real-time-ai-agent-multiplayer-editing-figma-charges-15-seat.htm | **Tema:** IA no Design / Tech + Produto

**A tese central:**
No mesmo dia do lançamento do Figma Agent (20 de maio), o Google anunciou no Google I/O o Stitch com agente de streaming em tempo real e edição simultânea multiplayer — tudo de graça, contra $15/seat do Figma.

**Por que isso importa (ou não):**
O timing é impossível de ser coincidência: Figma Agent e Google Stitch na mesma data. O diferenciador do Stitch é o modelo de streaming contínuo — o agente renderiza componentes enquanto você digita, em vez de esperar você terminar o prompt. Isso muda a UX de "prompt → aguardar → resultado" para uma sensação mais de co-criação em tempo real. O modelo Gemini 2.5 Pro vs. Flash dá ao designer controle granular entre qualidade e velocidade. Para um PD em consultoria, a questão prática é: se o Stitch está de graça e o Figma está monetizando com créditos, qual é o ROI de manter o Figma como ferramenta central? Essa é uma conversa que vai aparecer em mais clientes ao longo de 2026.

**Vale aprofundar?**
→ Sim — a comparação direta Stitch vs. Figma Agent vs. Figma Make é uma análise que vai economizar horas de onboarding de novos clientes.

---

### 4. Introducing Claude Design by Anthropic Labs
**Fonte:** Anthropic | **Link:** https://www.anthropic.com/news/claude-design-anthropic-labs | **Tema:** IA no Design / Prompts para Product Design

**A tese central:**
A Anthropic lançou Claude Design em 17 de abril — um produto que transforma prompts de linguagem natural em protótipos interativos clicáveis, e se integra diretamente com Claude Code para um workflow de prompt-to-production.

**Por que isso importa (ou não):**
Claude Design não é só mais uma ferramenta de prototipação: é o elo que faltava no pipeline Anthropic. Com o design system da organização configurado uma única vez, cada projeto herda cores, tipografia e componentes automaticamente. O output é HTML interativo (não imagem estática), exportável para PDF, PPTX ou handoff direto ao Claude Code. Para designers que já usam Claude Code no trabalho, isso fecha um loop: você vai do brief ao protótipo interativo ao código de produção sem sair do ecossistema Anthropic. O risco é a dependência de um único fornecedor — e a pergunta de quanto do "julgamento de design" fica com o designer nesse pipeline.

**Vale aprofundar?**
→ Sim — especialmente se você já usa Claude Code em projetos. É a integração mais óbvia do momento e provavelmente vai aparecer em cliente que pergunta "qual nossa stack de IA para design?"

---

### 5. The Future of User Research Report 2026
**Fonte:** Maze | **Link:** https://maze.co/resources/user-research-report/ | **Tema:** Product Design / UX Research

**A tese central:**
A proporção de organizações onde research é essencial para *toda* a estratégia de negócio quase triplicou em um único ano — de 8% em 2025 para 22% em 2026 — sinalizando que UX research está deixando de ser função de produto para se tornar função de negócio.

**Por que isso importa (ou não):**
Esse é o dado mais surpreendente desta edição. Triplicar em um ano não é uma tendência gradual — é uma inflexão. O que está causando: AI acelerando a capacidade de research (88% dos pesquisadores veem AI-assisted synthesis como top trend), tornando possível fazer mais research com o mesmo time. Mas o dado preocupante é o outro lado: 55% das organizações reportam que a demanda por insights aumentou, mas os times de research não cresceram proporcionalmente. A pesquisa foi com quase 500 profissionais (44% UX/Product Researchers, 26% UX/UI/Product Designers). Para PDs em consultoria, esse dado é argumento de posicionamento: "research estratégico" está se tornando o vocabulário do cliente — é hora de falar essa língua.

**Vale aprofundar?**
→ Sim — o relatório é gratuito e tem metodologia sólida. Os dados sobre research-to-strategy são aplicáveis diretamente em como você posiciona discovery em projetos de consultoria.

---

### 6. The Challenges of Synthetic Users in UX Research
**Fonte:** ACM Interactions Magazine (Issue XXXIII.1) | **Link:** https://interactions.acm.org/archive/view/january-february-2026/the-challenges-of-synthetic-users-in-ux-research | **Tema:** Product Design

**A tese central:**
Usuários sintéticos — participantes simulados por IA em pesquisas — falham sistematicamente onde mais importa: eles seguem os caminhos mais lógicos e comuns, eliminando exatamente as surpresas e desvios que revelam falhas de design profundas e oportunidades reais.

**Por que isso importa (ou não):**
O timing deste artigo é perfeito: o mesmo relatório da Maze mostra que 48% dos pesquisadores veem usuários sintéticos como impacto relevante para 2026. O ACM Interactions é a publicação acadêmica mais respeitada em HCI, e o artigo apresenta o contraponto necessário ao hype. O argumento central é preciso: um modelo treinado em dados agregados não tem capacidade de sentir frustração genuína, deleite ou confusão. Usuários sintéticos "ficam nos caminhos principais", o que os torna úteis para validar o óbvio mas inúteis para descobrir o que você não sabia que não sabia. Para um PD Sênior, a posição defensável é: use sintéticos para os primeiros 80% (rápidos, baratos, boa direção), reserva humans para os 20% que importam (nuances emocionais, contexto cultural, go/no-go final).

**Vale aprofundar?**
→ Sim — artigo fundacional para qualquer projeto que considere substituir pesquisa com usuários reais por simulação. É o contrapeso que vai aparecer nas conversas de cliente.

---

### 7. Closing the Loop: What to Do After a Design Critique Ends
**Fonte:** Nielsen Norman Group | **Link:** https://www.nngroup.com/articles/after-design-critique/ | **Tema:** Product Design

**A tese central:**
A maioria dos designers investe em conduzir boas critiques mas pula o follow-up — e é exatamente isso que mata a cultura de feedback, porque pessoas param de contribuir quando nunca sabem o que aconteceu com suas contribuições.

**Por que isso importa (ou não):**
Publicado em 22 de maio. O insight é simples mas subvalorizado: feedback só funciona quando você fecha o loop. O NNGroup propõe dois mecanismos concretos — um recap imediato ao final da sessão (o que vai mudar, o que não vai e por quê) e um follow-up mais profundo quando o design evoluiu. O detalhe mais importante é o "por quê não mudou": ignorar feedback sem explicação é pior do que não ter critique. Para consultores que precisam construir confiança com times de cliente rapidamente, isso é protocolo aplicável na primeira semana de engajamento — e o tipo de hábito que converte você de "consultor externo" para "parceiro de design" aos olhos do time.

**Vale aprofundar?**
→ Sim — curto e prático. Mais útil para quem lidera sessões de critique em clientes do que para quem participa.

---

### 8. State of the Product Job Market in Early 2026
**Fonte:** Lenny's Newsletter | **Link:** https://www.lennysnewsletter.com/p/state-of-the-product-job-market-in-ee9 | **Tema:** Tech + Produto / Product Design

**A tese central:**
Design é a única função de produto (entre PM, engenharia e design) que não se recuperou dos layoffs de 2022-2023 — e a hipótese do mercado é que a IA permite que engenheiros se movam rápido o suficiente para reduzir a necessidade do processo tradicional de design.

**Por que isso importa (ou não):**
Publicado em 24 de março. O dado é incômodo e direto: vagas de design permaneceram planas desde início de 2023, enquanto PM e engenharia voltaram a crescer em 2024. Lenny usa dados de vagas abertas no mercado americano. A teoria implícita — que a IA está comprimindo o ciclo de design a ponto de reduzir o headcount necessário — é consistente com o que o Jakob Nielsen documentou sobre "processo comprimido" e com os lançamentos da semana (Figma Agent, Claude Design). Para PDs em consultoria, isso é sinal ambivalente: headcount interno decresce, mas demanda por expertise externa (consultores que sabem o que a IA não consegue fazer) pode crescer. O posicionamento correto é se especializar no que não é compressível.

**Vale aprofundar?**
→ Depende — valioso como dado de mercado e para conversas de carreira, mas Lenny foca no mercado americano. A realidade brasileira de consultoria pode divergir.

---

## 🔍 Deep Dive: A Semana em que o Design Tool Virou Campo de Batalha

*Fontes cruzadas: Figma Blog (Figma Agent), Figma Blog (Figma Make on Local Code), TechTimes/Google (Stitch Real-Time Agent), Anthropic (Claude Design)*

---

### O que as fontes dizem juntas

Em menos de 45 dias, quatro produtos de IA para design foram lançados ou tiveram atualizações majorárias: Claude Design (17 de abril), Figma Agent (20 de maio), Google Stitch Real-Time Agent (20 de maio) e Figma Make on Local Code (28 de maio). Não é coincidência de calendário — é convergência de mercado.

Todos os quatro compartilham a mesma promessa: **reduzir a distância entre intenção e output**. Em vez de "abrir o Figma, criar frames, arrastar componentes", o modelo é "descrever o que você quer e refinar". Mas os posicionamentos são distintos:

- **Claude Design** (Anthropic): prompt-to-prototype com integração direta ao Claude Code. Foco em workflow completo design-to-production.
- **Figma Agent**: geração e edição dentro do Figma usando seu design system. Foco em manter o Figma como hub central.
- **Figma Make on Local Code**: designer edita o produto real via chat, abre PR sem sair do Make. Foco em fechar o gap design-dev.
- **Google Stitch**: streaming contínuo de UI em tempo real, gratuito, com modelo selecionável (qualidade vs. velocidade). Foco em captura de mercado via custo zero.

---

### O que o campo está descobrindo além dos artigos

A batalha de posicionamento revela uma tensão estrutural: **quem controla o design system controla o agente**. Tanto Figma Agent quanto Claude Design usam o design system do cliente como fonte da verdade. Isso significa que o valor do design system nunca foi tão alto — e times com design systems mal documentados ou inexistentes vão ter resultados piores com todas essas ferramentas.

Outro padrão emergente: a diferença entre ferramentas que operam *dentro* do Figma (Figma Agent, Figma Make) e as que operam *fora* dele (Claude Design, Google Stitch) está desaparecendo. Com Figma MCP e Claude Code, a fronteira entre prototipação e produção está se dissolvendo na prática.

O dado mais revelador do contexto: Figma cresceu 46% de receita exatamente quando lançou o Agent — o que sugere que monetização via créditos de IA está funcionando. Google Stitch, por outro lado, está de graça. Esse binário vai forçar uma decisão em times de produto nos próximos 6-12 meses: pagar pelo ecossistema integrado (Figma) ou usar ferramentas gratuitas desintegradas (Stitch + Claude Design)?

---

### As tensões que ninguém resolve

**Tensão 1: Velocidade de geração vs. qualidade de design**
Todos os quatro produtos prometem velocidade, mas nenhum resolve o problema do Claude Design review da Anima: "AI gets you 60% of the way to a finished design — the remaining 40% requires human judgment." O risco real é que a velocidade aumenta o volume de outputs sem aumentar a qualidade de julgamento. Times que não têm seniority em design suficiente para reconhecer o que precisa do "40% humano" vão produzir mais design ruim mais rápido.

**Tensão 2: Empoderamento do designer vs. compressão da função**
Claude Design e Figma Make prometem empoderar designers a entregar mais. Ao mesmo tempo, o dado do Lenny's Newsletter mostra que design é a única função de produto que não se recuperou dos layoffs — e há evidência de que a IA permite que engenheiros façam design funcional sem designers. As duas narrativas são incompatíveis, e o mercado ainda não escolheu qual delas é verdadeira. O que você escolhe acreditar determina como você se posiciona em 2026.

---

### Minha posição

A batalha de ferramentas é uma distração parcial. O que importa não é qual ferramenta "vencer" — é que todas elas pressupõem que você tem clareza sobre o que quer antes de gerar. O prompt de um designer sênior e o prompt de um iniciante com as mesmas ferramentas vão gerar resultados radicalmente diferentes. O valor do designer sênior não é saber usar as ferramentas — é saber o que pedir a elas, reconhecer quando o resultado está errado e saber por quê.

Para um PD em consultoria, o movimento correto neste momento não é escolher a melhor ferramenta. É documentar seu design system, seus princípios de interação e seu vocabulário de produto de forma suficientemente estruturada para que qualquer um desses agentes possa trabalhar com você — e não apesar de você.

---

### Perguntas para o Leonardo

1. **Nos seus projetos atuais, você tem um design system suficientemente estruturado para alimentar um desses agentes?** Figma Agent, Figma Make e Claude Design usam seu design system como fonte da verdade. Se ele está parcialmente documentado ou vive nas cabeças da equipe, sua experiência com essas ferramentas vai ser proporcional a essa lacuna.

2. **Como você responderia a um cliente que pergunta: "por que pagar pela consultoria de design se o Google Stitch é de graça?"** Essa pergunta vai aparecer. A resposta que diferencia um PD Sênior de um executor não é sobre ferramenta — é sobre o julgamento que a ferramenta não tem. Você tem essa resposta na ponta da língua?

3. **Dado que design é a única função de produto que não se recuperou dos layoffs segundo o Lenny, o que você acha que está acontecendo no mercado brasileiro de consultoria?** A dinâmica americana pode ou não refletir o que você está vendo nos seus clientes. Se estiver, é sinal de reposicionamento urgente. Se não, é vantagem competitiva temporária.
