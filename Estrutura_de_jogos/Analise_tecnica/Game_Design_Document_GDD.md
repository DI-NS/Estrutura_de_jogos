# Game Design Document (GDD)

## Introdução

O **Game Design Document (GDD)** é a **bíblia do desenvolvimento** de um jogo — o documento central que define visão, mecânicas, sistemas e estrutura antes mesmo da primeira linha de código ser escrita. É onde ideias abstratas se tornam especificações concretas.

## O Que é um GDD?

### Definição

> "O GDD é um documento vivo que comunica a visão completa do jogo para toda a equipe de desenvolvimento, servindo como referência única para decisões de design."

### Propósitos:

1. **Alinhamento de Equipe:** Todos entendem a mesma visão
2. **Referência:** Decisões futuras consultam documento
3. **Comunicação:** Entre designers, programadores, artistas
4. **Planejamento:** Estima escopo e recursos necessários
5. **Pitch:** Apresenta jogo para investidores/publishers

## Estrutura de um GDD

### 1. Visão Geral (Overview)

#### High Concept (1-2 frases)

**O que é o jogo em sua essência?**

**Exemplos:**

- **Portal:** "Puzzle FPS onde você cria portais para resolver quebra-cabeças em laboratório científico"
- **Dark Souls:** "Action RPG brutal onde morrer é aprendizado, não punição"
- **Stardew Valley:** "Simulador de fazenda relaxante com RPG elements e comunidade"

#### Elevator Pitch (1 parágrafo)

**Venda o jogo em 30 segundos.**

**Template:**
```
[Nome do Jogo] é um [gênero] onde você [verbo principal].
O diferencial é [unique selling point].
Público-alvo: [demográfico].
Plataforma: [PC/Console/Mobile].
```

**Exemplo:**
```
"Chrono Nexus" é um roguelike tático onde você manipula o tempo
para vencer batalhas impossíveis. O diferencial é que cada morte
rewinda o tempo 10 segundos, permitindo corrigir erros em tempo real.
Público: jogadores hardcore de 18-35 anos. Plataforma: PC (Steam).
```

#### Referências (Comparações)

**"É como X encontra Y"**

**Exemplos:**
- "Portal = Half-Life meets Puzzles"
- "Hades = Diablo meets Dark Souls com arte de Supergiant"
- "Stardew Valley = Harvest Moon meets Terraria"

### 2. Gameplay e Mecânicas

#### Core Loop

**O que o jogador faz momento a momento?**

**Template:**
```
AÇÃO → OBSTÁCULO → RECOMPENSA → PROGRESSÃO → NOVA AÇÃO
```

**Exemplo (Diablo-like):**
```
Explorar dungeon → Matar mobs → Coletar loot →
Equipar item melhor → Explorar dungeon mais difícil
```

#### Mecânicas Core (Regras)

**Liste todas mecânicas fundamentais.**

**Formato:**
```
Mecânica: [Nome]
Descrição: [Como funciona]
Input: [Botão/ação do jogador]
Output: [Resultado no sistema]
Interação com outras mecânicas: [Como se conecta]
```

**Exemplo:**
```
Mecânica: Pulo Duplo
Descrição: Personagem pode pular uma segunda vez no ar
Input: Pressionar [Espaço] enquanto no ar
Output: Impulso vertical adicional (50% da altura do primeiro pulo)
Cooldown: Só reseta ao tocar o chão
Interação: Combo com Dash permite atravessar gaps longos
```

#### Sistemas Secundários

- Sistema de progressão (XP, levels)
- Economia (moedas, shop)
- Crafting
- Social (multiplayer, guilds)

### 3. Estrutura do Jogo

#### Progressão de Níveis/Fases

**Linear:**
```
Tutorial → Level 1 → Level 2 → Boss 1 →
Level 3 → Level 4 → Boss 2 → Final Boss
```

**Open-World:**
```
Tutorial Area → Open World (zonas de dificuldade variada) →
Objetivos principais (qualquer ordem) → Final área
```

**Roguelike:**
```
Run → Morte → Meta-progressão → Nova Run (procedural)
```

#### Curva de Dificuldade

**Gráfico:**
```
Dificuldade
    ↑         Boss2   Final
    |      /\    /\     /\
    |     /  \  /  \   /  \
    |    /    \/    \ /    \
    |   /      Boss1  \
    |  /              \
    | /Tutorial        \
    +───────────────────────→ Tempo
```

#### Duração Estimada

- **Main Story:** X horas
- **Side Content:** Y horas
- **100% Completion:** Z horas

### 4. Personagens (se aplicável)

#### Protagonista

- **Nome:**
- **Background:**
- **Motivação:**
- **Arco narrativo:**
- **Habilidades únicas:**

#### NPCs Principais

Liste personagens importantes e suas funções.

### 5. Narrativa (se aplicável)

#### Sinopse (3 Atos)

**Ato 1 (Setup):**
- Situação inicial
- Incidente incitante
- Objetivo estabelecido

**Ato 2 (Confrontation):**
- Obstáculos crescentes
- Midpoint twist
- Low point

**Ato 3 (Resolution):**
- Clímax
- Resolução
- Estado final

#### Tom e Atmosfera

- **Tom:** Sério/Cômico/Sombrio/Esperançoso?
- **Atmosfera:** Tensa/Relaxada/Épica?
- **Referências:** Filmes/livros com tom similar

### 6. Arte e Estilo Visual

#### Direção de Arte

- **Estilo:** Realista/Cartoon/Pixel Art/Low Poly?
- **Paleta de Cores:** Primárias, secundárias
- **Iluminação:** Alto contraste/Soft/Neon?
- **Referências:** Concept arts, mood boards

#### UI/UX

- **Estilo de HUD:** Minimalista/Diegético/Elaborado?
- **Menus:** Estrutura e navegação
- **Feedback Visual:** Dano, cura, power-ups

### 7. Áudio

#### Música

- **Estilo Musical:** Orquestral/Eletrônica/Chiptune?
- **Mood:** Épica/Melancólica/Energética?
- **Referências:** Compositores, trilhas similares

#### Sound Design

- **Efeitos Críticos:** Pulo, ataque, dano recebido
- **Áudio Ambiente:** Vento, chuva, NPCs background
- **Audio Cues:** Indicadores sonoros de eventos

### 8. Tecnologia e Plataformas

#### Engine

- **Engine:** Unity/Unreal/Godot/Custom?
- **Justificativa:** Por que esta escolha?

#### Plataformas-Alvo

- PC (Steam, Epic, GOG)
- Consoles (PS5, Xbox, Switch)
- Mobile (iOS, Android)

#### Requisitos Técnicos

- **Mínimos:** Hardware necessário
- **Recomendados:** Para experiência ideal
- **Performance Target:** 60 FPS, resolução

### 9. Monetização (se aplicável)

#### Modelo de Negócio

- **Premium:** Compra única ($X)
- **Free-to-Play:** Microtransações
- **Subscription:** Mensalidade
- **DLC/Expansões:** Conteúdo adicional pago

#### Ética de Monetização

- Evitar pay-to-win
- Cosméticos apenas
- Transparência nos preços

### 10. Marketing e Público

#### Público-Alvo

**Demográfico:**
- Idade: X-Y anos
- Gênero: Todos/Específico
- Localização: Global/Regional

**Psicográfico:**
- Tipo de jogador (Bartle): Achiever/Explorer/Socializer/Killer
- Preferências: Casual/Hardcore
- Jogos similares que jogam

#### USP (Unique Selling Point)

**O que torna este jogo único?**

- Mecânica nunca vista
- Narrativa inovadora
- Arte distintiva
- Tema inexplorado

### 11. Escopo e Cronograma

#### Fases de Desenvolvimento

**Pre-Produção (X meses):**
- Protótipo jogável
- Validação de mecânicas core
- Concept art

**Produção (Y meses):**
- Implementação completa
- Arte final
- Áudio

**Polimento (Z meses):**
- Balanceamento
- Bug fixing
- Playtesting

**Total:** W meses

#### Equipe Necessária

- Designers: X
- Programadores: Y
- Artistas: Z
- Sound Designers: W
- QA: V

### 12. Riscos e Mitigações

#### Riscos Técnicos

- **Risco:** Física de movimento pode não funcionar
- **Mitigação:** Prototipar em 2 semanas, testar early

#### Riscos de Escopo

- **Risco:** Projeto muito ambicioso
- **Mitigação:** Versão "lite" como fallback

#### Riscos de Mercado

- **Risco:** Gênero saturado
- **Mitigação:** Diferencial claro (USP forte)

## Exemplo Prático: GDD Simplificado

### "Shadow Thief" (Exemplo Fictício)

**High Concept:** Stealth puzzle game onde você manipula sombras para se infiltrar.

**Core Loop:**
```
Observar patrões → Criar caminho com sombras →
Infiltrar → Roubar objetivo → Escapar
```

**Mecânicas:**
1. **Shadow Walk:** Teleportar entre sombras conectadas
2. **Shadow Extend:** Aumentar tamanho de sombra com luz
3. **Shadow Decoy:** Criar distração visual

**Progressão:** 30 níveis, dificuldade crescente, boss a cada 10 níveis

**Duração:** 8-12 horas

**Arte:** Low-poly, paleta preto/branco/azul neon

**Plataforma:** PC (Steam)

**Público:** Jogadores de puzzles, fãs de Mark of the Ninja

**Timeline:** 12 meses (solo dev)

## Boas Práticas de GDD

### 1. "Living Document"

GDD **não é gravado em pedra**. Deve evoluir com desenvolvimento.

**Versionamento:**
- GDD v1.0 (Conceito inicial)
- GDD v2.5 (Após protótipo)
- GDD v5.0 (Versão final)

### 2. "Conciso, Não Exaustivo"

**Evite:**
- GDD de 200 páginas que ninguém lê
- Detalhes prematuros (cor exata de cada pixel)

**Prefira:**
- GDD de 20-50 páginas com essencial
- Detalhes adicionados conforme necessário

### 3. "Visual Quando Possível"

- **Mockups** > descrições textuais de UI
- **Flowcharts** > parágrafos sobre progressão
- **Concept art** > "imagine algo épico"

### 4. "Priorize o Core"

**Documento deve responder:**
- Qual é o core loop?
- Por que é divertido?
- O que torna único?

Tudo mais é secundário.

## Erros Comuns

### 1. GDD Muito Detalhado Cedo Demais

**Problema:** Planejar cada detalhe antes de prototipar.

**Resultado:** Desperdício de tempo, pois ideias mudam.

**Solução:** GDD básico → Protótipo → GDD detalhado.

### 2. GDD Que Nunca é Atualizado

**Problema:** Documento criado e esquecido.

**Resultado:** Equipe trabalha com informação desatualizada.

**Solução:** Revisar mensalmente, versionar.

### 3. GDD Sem Visão Clara

**Problema:** Lista mecânicas sem explicar **por quê**.

**Resultado:** Equipe não entende objetivo.

**Solução:** Sempre conectar mecânicas ao "por que é divertido".

## Conclusão

GDD não é burocracia — é **ferramenta de clareza**. Transforma "tenho uma ideia legal" em "aqui está exatamente o que vamos construir e por quê".

**Princípio Final:**

> "Um bom GDD não descreve cada pixel. Descreve a experiência que queremos criar."

---

## Referências

### Templates
- **GDD Template** (Game Design Workshop): http://www.gamedesignworkshop.com/
- **Indie Game GDD Template** (Gamasutra): https://www.gamasutra.com

### Estudos de Caso
- **Double Fine Adventure** (Broken Age) - GDD público: https://www.doublefine.com
- **Mark Brown**. "How to Write a Game Design Document". YouTube, 2019.

### Livros
- **Schell, Jesse**. *The Art of Game Design* (Capítulo sobre documentação). CRC Press, 2019.
- **Rogers, Scott**. *Level Up! The Guide to Great Video Game Design*. Wiley, 2014.

---

**Anterior:** [Dissonância Ludonarrativa](Dissonancia_Ludonarrativa.md)
**Retornar ao:** [Índice Completo](../INDICE_COMPLETO.md)
