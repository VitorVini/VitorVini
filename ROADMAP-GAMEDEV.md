# Roadmap de Migração para GameDev

> **Objetivo principal:** ser capacitado e ter visibilidade para trabalhar em uma empresa de games no exterior (remoto ou relocação).
>
> **Objetivo secundário:** adquirir habilidades para desenvolver jogos próprios (indie/solo dev).
>
> **Perfil base considerado:** desenvolvedor com experiência em **Python, C#, .NET, JavaScript, Node, React, HTML/CSS, MySQL e Git** (conforme `README.md` deste repositório). Esse perfil já dá uma vantagem importante: **C# é a linguagem da Unity**, então parte da curva de programação está vencida.

---

## 1. Estratégia de Carreira (TL;DR)

A melhor forma de chegar a uma vaga internacional **partindo de um perfil web/back-end** é uma trilha em duas ondas:

1. **Onda Unity (curto prazo):** capitalizar o C# que você já sabe, fechar 2 a 4 jogos publicados e entrar em game jams. Isso constrói portfólio rápido e abre as primeiras vagas (mobile, casual, web3, AR/VR, simulação) — o segmento que mais contrata juniores remotos.
2. **Onda Unreal/C++ (médio prazo):** depois que houver portfólio Unity sólido, migrar para **Unreal Engine 5 + C++**. É onde estão os salários e vagas AAA do exterior, e onde existe escassez real de mão de obra (sêniores em C++ ganham mediana > **US$ 165k/ano** nos EUA).

Essa sequência espelha o consenso do mercado em 2026: Unity é a entrada mais rápida e barata; Unreal é o teto salarial e o caminho AAA.[¹][²][³]

**Tempo realista até estar empregável internacionalmente:** **18 a 24 meses** estudando de forma consistente (10 a 15h/semana). É possível encurtar para ~12 meses em regime full-time. Levantamentos do setor mostram que a maioria dos devs gasta **1 a 3 anos** entre começar e a primeira vaga paga.[⁴]

---

## 2. Especialização: escolha um foco até o fim do Ano 1

Tentar ser “generalista absoluto” é o erro mais comum.[⁴] Dentro de programação de games existem trilhas distintas; escolha uma como foco principal:

| Trilha | O que faz | Stack típico | Demanda no exterior |
|---|---|---|---|
| **Gameplay Programmer** | Mecânicas, controle, IA de inimigos, regras de jogo | C#/C++, Unity/Unreal, Blueprints | **Alta** — porta de entrada mais comum |
| **Engine / Tools Programmer** | Ferramentas internas, pipelines, plugins de editor | C++, Python, scripting | Alta, paga muito bem |
| **Graphics / Shader Programmer** | Shaders, render pipelines, otimização visual | C++, HLSL/GLSL, matemática avançada | Alta e escassa, paga muito bem |
| **Network / Multiplayer** | Replicação, servidores autoritativos, anti-cheat | C++, C#, redes | Alta com a explosão de live ops |
| **AI Programmer** | Behavior trees, GOAP, pathfinding, ML | C++, C# | Média-alta |
| **Generalista Indie** | Faz tudo num jogo pequeno | Unity/Godot | Para indie/freelancer e jogos próprios |

**Recomendação para o seu perfil:** começar como **Gameplay Programmer (Unity)** — é onde o C# rende mais e onde estão as vagas de júnior — e ao final do Ano 1 escolher um aprofundamento (gameplay AAA em Unreal, graphics, ou tools).

---

## 3. Cronograma Detalhado (≈ 18–24 meses, 10–15h/semana)

> Os “meses” abaixo são **fases**, não calendário rígido. Se você puder estudar full-time (30h+/semana), comprima cada fase em ~40%. Se conseguir < 8h/semana, expanda em ~50%.

### Fase 0 — Fundamentos faltantes (≈ 4 semanas)

Antes de entrar em engine, fechar lacunas que separam um dev web de um dev de games.

- **Matemática para games (linear algebra, vetores, matrizes, quaternions, trigonometria 2D/3D)**
  - Livro: *Essential Mathematics for Games and Interactive Applications* — Van Verth & Bishop.[⁵]
  - Alternativa gratuita: série **3Blue1Brown — Essence of Linear Algebra** (YouTube).
- **Estruturas de dados e algoritmos focados em jogos** (grids, pathfinding básico, árvores).
- **C# moderno aplicado a games** (eventos, delegates, async básico, ScriptableObjects mentais).

**Entregável:** mini-projeto em C# puro (sem engine) — ex.: simulação 2D de partículas no console ou um pong em SDL/MonoGame, demonstrando vetores e colisão.

---

### Fase 1 — Unity Essencial (≈ 8–12 semanas)

Aqui você entra em produção real. A meta é dominar o **loop de jogo, física, animações, UI e build**.

- **Curso âncora (pago, mas barato em promo):** *Complete C# Unity Game Developer 2D* da GameDev.tv — 4.7/5, mais de 470k alunos, atualizado para Unity 6.[⁶]
- **Curso 3D em sequência:** *Complete C# Unity Game Developer 3D* (mesma escola).
- **Documentação oficial Unity Learn** (gratuita) — pathways “Junior Programmer” e “Creative Core”.
- **Canais YouTube de referência:** Brackeys (arquivo), Code Monkey, Sebastian Lague, Tarodev, Game Maker’s Toolkit (design).

**Entregáveis:**

1. Um clone de jogo clássico polido (ex.: Breakout, Vampire Survivors-like, plataformer 2D).
2. **Publicar no [itch.io](https://itch.io) com página profissional** (capa, gif, descrição em inglês).

---

### Fase 2 — Padrões, arquitetura e produção (≈ 8–12 semanas)

Esta fase é o que separa um dev hobbyista de um dev empregável. Se você pular ela, seu portfólio parecerá amador.

- **Livro obrigatório (gratuito online):** *Game Programming Patterns* — Robert Nystrom.[⁷] Implementar pelo menos: Component, Observer, State, Object Pool, Service Locator, Update Method, Game Loop.
- **Livro complementar:** *Game Programming Algorithms and Techniques* — Sanjay Madhav.[⁸]
- **Profiler, otimização e build pipeline** na Unity (Addressables, AssetBundles, IL2CPP).
- **Versionamento profissional**: Git LFS, Plastic SCM ou Perforce básicos (estúdios usam isso).
- **Soft skills técnicas**: Trello/Jira, scrum básico, escrita de game design document (GDD) curto.

**Entregável:** refatorar o jogo da Fase 1 aplicando 3 padrões e documentar a arquitetura num `ARCHITECTURE.md` no GitHub.

---

### Fase 3 — Primeiro projeto-portfólio + Game Jams (≈ 12 semanas)

Tudo aqui é construir **prova social** e portfólio em inglês.

- **Game jams obrigatórias** (todas internacionais, em inglês):
  - **Global Game Jam** (anual, ~48h, presencial/híbrida).[⁹]
  - **Ludum Dare** (3x ao ano, online, ~72h).[⁹]
  - **GMTK Game Jam** (anual, online).
  - **Brackeys Game Jam** (semestral, gigante, alto feedback).
- **Meta:** participar de **3 a 4 jams** nessa fase. Em cada uma, terminar e publicar.
- **Projeto-portfólio “médio”:** um jogo de 1 a 2 meses de produção com escopo enxuto, multiplataforma (PC + WebGL), com trailer de 30–60s no YouTube.

**Entregáveis ao fim da fase:**

- 4 a 6 jogos no `itch.io`.
- 1 trailer no YouTube.
- `README` de cada repositório no GitHub em **inglês**, com gifs e link jogável.
- Perfil **LinkedIn em inglês** com headline “Game Developer | Unity | C#” e os jogos linkados.

---

### Fase 4 — C++ e Unreal Engine 5 (≈ 16–20 semanas)

Agora você abre a porta para AAA e para os salários top do exterior. Unreal é escrito em C++ e estúdios AAA contratam quase exclusivamente C++ para sistemas e engine.[³]

- **C++ moderno (C++17/20)**:
  - *A Tour of C++* — Bjarne Stroustrup (livro curto, oficial).
  - **learncpp.com** (gratuito, referência da comunidade).
  - Foco em RAII, smart pointers, templates básicos, STL, undefined behavior.
- **Unreal Engine 5**:
  - Curso âncora: *Unreal Engine 5 C++ The Ultimate Game Developer Course* (Udemy).[¹⁰]
  - Documentação oficial Epic + **Unreal Online Learning** (gratuito).
  - Dominar: Blueprints + C++ híbrido, Gameplay Ability System (GAS) ao menos básico, replication, Niagara, Lumen/Nanite no nível de uso.
- **Especialização Coursera:** *Unreal Engine Advanced Gameplay & AI Mastery* (opcional, certificado).[¹¹]

**Entregável:** um protótipo Unreal de 4 a 8 semanas demonstrando **gameplay programado em C++**, não só Blueprints. Ex.: third-person action com sistema de habilidades, IA de inimigos com Behavior Tree, e um sistema próprio em C++ (inventário, dano, etc.).

---

### Fase 5 — Projeto-portfólio “vertical slice” (≈ 12–16 semanas)

A peça que vai ser o seu **cartão de visita** em entrevistas internacionais.

- Escolha **um único jogo polido** de 10 a 20 minutos de gameplay (vertical slice).
- Trabalhe sozinho ou monte um **time pequeno** (artista + sound designer encontrados em [Work With Indies](https://www.workwithindies.com/) e em servidores Discord como **GameDev League**, **r/gamedev** Discord).[¹²]
- Publique demo no **itch.io** e, se possível, **Steam Next Fest** com página de loja.
- Trailer profissional (1 a 2 min), capturas em 4K, devlog de 3 a 5 episódios no YouTube.

**Entregáveis:**

- Vertical slice jogável.
- Vídeo *“Programming Showcase”* no YouTube/LinkedIn explicando 1 sistema técnico em inglês (legendado).
- Site/portfólio próprio (GitHub Pages ou domínio simples) com: bio em inglês, lista de jogos, código relevante, contato.

---

### Fase 6 — Aplicação ativa e networking (≈ 8–12 semanas, depois contínuo)

Vagas de games são **caçadas, não esperadas**. Trate isso como projeto.

- **Inglês profissional:** atingir **B2/C1**. Pratique entrevistas técnicas em inglês com plataformas como **Pramp** ou **Interviewing.io**. Inglês funcional é requisito explícito para vagas internacionais.[¹³]
- **Job boards específicos de games (use estes, não LinkedIn genérico):**
  - **[Hitmarker](https://hitmarker.net/)** — maior board do setor, com filtro “Remote”.[¹⁴]
  - **[GameJobs.co](https://gamejobs.co/)** — 5k+ vagas, perfil para empresas te encontrarem.[¹⁴]
  - **[Work With Indies](https://www.workwithindies.com/)** — focado em indie/remoto.[¹⁴]
  - **[RemoteGameJobs](https://remotegamejobs.com/)**, **[GameDevJobs](https://gamedevjobs.com)**.
- **Networking real:**
  - Twitter/X **#gamedev**, **#screenshotsaturday**, **#indiedev**.
  - Discord: **GameDev League**, **GameDev.tv**, **Unreal Slackers**, **r/gamedev**.
  - Conferências: **GDC** (San Francisco, março), **Devcom/Gamescom** (Colônia, agosto), **BIG Festival** (Brasil, junho).
  - LinkedIn: postar 1 devlog/projeto por semana, comentar em recrutadores de estúdios.
- **Modalidade de contratação esperada (Brasil → exterior remoto):** majoritariamente **PJ** com invoices internacionais; alternativas via **EOR** como **Deel** e **Remote** (CLT formal patrocinado pela empresa).[¹⁵] Estados Unidos concentra ~85% das vagas, com salário médio de dev em torno de **US$ 110k/ano**.[¹⁵]

**KPIs desta fase:**

- 30+ aplicações por mês nos boards específicos.
- 2 a 3 conversas de networking por semana (LinkedIn / Discord).
- 1 contribuição open-source ou plugin público (Unity Asset Store / Unreal Marketplace gratuito).

---

## 4. Cronograma compactado em uma tabela

| Fase | Foco | Duração (10–15h/sem) | Entregável-chave |
|---|---|---|---|
| 0 | Matemática + C# para games | 4 sem | Mini-projeto sem engine |
| 1 | Unity 2D/3D essencial | 8–12 sem | 1º jogo publicado no itch.io |
| 2 | Padrões + arquitetura | 8–12 sem | Refactor + ARCHITECTURE.md |
| 3 | Game jams + projeto médio | 12 sem | 4–6 jogos + trailer |
| 4 | C++ + Unreal Engine 5 | 16–20 sem | Protótipo UE5 em C++ |
| 5 | Vertical slice de portfólio | 12–16 sem | Demo polida + site |
| 6 | Aplicações + networking | 8–12 sem (e contínuo) | 30+ aplicações/mês |

**Total ponta a ponta:** ~**70 a 90 semanas** (≈ 16–22 meses), compatível com o intervalo de 1 a 3 anos típico do setor.[⁴]

---

## 5. Stack-resumo do que você precisa dominar

**Linguagens:** C# (sólido) + C++ moderno (intermediário) + scripting Python para tools.

**Engines:** Unity 6 (proficiente) + Unreal Engine 5 (intermediário-avançado em uma área).

**Matemática/CS:** linear algebra, quaternions, ECS, profiling, alocação de memória, multithreading básico.

**Ferramentas:** Git + Git LFS, Perforce (familiaridade), Jira/Trello, Blender básico (para mexer em assets, não modelar do zero), Photoshop/Krita básico, FMOD/Wwise (familiaridade).

**Soft skills:** inglês B2/C1, escrita técnica, dar/receber feedback, escopo realista (a habilidade mais subestimada — saber **cortar** é o que entrega projetos).

**Portfólio mínimo viável para vaga internacional:** 1 vertical slice forte + 3 a 5 jogos menores publicados + 1 vídeo técnico em inglês + LinkedIn ativo + GitHub organizado.

---

## 6. Erros comuns a evitar

1. **Ficar trocando de engine.** Termine um ciclo Unity inteiro antes de ir para Unreal.
2. **Projetos infinitos.** “MMO de 5 anos” mata carreira. Escopo de cada projeto: o que cabe em 1 a 3 meses.
3. **Só Blueprints em Unreal.** Vagas pedem **C++**. Blueprint puro é tratado como nível designer, não programador.
4. **Portfólio em português / sem vídeo.** Recrutador internacional não vai instalar build. Precisa de gif e vídeo.
5. **Não participar de jams.** Jam = prova de que você termina. Pesa muito em entrevista.[⁹]
6. **Negligenciar inglês.** Você pode ser bom tecnicamente e ser cortado por causa do inglês na primeira call.

---

## 7. Fontes e referências

1. *2026 Unity Game Development Report* — unity.com.
2. *C++ or C# for Game Development: Unity vs Unreal Engine in 2026* — bswen.
3. *C++ \[2026]: Is It Still Worth Learning?* — precisionaiacademy; *Unreal Engine Developer Career Path 2026* — Jobicy.
4. *How to Get Into Game Development: Complete Roadmap 2026* — Progamerleague; *2026 How To Become A Game Developer* — Research.com.
5. *Essential Mathematics for Games and Interactive Applications* — Van Verth & Bishop (Routledge).
6. *Complete C# Unity Game Developer 2D* — GameDev.tv / Udemy.
7. *Game Programming Patterns* — Robert Nystrom (gratuito em [gameprogrammingpatterns.com](https://gameprogrammingpatterns.com/)).
8. *Game Programming Algorithms and Techniques* — Sanjay Madhav.
9. Global Game Jam 2026; Ludum Dare; portfólios de Allen Lambert e Wyatt Cheng.
10. *Unreal Engine 5 C++ The Ultimate Game Developer Course* — Udemy.
11. *Unreal Engine Advanced Gameplay & AI Mastery* — Coursera.
12. Work With Indies — workwithindies.com.
13. *Como construir uma carreira internacional em games sem sair do Brasil* — Negócios e Games.
14. Hitmarker; GameJobs.co; Work With Indies (job boards).
15. *Visto e tributação para brasileiros em vagas remotas* — BoostMatches; *Trabalho Remoto Exterior* — Prepara.

---

## 8. Próximos 30 dias (plano de ação imediato)

- [ ] Criar conta no **itch.io**, **GitHub Pages** (portfólio) e atualizar **LinkedIn em inglês**.
- [ ] Instalar **Unity 6 LTS** e **Rider** (ou VS Code com C# Dev Kit).
- [ ] Começar curso GameDev.tv 2D + ler 1 capítulo/semana de *Game Programming Patterns*.
- [ ] Inscrever-se na próxima **Ludum Dare** ou **Brackeys Jam**.
- [ ] Postar **1 devlog curto por semana** (LinkedIn + Twitter/X em inglês).
- [ ] Marcar no calendário: **GDC 2027** (março) como meta de networking presencial ou via talks gratuitas no GDC Vault.
