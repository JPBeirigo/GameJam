# Technical Design Document
## Guild Connections — MVP Web v3.0
### Stack: HTML + CSS + JavaScript (arquivo único)

---

## Índice

1. [Stack e Decisões Técnicas](#1-stack-e-decisões-técnicas)
2. [Estrutura do Projeto](#2-estrutura-do-projeto)
3. [Arquitetura Geral](#3-arquitetura-geral)
4. [Estado Global do Jogo](#4-estado-global-do-jogo)
5. [Dados Estáticos](#5-dados-estáticos)
6. [Módulos de Lógica](#6-módulos-de-lógica)
7. [Sistema de Telas (Roteamento)](#7-sistema-de-telas-roteamento)
8. [Telas — Especificação Detalhada](#8-telas--especificação-detalhada)
9. [Sistemas de Jogo — Implementação](#9-sistemas-de-jogo--implementação)
10. [Estética e CSS](#10-estética-e-css)
11. [Changelog v3.0](#11-changelog-v30)
12. [Checklist Completo](#12-checklist-completo)

---

## 1. Stack e Decisões Técnicas

| Decisão | Escolha | Motivo |
|---------|---------|--------|
| Linguagem | JavaScript (ES6+) | Sem transpile, roda direto no browser |
| Markup | HTML5 semântico | Manipulação via DOM API nativa |
| Estilo | CSS3 com variáveis | Theming centralizado, sem pré-processador |
| Estrutura | Arquivo único `index.html` | Deploy trivial no itch.io / GitHub Pages |
| Estado | Objeto JS global (`gameState`) | Simples, previsível, sem reatividade |
| Persistência | — | MVP não usa localStorage |
| Dependências externas | Zero | Sem npm, sem build step |
| Fontes | Google Fonts via CDN | `@import` no CSS, sem instalação |
| Ícones | Unicode / emoji | Sem biblioteca necessária |

**Estrutura do arquivo único:**
```
index.html
  └── <head>
        └── <style> ... todo o CSS ... </style>
  └── <body>
        └── <div id="app"> ... renderizado por JS ... </div>
        └── <script> ... todo o JS ... </script>
```

---

## 2. Estrutura do Projeto

```
guild-connections/
└── index.html          ← o jogo inteiro (~3800 linhas)
```

Para desenvolvimento: abrir com Live Server (VS Code) ou `python -m http.server`.
Para deploy: arrastar `index.html` para itch.io ou commitar no GitHub Pages.

---

## 3. Arquitetura Geral

O jogo segue o padrão **State → Render → Event → Update State → Render**.

```
┌─────────────────────────────────────────────────┐
│                   gameState                      │  ← fonte única da verdade
└────────────────────┬────────────────────────────┘
                     │ lido por
        ┌────────────▼────────────┐
        │      renderScreen()     │  ← monta o HTML da tela atual
        └────────────┬────────────┘
                     │ produz
        ┌────────────▼────────────┐
        │    DOM (#app)           │  ← o que o jogador vê
        └────────────┬────────────┘
                     │ eventos (click via delegation)
        ┌────────────▼────────────┐
        │    handlers de evento   │  ← funções que alteram gameState
        └────────────┬────────────┘
                     │ chamam
        ┌────────────▼────────────┐
        │    lógica de jogo       │  ← cálculos puros (sem DOM)
        └─────────────────────────┘
```

**Regra de ouro:** funções de lógica nunca tocam no DOM. Funções de render nunca alteram o estado.

Event delegation: um único listener em `#app` captura todos os cliques via `data-action` e `data-id`.

---

## 4. Estado Global do Jogo

```javascript
let gameState = {
  // ── Meta ──────────────────────────────────────────────────────
  screen: 'TITLE',              // tela atual (ver §7)
  round: 1,                     // rodada atual (1–10)
  gold: 180,                    // ouro disponível
  reputation: 0,                // reputação da guilda (−∞ a +∞)
  finalBossType: null,          // sorteado no início: 'LICH' | 'DRAGON' | 'COURT'

  // ── Roster da guilda ──────────────────────────────────────────
  roster: [],                   // aventureiros contratados (objetos Adventurer)
  rosterSlots: 8,               // capacidade atual (8 inicial, até 10)
  adventurerPool: [],           // pool completo de aventureiros disponíveis
  tavern: [],                   // aventureiros visíveis na taverna (rotaciona)

  // ── Missões ───────────────────────────────────────────────────
  availableMissions: [],        // missões do quadro desta rodada
  acceptedMissions: [],         // [{ mission, partyIds }] — aceitas, aguardando execução
  currentMission: null,         // missão sendo configurada (tela PARTY)
  selectedParty: [],            // IDs selecionados para currentMission

  // ── Execução ──────────────────────────────────────────────────
  resultsQueue: [],             // [MissionResult] — resultados após executar a rodada
  currentResultIndex: 0,        // índice da tela RESULT
  lastRefusedSummary: null,     // { count, repChange } — missões recusadas na última exec.

  // ── Sistemas Novos (v3.0) ─────────────────────────────────────
  pendingLevelUps: [],          // IDs de aventureiros que subiram de nível
  pendingMissionEvent: null,    // evento interativo durante missão
  rescueMissions: [],           // missões de resgate de capturados
  emergencyVolunteers: 0,       // quantos voluntários gratuitos apareceram no round 10
  connections: {},              // ver §4.2
};
```

### 4.1 Objeto Adventurer (instância no roster)

```javascript
{
  id: 'adv_1',              // ID único gerado no initGame
  templateId: 'tpl_warrior_1',
  name: 'Edra Ferrocinza',
  class: 'WARRIOR',         // 'WARRIOR'|'ROGUE'|'MAGE'|'CLERIC'
  level: 1,                 // 1 | 2 | 3
  xp: 0,
  status: 'HEALTHY',        // 'HEALTHY'|'INJURED'|'TRAUMATIZED'|'DEAD'|'CAPTURED'
  injuredRoundsLeft: 0,     // contador de rodadas até recuperar
  capturedRound: null,      // rodada em que foi capturado (se CAPTURED)
  attributes: {
    strength:   3,
    agility:    2,
    wisdom:     1,
    charisma:   2,
    endurance:  3,
  },
  hireCost: 60,             // custo base por nível (modificado por reputação ao pagar)
  portrait: '⚔️',
  trait: 'BRAVE',
  pendingAttributeChoice: false, // true quando sobe de nível e aguarda escolha
}
```

### 4.2 Estrutura de Conexão

```javascript
connections: {
  "adv_1|adv_3": {
    type: 'FRIENDSHIP',   // 'CAMARADAGEM'|'RIVALRY'|'FRIENDSHIP'|'ROMANCE'|'MENTOR'|'DISTRUST'
    missionsTogether: 5,
    successStreak: 3,     // sucessos consecutivos
    failStreak: 0,        // falhas consecutivas
  }
}
// Chave: IDs ordenados alfabeticamente separados por '|'
```

**Tipos de Conexão e Evolução:**
- **CAMARADAGEM** → FRIENDSHIP (3+ sucessos seguidos ou 5+ missões)
- **CAMARADAGEM** → DISTRUST (2+ falhas consecutivas)
- **FRIENDSHIP** → ROMANCE (5% após 6+ missões, raro)
- **FRIENDSHIP** → RIVALRY (3+ falhas consecutivas)
- **DISTRUST** → RIVALRY (2+ falhas adicionais)
- **DISTRUST** → CAMARADAGEM (2+ sucessos consecutivos, reconciliação)
- **CAMARADAGEM** → MENTOR (nível 3 + nível 1, após 3+ missões)

### 4.3 Objeto MissionResult

```javascript
{
  outcome: 'FULL_SUCCESS',    // | 'PARTIAL_SUCCESS' | 'FAILURE' | 'CATASTROPHIC'
  chance: 65,                 // chance calculada (%)
  roll: 42,                   // dado rolado (1–100)
  goldRaw: 70,                // ouro base antes do modificador de reputação
  goldEarned: 74,             // ouro efetivamente creditado
  goldBonusFromRep: 4,        // diferença (goldEarned − goldRaw)
  xpGained: 45,
  events: ['A missão foi um sucesso absoluto.', '💙 Edra e Sable compartilharam...'],
  casualties: [
    { id: 'adv_2', name: 'Sable', portrait: '🗡️', newStatus: 'INJURED' }
  ],
  levelUps: ['Edra Ferrocinza'],
  mission: { /* objeto da missão */ },
  repChange: {
    delta: 1,
    oldTier: { key: 'NEUTRAL', label: 'Neutra', ... },
    newTier: { key: 'LIKED',   label: 'Bem-vista', ... },
    tierChanged: true,
  },
  aborted: false,
  interactiveResult: {        // resultado de evento interativo (se ocorreu)
    events: [],
    casualties: [],
    bonusGold: 0,
    connectionBoost: 1,
  }
}
```

### 4.4 Objeto Interactive Event

```javascript
pendingMissionEvent: {
  mission: { /* missão atual */ },
  partyIds: ['adv_1', 'adv_3'],
  event: {
    description: '💥 Kael caiu em uma armadilha! Thorn pode salvá-lo...',
    choices: [
      {
        label: 'Thorn salva Kael',
        effect: 'RESCUE',
        victimId: 'adv_1',
        rescuerId: 'adv_3',
      },
      {
        label: 'Deixar Kael se virar sozinho',
        effect: 'ABANDON',
        victimId: 'adv_1',
        rescuerId: 'adv_3',
      }
    ]
  }
}
```

---

## 5. Dados Estáticos

### 5.1 DATA.adventurers — Templates (16 aventureiros)

**4 Guerreiros:**
- Edra Ferrocinza (Nv1, BRAVE)
- Thorn Quebrapedra (Nv2, STUBBORN)
- Kael Machado (Nv1, AGGRESSIVE)
- Brigid Escudoforte (Nv1, PROTECTIVE)

**4 Ladinos:**
- Sable Passosuave (Nv1, CUNNING)
- Nim Sombrafina (Nv2, CAUTIOUS)
- Ryn Fugaz (Nv1, GREEDY)
- Vex Silente (Nv1, PARANOID)

**4 Magos:**
- Vael Cinzacéleste (Nv1, CURIOUS)
- Orel o Cinzento (Nv2, METHODICAL)
- Lyra Flama (Nv1, IMPULSIVE)
- Zephir Arcano (Nv1, ARROGANT)

**4 Clérigos:**
- Serra Luzbranda (Nv1, COMPASSIONATE)
- Davan Pedrafé (Nv2, STOIC)
- Mira Alvorecer (Nv1, OPTIMISTIC)
- Theron Justo (Nv1, RIGHTEOUS)

**Roster inicial:** 4 aventureiros (1 de cada classe, todos nível 1)
**Taverna:** Rotaciona 4-6 aleatórios do pool a cada rodada

### 5.2 DATA.missions — Pool de Missões (23 missões)

**9 EASY** (difficultyMod: 0)
- Caverna dos Goblin, Pergaminho Roubado, Aprendiz Perdido
- Colheita de Ervas Raras, Gato da Baronesa, Quebra-Quebra na Taverna

**9 MEDIUM** (difficultyMod: 10)
- Ruína do Estudioso, Escolta do Comboio, Segredo do Nobre
- Solar Assombrado, Criatura do Rio, Rede de Contrabando

**9 HARD** (difficultyMod: 22)
- Mina Amaldiçoada, Biblioteca Proibida
- Ritual Proibido, Senhor da Guerra, Roubo no Palácio

**3 LEGENDARY** (difficultyMod: 50) — Missão Final
- A Lich Esquecida (foco Sabedoria/Resistência)
- O Dragão das Cinzas (foco Força/Resistência)
- A Conspiração da Corte (foco Carisma/Sabedoria)

**Missões de Resgate** (geradas dinamicamente)
- Criadas automaticamente quando há aventureiros CAPTURED
- Dificuldade MEDIUM (mod 15)
- Sem recompensa de ouro, apenas recuperar o companheiro

### 5.3 DATA.config — Configuração

```javascript
hireCostByLevel: { 1: 60, 2: 140, 3: 250 },
xpToLevel:       { 1: 60, 2: 150 },
xpRewardByResult: {
  FULL_SUCCESS: 45, PARTIAL_SUCCESS: 45, FAILURE: 10, CATASTROPHIC: 0,
},
maxSuccessChance: 85,
partialThreshold: 15,
failThreshold: 40,

// ── Economia Expandida ──────────────────────────────────────
rosterStartingSlots: 8,
rosterMaxSlots: 10,
rosterSlotCosts: [200, 350],
clinicHealCost: 60,
clinicTraumaCost: 100,
missionRerollCost: 50,
informantInfoCost: 70,
informantDifficultyReduction: 10,

// ── Reputação da Guilda ─────────────────────────────────────
reputationTiers: [
  { key: 'DISGRACED', minRep: -999, label: 'Em desgraça',  goldMod: 0.85, costMod: 1.30 },
  { key: 'INFAMOUS',  minRep: -8,   label: 'Infame',       goldMod: 0.90, costMod: 1.20 },
  { key: 'DISLIKED',  minRep: -4,   label: 'Mal-vista',    goldMod: 0.95, costMod: 1.10 },
  { key: 'NEUTRAL',   minRep:  0,   label: 'Neutra',       goldMod: 1.00, costMod: 1.00 },
  { key: 'LIKED',     minRep:  4,   label: 'Bem-vista',    goldMod: 1.05, costMod: 1.00 },
  { key: 'FAMOUS',    minRep:  8,   label: 'Famosa',       goldMod: 1.15, costMod: 0.90 },
  { key: 'LEGENDARY', minRep: 12,   label: 'Lendária',     goldMod: 1.25, costMod: 0.85 },
],

// ── Conexões ────────────────────────────────────────────────
connectionBonusByType: {
  CAMARADAGEM: 5,
  RIVALRY: -5,
  FRIENDSHIP: 10,
  ROMANCE: 15,
  MENTOR: 8,
  DISTRUST: -8,
},

classSynergies: [
  { classes: ['WARRIOR', 'CLERIC'], bonus: 5, deathProtection: true },
  { classes: ['MAGE', 'ROGUE'], bonus: 5, missionTypes: ['INFILTRATION', 'ARTIFACT'] },
  { classes: ['WARRIOR', 'WARRIOR'], bonus: 5, missionTypes: ['DUNGEON'] },
  { classes: ['MAGE', 'CLERIC'], bonus: 4, missionTypes: ['ARTIFACT'] },
],

missionPoolByRound: {
  1:  ['EASY','EASY','MEDIUM'],
  2:  ['EASY','EASY','MEDIUM'],
  3:  ['EASY','MEDIUM','MEDIUM'],
  4:  ['EASY','MEDIUM','MEDIUM'],
  5:  ['MEDIUM','MEDIUM','HARD'],
  6:  ['MEDIUM','MEDIUM','HARD'],
  7:  ['MEDIUM','HARD','HARD'],
  8:  ['MEDIUM','HARD','HARD'],
  9:  ['HARD','HARD','HARD'],
  10: ['LEGENDARY'],
},
```

---

## 6. Módulos de Lógica

### 6.1 Sistema de Chance de Sucesso

```javascript
function calculateSuccessChance(mission, partyIds) {
  const party = partyIds.map(id => gameState.roster.find(a => a.id === id));
  
  const primarySum   = party.reduce((s, a) => s + getEffectiveAttr(a, mission.primaryAttr), 0);
  const secondarySum = party.reduce((s, a) => s + getEffectiveAttr(a, mission.secondaryAttr), 0);
  
  // Multiplicadores: 6× primário, 3× secundário
  let chance = (primarySum * 6) + (secondarySum * 3) - mission.difficultyMod;
  
  // Penalidades de status
  chance -= injuredCount * 8;
  chance -= traumatizedCount * 5;
  
  // Bônus de conexões
  for each pair in party:
    conn = getConnection(id1, id2);
    chance += connectionBonusByType[conn.type];
  
  // Sinergias de classe
  for each synergy in classSynergies:
    if party has required classes:
      chance += synergy.bonus;
  
  return Math.max(0, Math.min(85, chance));
}
```

### 6.2 Sistema de Eventos Interativos

```javascript
function generateInteractiveEvent(mission, party, outcome) {
  // 30% de chance em PARTIAL_SUCCESS ou FAILURE
  if (outcome === 'FULL_SUCCESS' || Math.random() > 0.30) return null;
  if (party.length < 2) return null;
  
  // 4 tipos de eventos:
  // - TRAP_RESCUE: armadilha, salvar ou abandonar
  // - SPLIT_DECISION: divergência de opinião
  // - TREASURE_OR_SAFETY: risco vs segurança
  // - ENEMY_AMBUSH: lutar ou fugir
  
  return {
    description: '...',
    choices: [
      { label: '...', effect: 'RESCUE', victimId, rescuerId },
      { label: '...', effect: 'ABANDON', victimId, rescuerId }
    ]
  };
}

function resolveInteractiveChoice(choice, mission, party) {
  switch (choice.effect) {
    case 'RESCUE':
      // Rescuer fica INJURED, +2 connectionBoost
      break;
    case 'ABANDON':
      // Victim 15% CAPTURED ou 85% INJURED, -1 connectionBoost
      break;
    case 'TAKE_TREASURE':
      // 50% +30% ouro / 50% alguém INJURED
      break;
    // ... outros efeitos
  }
  return { events, casualties, bonusGold, connectionBoost };
}
```

### 6.3 Sistema de Captura e Resgate

```javascript
function applyStatus(adv, status) {
  if (adv.status === 'DEAD') return;
  adv.status = status;
  
  if (status === 'INJURED') adv.injuredRoundsLeft = 2;
  if (status === 'CAPTURED') {
    adv.capturedRound = gameState.round;
    adv.injuredRoundsLeft = 0;
  }
}

// Em advanceRound()
function generateRescueMissions() {
  const captured = gameState.roster.filter(a => a.status === 'CAPTURED');
  captured.forEach(adv => {
    const rescueMission = {
      id: `msn_rescue_${adv.id}`,
      name: `Resgate: ${adv.name}`,
      difficulty: 'MEDIUM',
      difficultyMod: 15,
      reward: { gold: 0 },
      isRescue: true,
      capturedId: adv.id,
    };
    gameState.availableMissions.push(rescueMission);
  });
}

// Em resolveMission()
if (mission.isRescue) {
  const capturedAdv = gameState.roster.find(a => a.id === mission.capturedId);
  
  if (outcome === 'FULL_SUCCESS' || outcome === 'PARTIAL_SUCCESS') {
    capturedAdv.status = 'HEALTHY';
    delete capturedAdv.capturedRound;
    events.push(`🎉 ${capturedAdv.name} foi resgatado!`);
    // +connectionBoost para todos os rescuers
  } else if (outcome === 'CATASTROPHIC') {
    // 30% chance do capturado morrer
  }
}
```

### 6.4 Sistema de Conexões Expandido

```javascript
function updateConnection(id1, id2, outcome) {
  const key = connectionKey(id1, id2);
  if (!gameState.connections[key]) {
    gameState.connections[key] = { 
      type: 'CAMARADAGEM', 
      missionsTogether: 0,
      successStreak: 0,
      failStreak: 0
    };
  }
  
  const conn = gameState.connections[key];
  conn.missionsTogether++;
  
  // Atualiza streaks
  if (outcome === 'FULL_SUCCESS' || outcome === 'PARTIAL_SUCCESS') {
    conn.successStreak++;
    conn.failStreak = 0;
  } else {
    conn.failStreak++;
    conn.successStreak = 0;
  }
  
  // Evolução de relações (ver lógica completa no código)
}

function generateConnectionNarrative(adv1, adv2, oldType, newType, outcome) {
  const narratives = {
    'CAMARADAGEM->FRIENDSHIP': [
      '💙 Durante a missão, ${name1} salvou ${name2} de um golpe fatal...',
      // ... múltiplas variações
    ],
    'FRIENDSHIP->ROMANCE': [
      '💕 No silêncio após a batalha, ${name1} e ${name2}...',
    ],
    // ... todos os tipos de transição
  };
  
  return pickRandom(narratives[`${oldType}->${newType}`]);
}
```

### 6.5 Sistema de Level Up com Escolha

```javascript
function checkLevelUp(adv) {
  const threshold = DATA.config.xpToLevel[adv.level];
  if (threshold && adv.xp >= threshold && adv.level < 3) {
    adv.level++;
    adv.hireCost = DATA.config.hireCostByLevel[adv.level];
    adv.pendingAttributeChoice = true; // Marca para escolha
    return true;
  }
  return false;
}

function chooseAttribute(advId, attribute) {
  const adv = gameState.roster.find(a => a.id === advId);
  if (!adv || !adv.pendingAttributeChoice) return false;
  
  adv.attributes[attribute] = Math.min(5, adv.attributes[attribute] + 1);
  delete adv.pendingAttributeChoice;
  gameState.pendingLevelUps = gameState.pendingLevelUps.filter(id => id !== advId);
  
  return true;
}
```

### 6.6 Sistema de Reputação

```javascript
function getReputationTier() {
  const tiers = DATA.config.reputationTiers;
  for (let i = tiers.length - 1; i >= 0; i--) {
    if (gameState.reputation >= tiers[i].minRep) return tiers[i];
  }
  return tiers[0];
}

function applyCostMod(baseCost) {
  return Math.round(baseCost * getReputationTier().costMod);
}

function applyGoldMod(baseGold) {
  return Math.round(baseGold * getReputationTier().goldMod);
}

function changeReputation(delta) {
  const oldTier = getReputationTier();
  gameState.reputation += delta;
  const newTier = getReputationTier();
  return { delta, oldTier, newTier, tierChanged: oldTier.key !== newTier.key };
}

// Penalidades:
// -1 por missão recusada
// -1 por falha normal
// 0 por sucesso parcial
// +1 por sucesso total
```

### 6.7 Rotação da Taverna

```javascript
function refreshTavern() {
  const available = gameState.adventurerPool.filter(a => 
    !gameState.roster.find(r => r.id === a.id)
  );
  
  if (available.length === 0) {
    gameState.tavern = [];
    return;
  }
  
  const tavernSize = Math.min(Math.floor(Math.random() * 3) + 4, available.length);
  const shuffled = [...available].sort(() => Math.random() - 0.5);
  gameState.tavern = shuffled.slice(0, tavernSize);
}

// Chamado em advanceRound() - taverna muda a cada rodada
```

---

## 7. Sistema de Telas (Roteamento)

```javascript
const SCREENS = {
  TITLE:           renderTitle,
  GUILD:           renderGuild,
  TAVERN:          renderTavern,
  SERVICES:        renderServices,
  MISSIONS:        renderMissions,
  PARTY:           renderParty,
  MISSION_GO:      renderMissionGo,
  MISSION_EVENT:   renderMissionEvent,     // ← NOVO v3.0
  RESULT:          renderResult,
  LEVEL_UP_CHOICE: renderLevelUpChoice,
  GAME_OVER:       renderGameOver,
};
```

**Fluxo de jogo expandido:**
```
TITLE
  ↓
GUILD (hub principal)
  ↓ aceita missões
MISSIONS → PARTY → MISSION_GO
  ↓ evento interativo?
MISSION_EVENT (escolha do jogador)
  ↓
RESULT → RESULT (múltiplos) → LEVEL_UP_CHOICE (se houver)
  ↓
GUILD (próxima rodada)
  ⋮ (10 rodadas)
  ↓
GAME_OVER
```

---

## 8. Telas — Especificação Detalhada

### 8.1 TITLE
- Logo, botão "Iniciar Jogo"
- Sorteia tipo de boss final

### 8.2 GUILD (Hub Principal)
- HUD com rodada, ouro, reputação (colorida por tier), roster/slots
- Grid de aventureiros do roster
- Lista de missões aceitas (com opção de cancelar)
- Painel de vínculos (6 tipos com ícones)
- Aviso de missões a serem recusadas (se houver)
- Botões: Taverna, Serviços, Quadro de Missões, Executar Rodada

**Aventureiros CAPTURED aparecem no roster mas não podem ser selecionados**

### 8.3 TAVERN
- 4-6 aventureiros disponíveis (rotaciona cada rodada)
- Custos modificados por reputação (com indicador visual)
- Botão de contratar (desabilitado se roster cheio)

### 8.4 SERVICES
- **Clínica**: Curar feridos (60) ou traumatizados (100)
- **Informante**: Investigar missão (-10 dificuldade, 70 ouro)
- **Expansão**: Aumentar slots do roster (200/350 ouro)
- Todos custos modificados por reputação

### 8.5 MISSIONS
- Cards de missões disponíveis (3 normais + missões de resgate se houver)
- Missões de resgate destacadas com ícone 🆘
- Botão 🔄 para re-rolar missão (50 ouro)
- Badge "🗞 informada" se investigada
- Clicar em missão → PARTY

### 8.6 PARTY (Seleção de Grupo)
- Grid de aventureiros disponíveis (não mortos, não feridos, não capturados, não alocados)
- Preview ao vivo:
  - Chance de sucesso (colorida)
  - Sinergias ativas
  - Conexões entre membros
  - Penalidades (feridos/traumatizados)
  - Custo total
- Botões: Voltar, Aceitar Missão

### 8.7 MISSION_GO
- Nome da missão
- Descrição narrativa breve
- Animação de dado girando
- Delay 2s → auto-transição

**Se evento interativo for gerado → MISSION_EVENT**
**Senão → RESULT**

### 8.8 MISSION_EVENT ⭐ (NOVO v3.0)
- Nome da missão no topo
- Box destacado com descrição do evento (emoji + texto)
- 2 botões grandes de escolha
- Texto: "Escolha sabiamente. As decisões moldam o destino."
- Aguarda clique do jogador
- Processa escolha → RESULT

**Tipos de evento:**
- 💥 Armadilha (salvar ou abandonar)
- 🤔 Divergência (liderar com quem)
- 💎 Tesouro (arriscar ou segurança)
- ⚔️ Emboscada (lutar ou fugir)

### 8.9 RESULT
- Banner de resultado (colorido por outcome)
- Dados: chance calculada vs roll
- Lista de eventos narrativos (inclui eventos de conexão)
- Recompensas: ouro (com bônus de rep) + XP
- Delta de reputação (se houver)
- Baixas (INJURED, DEAD, CAPTURED, TRAUMATIZED)
- Botão: Próxima Missão / Concluir Rodada

**CAPTURED mostra aviso:** "Uma missão de resgate estará disponível!"

### 8.10 LEVEL_UP_CHOICE
- Retrato grande do aventureiro
- Nome, classe, novo nível
- Grid de 5 atributos clicáveis
- Cada card mostra: nome, valor atual → novo valor
- Atributos maxados (5) ficam desabilitados
- Contador: "(N aventureiros aguardando)" se múltiplos

### 8.11 GAME_OVER
- Título baseado em outcome da missão final
- Narrativa do desfecho
- Grid de sobreviventes (com níveis)
- In Memoriam (se houver mortos)
- Botão: Reiniciar

---

## 9. Sistemas de Jogo — Implementação

### 9.1 Resultados de Missão

```
Roll ≤ Chance                → FULL_SUCCESS
Roll ≤ Chance + 15           → PARTIAL_SUCCESS
Roll ≤ Chance + 40           → FAILURE
Roll > Chance + 40           → CATASTROPHIC
```

**Consequências:**

| Outcome | Ouro | XP | Eventos Possíveis |
|---------|------|----|--------------------|
| FULL_SUCCESS | 100% | 45 | 10% ferimento leve |
| PARTIAL_SUCCESS | 100% | 45 | 20% morte, 80% ferimento |
| FAILURE | 0% | 10 | 1-2 feridos |
| CATASTROPHIC | 0% | 0 | 20-40% morte, resto ferido/traumatizado |

**Eventos interativos:** 30% em PARTIAL/FAILURE

### 9.2 Sistema de Status

| Status | Efeito | Duração | Recuperação |
|--------|--------|---------|-------------|
| HEALTHY | Normal | — | — |
| INJURED | −1 todos atributos | 2 rodadas | Auto após 2 rodadas |
| TRAUMATIZED | −1 For/Agi, +2 Sab | Permanente | Clínica (100 ouro) |
| CAPTURED | Indisponível | Até resgate | Missão de resgate |
| DEAD | Removido | Permanente | Impossível |

### 9.3 Economia

| Item | Custo Base | Modificado por Rep |
|------|------------|-------------------|
| Contratar Nv1 | 60 | ✓ |
| Contratar Nv2 | 140 | ✓ |
| Contratar Nv3 | 250 | ✓ |
| Curar ferido | 60 | ✓ |
| Curar traumatizado | 100 | ✓ |
| Investigar missão | 70 | ✓ |
| Re-rolar missão | 50 | ✓ |
| Slot roster (9º) | 200 | ✓ |
| Slot roster (10º) | 350 | ✓ |

**Recompensas** também modificadas por reputação (goldMod)

### 9.4 Progressão de XP

```
Nível 1 → 2: 60 XP
Nível 2 → 3: 150 XP

Ganho por missão:
- Sucesso total: 45 XP
- Sucesso parcial: 45 XP
- Falha: 10 XP
- Catástrofe: 0 XP
```

**Com 10 rodadas:** aventureiros que participarem de 4-5 missões bem-sucedidas chegarão ao nível 3.

---

## 10. Estética e CSS

### 10.1 Variáveis CSS

```css
:root {
  --color-bg:         #1a1510;
  --color-surface:    #2a2018;
  --color-accent:     #c8922a;
  --color-text:       #e8d5b0;
  --color-success:    #6ab06a;
  --color-warning:    #d8a830;
  --color-danger:     #c84a4a;
  --color-dead:       #4a4040;
  --color-purple:     #9070c0;
  
  --font-display: 'Cinzel', serif;
  --font-body:    'Crimson Pro', serif;
}
```

### 10.2 Classes CSS Relevantes (v3.0)

| Classe | Uso |
|--------|-----|
| `.conn-neutral` | Camaradagem (texto padrão) |
| `.conn-rivalry` | Rivalidade (vermelho) |
| `.conn-friendship` | Amizade (azul claro) |
| `.conn-romance` | Romance (rosa) |
| `.conn-mentor` | Mentoria (dourado) |
| `.conn-distrust` | Desconfiança (laranja) |
| `.casualty-row.CAPTURED` | Capturado (borda laranja, fundo destacado) |
| `.mission-event-screen` | Tela de evento interativo |
| `.attribute-choice-card` | Card de atributo no level up |

---

## 11. Changelog v3.0

### Balanceamento
- ✅ Sinergias reduzidas: 10% → 5% (exceto Mago+Clérigo: 8% → 4%)
- ✅ Reputação: thresholds ajustados para ±4 (antes ±1/±3)
- ✅ Penalidade por recusa: volta para -1 por missão (antes -1 para 2+)
- ✅ Multiplicadores de atributos: 6×/3× (antes 4×/2×)
- ✅ Dificuldades: EASY: 0, MEDIUM: 10, HARD: 22 (antes 8/20/32)

### Estrutura do Jogo
- ✅ Jogo expandido: 6 → 10 rodadas
- ✅ Progressão mais suave: mais rodadas EASY/MEDIUM iniciais
- ✅ Pool de missões: 11 → 23 missões
- ✅ Pool de aventureiros: 8 → 16 aventureiros
- ✅ Roster inicial: 3 → 4 aventureiros (um de cada classe)
- ✅ Taverna rotativa: 4-6 aleatórios a cada rodada
- ✅ XP ajustado: PARTIAL_SUCCESS agora dá 45 XP (antes 25)

### Sistemas Novos
- ✅ **Sistema de Eventos Interativos** (30% em PARTIAL/FAILURE)
  - 4 tipos: TRAP_RESCUE, SPLIT_DECISION, TREASURE_OR_SAFETY, ENEMY_AMBUSH
  - Tela MISSION_EVENT com escolhas do jogador
  - Consequências imediatas (ferimentos, capturas, bônus de ouro, vínculos)
  
- ✅ **Status CAPTURED e Missões de Resgate**
  - Aventureiros podem ser capturados (evento ou falha)
  - Missões de resgate geradas automaticamente
  - Sem recompensa de ouro, apenas recuperar companheiro
  - Fortalece vínculos de todo o grupo
  
- ✅ **Sistema de Conexões Expandido**
  - 6 tipos de relação (antes 2): CAMARADAGEM, RIVALRY, FRIENDSHIP, ROMANCE, MENTOR, DISTRUST
  - Evolução dinâmica baseada em streaks
  - Narrativas pós-missão (60+ variações)
  - Ícones coloridos para cada tipo
  
- ✅ **Sistema de Level Up com Escolha**
  - Jogador escolhe qual atributo aumentar ao subir de nível
  - Tela LEVEL_UP_CHOICE com 5 opções
  - Múltiplos level ups em sequência

### Novos Aventureiros (8 adicionados)
- Guerreiros: Kael Machado, Brigid Escudoforte
- Ladinos: Ryn Fugaz, Vex Silente
- Magos: Lyra Flama, Zephir Arcano
- Clérigos: Mira Alvorecer, Theron Justo

### Novas Missões (11 adicionadas)
- EASY: Colheita de Ervas, Gato da Baronesa, Quebra-Quebra na Taverna
- MEDIUM: Solar Assombrado, Criatura do Rio, Rede de Contrabando
- HARD: Ritual Proibido, Senhor da Guerra, Roubo no Palácio

---

## 12. Checklist Completo

### Lógica Core
- [x] `initGame()` com 4 aventureiros iniciais, pool de 16
- [x] `generateMissions(round)` para 10 rodadas
- [x] `calculateSuccessChance()` com multiplicadores 6×/3×
- [x] `rollMission()` com 4 outcomes
- [x] `resolveMission()` com todas as consequências
- [x] `executeAllMissions()` com penalidade -1 por recusa
- [x] `updateConnection()` com 6 tipos e evolução dinâmica
- [x] `generateConnectionNarrative()` com 60+ variações
- [x] `checkLevelUp()` marca para escolha de atributo
- [x] `chooseAttribute()` aplica escolha do jogador
- [x] `advanceRound()` com rotação de taverna e missões de resgate
- [x] `refreshTavern()` com 4-6 aleatórios
- [x] `applyStatus()` suporta CAPTURED
- [x] Missões de resgate geradas automaticamente
- [x] Lógica especial de resgate em `resolveMission()`

### Eventos Interativos
- [x] `generateInteractiveEvent()` com 4 tipos
- [x] `resolveInteractiveChoice()` com todas as consequências
- [x] Integração no fluxo de missão
- [x] 30% de chance em PARTIAL_SUCCESS e FAILURE
- [x] Captura como consequência (15% ao abandonar)

### Reputação
- [x] `getReputationTier()` com 7 tiers
- [x] `applyCostMod()` e `applyGoldMod()`
- [x] Thresholds em ±4 para bônus/penalidades
- [x] -1 por missão recusada
- [x] Feedback visual em todas as telas

### Telas
- [x] TITLE
- [x] GUILD com vínculos expandidos
- [x] TAVERN com rotação
- [x] SERVICES
- [x] MISSIONS com missões de resgate
- [x] PARTY com preview completo
- [x] MISSION_GO
- [x] MISSION_EVENT (nova)
- [x] RESULT com narrativas
- [x] LEVEL_UP_CHOICE
- [x] GAME_OVER

### Qualidade
- [x] Loop completo jogável (10 rodadas + final)
- [x] Todos os tipos de conexão funcionam
- [x] Eventos interativos funcionam
- [x] Capturas e resgates funcionam
- [x] Level up com escolha funciona
- [x] Taverna rotaciona corretamente
- [x] Reputação afeta custos e recompensas
- [x] Status CAPTURED exibido corretamente
- [x] 23 missões no pool
- [x] 16 aventureiros no pool

### Pendente (pós-MVP)
- [ ] Testes em Chrome, Firefox, Safari
- [ ] Legibilidade em viewport 375px (mobile)
- [ ] Animações e transições refinadas
- [ ] Sons e música
- [ ] Mais variações de eventos interativos
- [ ] Sistema de conquistas/achievements
- [ ] Deploy no itch.io

---

*TDD v3.0 — Guild Connections*
*Stack: HTML + CSS + JS puro | Arquivo único | 10 rodadas | Eventos Interativos | Capturas e Resgates*
*Última atualização: Versão com todas as features implementadas*