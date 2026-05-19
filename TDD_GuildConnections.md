# Technical Design Document
## Guild Connections — MVP Web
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
11. [Ordem de Implementação](#11-ordem-de-implementação)
12. [Checklist MVP](#12-checklist-mvp)

---

## 1. Stack e Decisões Técnicas

| Decisão | Escolha | Motivo |
|---------|---------|--------|
| Linguagem | JavaScript (ES6+) | Sem transpile, roda direto no browser |
| Markup | HTML5 semântico | Manipulação via DOM API nativa |
| Estilo | CSS3 com variáveis | Theming centralizado, sem pré-processador |
| Estrutura | Arquivo único `index.html` | Deploy trivial no itch.io / GitHub Pages |
| Estado | Objeto JS global (`gameState`) | Simples, previsível, sem reatividade |
| Persistência | `localStorage` | Salvar progresso opcional; MVP pode ignorar |
| Dependências externas | Zero | Sem npm, sem build step |
| Fontes | Google Fonts via CDN | `@import` no CSS, sem instalação |
| Ícones | Unicode / CSS shapes | Sem biblioteca de ícones necessária |

**Estrutura do arquivo único:**
```
index.html
  └── <head>
        └── <style> ... todo o CSS ... </style>
  └── <body>
        └── <div id="app"> ... containers de telas ... </div>
        └── <script> ... todo o JS ... </script>
```

---

## 2. Estrutura do Projeto

```
guild-connections/
└── index.html          ← o jogo inteiro
```

Para desenvolvimento, recomenda-se abrir com Live Server (VS Code) ou `python -m http.server`.  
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
                     │ eventos (click, etc.)
        ┌────────────▼────────────┐
        │    handlers de evento   │  ← funções que alteram gameState
        └────────────┬────────────┘
                     │ chamam
        ┌────────────▼────────────┐
        │    lógica de jogo       │  ← cálculos puros (sem DOM)
        └─────────────────────────┘
```

**Regra de ouro:** funções de lógica nunca tocam no DOM. Funções de render nunca alteram o estado.

---

## 4. Estado Global do Jogo

```javascript
const gameState = {
  // ── Meta ──────────────────────────────────────────────
  screen: 'TITLE',           // tela atual (ver §7)
  round: 1,                  // rodada atual (1–6)
  gold: 150,                 // ouro disponível
  finalBossType: null,       // sorteado no início: 'LICH' | 'DRAGON' | 'COURT'

  // ── Roster da guilda ──────────────────────────────────
  roster: [
    // Array de objetos Adventurer (ver §5.1)
    // Populado ao iniciar o jogo a partir de DATA.adventurers
  ],

  // ── Missões da rodada atual ───────────────────────────
  availableMissions: [],     // Array de 3 objetos Mission (ver §5.2)
  selectedMission: null,     // Mission escolhida

  // ── Grupo sendo montado ───────────────────────────────
  selectedParty: [],         // Array de IDs de aventureiros

  // ── Resultado da última missão ────────────────────────
  lastResult: null,          // objeto MissionResult (ver §9.4)

  // ── Conexões entre aventureiros ───────────────────────
  connections: {},
  // Estrutura: { "id1-id2": { type: 'CAMARADAGEM', missions: 2 } }
  // Chave sempre: menor id primeiro (ex: "adv_1-adv_3")
};
```

### 4.1 Objeto Adventurer (instância no roster)

```javascript
{
  id: 'adv_1',              // ID único (string)
  templateId: 'warrior_1', // referência ao DATA.adventurers
  name: 'Edra Ferrocinza',
  class: 'WARRIOR',         // 'WARRIOR'|'ROGUE'|'MAGE'|'CLERIC'
  level: 1,                 // 1 | 2 | 3
  xp: 0,
  status: 'HEALTHY',        // 'HEALTHY'|'INJURED'|'TRAUMATIZED'|'DEAD'
  injuredRoundsLeft: 0,     // rodadas até recuperar (0 = disponível)
  attributes: {
    strength:    3,
    agility:     2,
    wisdom:      1,
    charisma:    2,
    endurance:   3,
  },
  hireCost: 20,             // calculado por nível
  portrait: '⚔️',           // emoji como placeholder de arte
  trait: 'BRAVE',           // traço de personalidade (cosmético no MVP)
}
```

### 4.2 Estrutura de Conexão

```javascript
// Chave: IDs em ordem crescente separados por '-'
// ex: adv_1 e adv_3 → chave "adv_1-adv_3"
connections: {
  "adv_1-adv_3": {
    type: 'CAMARADAGEM',  // 'CAMARADAGEM' | 'RIVALRY' | 'FRIENDSHIP' (Should Have)
    missionsTogether: 2,  // quantas missões fizeram juntos
    bonus: 5,             // bônus atual em % (calculado por getConnectionBonus)
  }
}
```

---

## 5. Dados Estáticos

Todos os dados estáticos ficam num objeto `DATA` imutável no topo do `<script>`.

### 5.1 DATA.adventurers — Templates

```javascript
const DATA = {
  adventurers: [
    {
      id: 'tpl_warrior_1',
      name: 'Edra Ferrocinza',
      class: 'WARRIOR',
      level: 1,
      portrait: '⚔️',
      trait: 'BRAVE',
      attributes: { strength:4, agility:2, wisdom:1, charisma:2, endurance:3 },
    },
    {
      id: 'tpl_warrior_2',
      name: 'Thorn Quebrapedra',
      class: 'WARRIOR',
      level: 2,
      portrait: '🛡️',
      trait: 'STUBBORN',
      attributes: { strength:5, agility:1, wisdom:1, charisma:1, endurance:4 },
    },
    {
      id: 'tpl_rogue_1',
      name: 'Sable Passosuave',
      class: 'ROGUE',
      level: 1,
      portrait: '🗡️',
      trait: 'CUNNING',
      attributes: { strength:1, agility:4, wisdom:2, charisma:3, endurance:2 },
    },
    {
      id: 'tpl_rogue_2',
      name: 'Nim Sombrafina',
      class: 'ROGUE',
      level: 2,
      portrait: '🌑',
      trait: 'CAUTIOUS',
      attributes: { strength:2, agility:5, wisdom:2, charisma:2, endurance:2 },
    },
    {
      id: 'tpl_mage_1',
      name: 'Vael Cenizacéleste',
      class: 'MAGE',
      level: 1,
      portrait: '🔮',
      trait: 'CURIOUS',
      attributes: { strength:1, agility:2, wisdom:5, charisma:2, endurance:1 },
    },
    {
      id: 'tpl_mage_2',
      name: 'Orel o Cinzento',
      class: 'MAGE',
      level: 2,
      portrait: '📜',
      trait: 'METHODICAL',
      attributes: { strength:1, agility:1, wisdom:5, charisma:3, endurance:2 },
    },
    {
      id: 'tpl_cleric_1',
      name: 'Serra Luzbranda',
      class: 'CLERIC',
      level: 1,
      portrait: '✨',
      trait: 'COMPASSIONATE',
      attributes: { strength:2, agility:2, wisdom:4, charisma:2, endurance:3 },
    },
    {
      id: 'tpl_cleric_2',
      name: 'Davan Pedrafé',
      class: 'CLERIC',
      level: 2,
      portrait: '🕊️',
      trait: 'STOIC',
      attributes: { strength:2, agility:1, wisdom:4, charisma:3, endurance:4 },
    },
  ],
```

### 5.2 DATA.missions — Pool de Missões

```javascript
  missions: [
    // ── FÁCEIS ────────────────────────────────────────────
    {
      id: 'msn_goblin_cave',
      name: 'A Caverna dos Goblin',
      type: 'DUNGEON',
      difficulty: 'EASY',
      difficultyMod: 0,
      description: 'Moradores reportam incursões noturnas. Limpe o ninho antes do próximo amanhecer.',
      primaryAttr: 'strength',
      secondaryAttr: 'endurance',
      minParty: 2, maxParty: 4,
      reward: { gold: 70, xp: 30 },
      risk: 'Um membro pode sair ferido.',
    },
    {
      id: 'msn_stolen_scroll',
      name: 'O Pergaminho Roubado',
      type: 'INFILTRATION',
      difficulty: 'EASY',
      difficultyMod: 0,
      description: 'Um mercador perdeu um documento valioso para ladrões de rua. Recupere-o discretamente.',
      primaryAttr: 'agility',
      secondaryAttr: 'charisma',
      minParty: 2, maxParty: 3,
      reward: { gold: 60, xp: 30 },
      risk: 'Falha expõe a guilda a multa da guarda.',
    },
    // ── MÉDIAS ────────────────────────────────────────────
    {
      id: 'msn_ancient_ruin',
      name: 'Ruína do Estudioso',
      type: 'ARTIFACT',
      difficulty: 'MEDIUM',
      difficultyMod: 15,
      description: 'Um nobre paga bem por relíquias de uma torre em ruínas. O lugar está infestado de mortos-vivos.',
      primaryAttr: 'wisdom',
      secondaryAttr: 'endurance',
      minParty: 2, maxParty: 4,
      reward: { gold: 120, xp: 30 },
      risk: 'Magia instável pode traumatizar membros.',
    },
    {
      id: 'msn_caravan_escort',
      name: 'Escolta do Comboio',
      type: 'DUNGEON',
      difficulty: 'MEDIUM',
      difficultyMod: 15,
      description: 'Uma caravana de especiarias segue pela Estrada das Pedras. Bandidos a aguardam.',
      primaryAttr: 'strength',
      secondaryAttr: 'agility',
      minParty: 3, maxParty: 4,
      reward: { gold: 110, xp: 30 },
      risk: 'Baixas são prováveis em emboscada.',
    },
    {
      id: 'msn_noble_secret',
      name: 'O Segredo do Nobre',
      type: 'INFILTRATION',
      difficulty: 'MEDIUM',
      difficultyMod: 15,
      description: 'Alguém está chantageando um senador. Descubra quem — sem que ninguém saiba que você esteve lá.',
      primaryAttr: 'agility',
      secondaryAttr: 'wisdom',
      minParty: 2, maxParty: 3,
      reward: { gold: 130, xp: 30 },
      risk: 'Descobertos, a missão vira crise diplomática.',
    },
    // ── DIFÍCEIS ──────────────────────────────────────────
    {
      id: 'msn_cursed_mine',
      name: 'A Mina Amaldiçoada',
      type: 'DUNGEON',
      difficulty: 'HARD',
      difficultyMod: 30,
      description: 'Mineiros desapareceram. Os que voltaram não falam mais. Algo vive nas galerias.',
      primaryAttr: 'strength',
      secondaryAttr: 'wisdom',
      minParty: 3, maxParty: 4,
      reward: { gold: 190, xp: 30 },
      risk: 'Alta chance de ferimentos graves e trauma.',
    },
    {
      id: 'msn_forbidden_library',
      name: 'A Biblioteca Proibida',
      type: 'ARTIFACT',
      difficulty: 'HARD',
      difficultyMod: 30,
      description: 'Um grimório proibido foi selado numa biblioteca guardada por construtos arcanos.',
      primaryAttr: 'wisdom',
      secondaryAttr: 'agility',
      minParty: 2, maxParty: 3,
      reward: { gold: 180, xp: 30 },
      risk: 'Magia descontrolada pode matar.',
    },
    // ── FINAL (Lendária) ──────────────────────────────────
    {
      id: 'msn_final_lich',
      name: 'A Lich Esquecida',
      type: 'DUNGEON',
      difficulty: 'LEGENDARY',
      difficultyMod: 50,
      description: 'Nas profundezas da Necrópole de Valdrun, uma Lich desperta após mil anos. A cidade tem dias.',
      primaryAttr: 'wisdom',
      secondaryAttr: 'endurance',
      minParty: 4, maxParty: 4,
      reward: { gold: 400, xp: 100 },
      risk: 'Morte certa para os despreparados.',
      isFinal: true,
    },
    {
      id: 'msn_final_dragon',
      name: 'O Dragão das Cinzas',
      type: 'DUNGEON',
      difficulty: 'LEGENDARY',
      difficultyMod: 50,
      description: 'Fumaça avermelhada cobre o horizonte. Um dragão antigo reclama as montanhas — e logo a cidade.',
      primaryAttr: 'strength',
      secondaryAttr: 'endurance',
      minParty: 4, maxParty: 4,
      reward: { gold: 400, xp: 100 },
      risk: 'Morte certa para os despreparados.',
      isFinal: true,
    },
    {
      id: 'msn_final_court',
      name: 'A Conspiração da Corte',
      type: 'INFILTRATION',
      difficulty: 'LEGENDARY',
      difficultyMod: 50,
      description: 'A guilda foi armada numa conspiração de assassinato real. Prove a inocência antes do amanhecer.',
      primaryAttr: 'charisma',
      secondaryAttr: 'wisdom',
      minParty: 4, maxParty: 4,
      reward: { gold: 400, xp: 100 },
      risk: 'Falha significa o fim da guilda.',
      isFinal: true,
    },
  ],
```

### 5.3 DATA.config — Constantes de Balanceamento

```javascript
  config: {
    hireCostByLevel: { 1: 20, 2: 45, 3: 80 },
    xpToLevel:       { 1: 60, 2: 150 },        // XP para passar do nível X para X+1
    xpRewardByResult: {
      FULL_SUCCESS: 30,
      PARTIAL_SUCCESS: 15,
      FAILURE: 5,
      CATASTROPHIC: 0,
    },
    maxSuccessChance: 85,   // teto de chance (%)
    successThreshold: 0,    // roll <= chance → sucesso total
    partialThreshold: 15,   // roll <= chance + 15 → sucesso parcial
    failThreshold: 40,      // roll <= chance + 40 → falha
                            // roll > chance + 40 → catastrófico
    statusAttrPenalty: {
      INJURED: -1,          // penalidade em todos os atributos
      TRAUMATIZED: -1,      // idem (exceto Sabedoria: +1 — tratar na lógica)
    },
    connectionBonusByType: {
      CAMARADAGEM: 5,
      RIVALRY: -5,
    },
    classsynergies: [
      {
        classes: ['WARRIOR', 'CLERIC'],
        bonus: 10,
        description: 'Proteção Sagrada: reduz morte em falha',
        deathProtection: true,
      },
      {
        classes: ['MAGE', 'ROGUE'],
        bonus: 10,
        description: 'Infiltração Arcana',
        missionTypes: ['INFILTRATION', 'ARTIFACT'],
      },
      {
        classes: ['WARRIOR', 'WARRIOR'],
        bonus: 10,
        description: 'Formação de Combate',
        missionTypes: ['DUNGEON'],
      },
    ],
    // Missões disponíveis por rodada [fáceis, médias, difíceis]
    missionPoolByRound: {
      1: ['EASY','EASY','MEDIUM'],
      2: ['EASY','MEDIUM','MEDIUM'],
      3: ['EASY','MEDIUM','HARD'],
      4: ['MEDIUM','MEDIUM','HARD'],
      5: ['MEDIUM','HARD','HARD'],
      6: ['LEGENDARY'],  // missão final
    },
  },
};
```

---

## 6. Módulos de Lógica

Todo o código de lógica são **funções puras** (entrada → saída, sem efeitos colaterais).

### 6.1 `initGame()`

```javascript
function initGame() {
  // 1. Sorteia tipo da missão final
  const finalTypes = ['LICH', 'DRAGON', 'COURT'];
  gameState.finalBossType = finalTypes[Math.floor(Math.random() * 3)];

  // 2. Cria instâncias do roster a partir dos templates
  gameState.roster = DATA.adventurers.map((tpl, i) => ({
    ...tpl,
    id: `adv_${i}`,
    xp: 0,
    status: 'HEALTHY',
    injuredRoundsLeft: 0,
    hireCost: DATA.config.hireCostByLevel[tpl.level],
  }));

  // 3. Gera missões da rodada 1
  gameState.availableMissions = generateMissions(1);
  gameState.connections = {};
  gameState.round = 1;
  gameState.gold = 150;
}
```

### 6.2 `generateMissions(round)`

```javascript
function generateMissions(round) {
  const pool = DATA.config.missionPoolByRound[round]; // ex: ['EASY','MEDIUM','HARD']
  const result = [];

  for (const difficulty of pool) {
    const eligible = DATA.missions.filter(m =>
      m.difficulty === difficulty &&
      !result.find(r => r.id === m.id)   // evitar duplicatas
    );
    const picked = eligible[Math.floor(Math.random() * eligible.length)];
    if (picked) result.push({ ...picked }); // cópia
  }

  return result;
}
```

### 6.3 `calculateSuccessChance(mission, partyIds)`

```javascript
function calculateSuccessChance(mission, partyIds) {
  const party = partyIds.map(id => gameState.roster.find(a => a.id === id));

  // ── Atributos base ────────────────────────────────────
  const primarySum   = party.reduce((s, a) => s + getEffectiveAttr(a, mission.primaryAttr), 0);
  const secondarySum = party.reduce((s, a) => s + getEffectiveAttr(a, mission.secondaryAttr), 0);
  let chance = (primarySum * 10) + (secondarySum * 5) - mission.difficultyMod;

  // ── Penalidades de status ─────────────────────────────
  const injuredCount     = party.filter(a => a.status === 'INJURED').length;
  const traumatizedCount = party.filter(a => a.status === 'TRAUMATIZED').length;
  chance -= injuredCount * 8;
  chance -= traumatizedCount * 5;

  // ── Bônus de conexão ──────────────────────────────────
  for (let i = 0; i < partyIds.length; i++) {
    for (let j = i + 1; j < partyIds.length; j++) {
      const conn = getConnection(partyIds[i], partyIds[j]);
      if (conn) chance += DATA.config.connectionBonusByType[conn.type] || 0;
    }
  }

  // ── Sinergias de classe ───────────────────────────────
  const classes = party.map(a => a.class);
  for (const syn of DATA.config.classSynergies) {
    if (synApplies(syn, classes, mission.type)) {
      chance += syn.bonus;
    }
  }

  // ── Teto ──────────────────────────────────────────────
  return Math.max(5, Math.min(DATA.config.maxSuccessChance, Math.round(chance)));
}
```

### 6.4 `getEffectiveAttr(adventurer, attr)`

```javascript
function getEffectiveAttr(adventurer, attr) {
  let value = adventurer.attributes[attr];
  if (adventurer.status === 'INJURED')     value -= 1;
  if (adventurer.status === 'TRAUMATIZED') {
    value -= 1;
    if (attr === 'wisdom') value += 2; // trauma dá insight (net +1 em wisdom)
  }
  return Math.max(0, value);
}
```

### 6.5 `rollMission(mission, partyIds)`

```javascript
function rollMission(mission, partyIds) {
  const chance = calculateSuccessChance(mission, partyIds);
  const roll   = Math.floor(Math.random() * 100) + 1; // 1–100

  let outcome;
  if      (roll <= chance)              outcome = 'FULL_SUCCESS';
  else if (roll <= chance + 15)         outcome = 'PARTIAL_SUCCESS';
  else if (roll <= chance + 40)         outcome = 'FAILURE';
  else                                  outcome = 'CATASTROPHIC';

  return { chance, roll, outcome };
}
```

### 6.6 `resolveMission(mission, partyIds)`

Função principal de resolução — retorna objeto `MissionResult` e aplica efeitos ao `gameState`.

```javascript
function resolveMission(mission, partyIds) {
  const { chance, roll, outcome } = rollMission(mission, partyIds);
  const party = partyIds.map(id => gameState.roster.find(a => a.id === id));

  let goldEarned = 0;
  const events   = [];     // strings narrativas
  const casualties = [];   // { id, newStatus }

  // ── Recompensas e consequências por outcome ───────────
  if (outcome === 'FULL_SUCCESS') {
    goldEarned = mission.reward.gold;
    events.push('A missão foi concluída com sucesso.');

  } else if (outcome === 'PARTIAL_SUCCESS') {
    goldEarned = Math.floor(mission.reward.gold * 0.6);
    events.push('Missão concluída, mas não sem custo.');
    const victim = pickRandom(party);
    applyInjury(victim, 'INJURED');
    casualties.push({ id: victim.id, newStatus: 'INJURED' });

  } else if (outcome === 'FAILURE') {
    goldEarned = 0;
    events.push('A missão fracassou.');
    const count = Math.random() < 0.5 ? 1 : 2;
    const victims = pickRandomN(party, count);
    victims.forEach(v => {
      applyInjury(v, 'INJURED');
      casualties.push({ id: v.id, newStatus: 'INJURED' });
    });

  } else { // CATASTROPHIC
    goldEarned = 0;
    events.push('Um desastre. Poucos voltaram em pé.');
    // Cada membro: 40% de morrer, 60% de ficar ferido
    const hasClericWarriorSyn = hasSynergy(party, ['WARRIOR','CLERIC']);
    party.forEach(member => {
      const deathRoll = Math.random();
      const deathChance = hasClericWarriorSyn ? 0.20 : 0.40;
      if (deathRoll < deathChance) {
        applyInjury(member, 'DEAD');
        casualties.push({ id: member.id, newStatus: 'DEAD' });
        events.push(`${member.name} não voltou.`);
      } else {
        const status = Math.random() < 0.4 ? 'TRAUMATIZED' : 'INJURED';
        applyInjury(member, status);
        casualties.push({ id: member.id, newStatus: status });
      }
    });
  }

  // ── XP ────────────────────────────────────────────────
  const xpGained = DATA.config.xpRewardByResult[outcome];
  party.forEach(member => {
    if (member.status !== 'DEAD') {
      member.xp += xpGained;
      checkLevelUp(member);
    }
  });

  // ── Ouro ──────────────────────────────────────────────
  gameState.gold += goldEarned;

  // ── Conexões: atualizar camaradagem ───────────────────
  for (let i = 0; i < partyIds.length; i++) {
    for (let j = i + 1; j < partyIds.length; j++) {
      updateConnection(partyIds[i], partyIds[j], outcome);
    }
  }

  const result = { outcome, chance, roll, goldEarned, xpGained, events, casualties, mission };
  gameState.lastResult = result;
  return result;
}
```

### 6.7 `updateConnection(id1, id2, outcome)`

```javascript
function updateConnection(id1, id2, outcome) {
  const key = connectionKey(id1, id2);
  if (!gameState.connections[key]) {
    gameState.connections[key] = { type: 'CAMARADAGEM', missionsTogether: 0, bonus: 5 };
  }
  const conn = gameState.connections[key];
  conn.missionsTogether++;

  // Rivalidade surge se falharam juntos pela segunda vez
  if ((outcome === 'FAILURE' || outcome === 'CATASTROPHIC') && conn.missionsTogether >= 2) {
    if (conn.type === 'CAMARADAGEM') conn.type = 'RIVALRY';
  }
}
```

### 6.8 Helpers

```javascript
function connectionKey(id1, id2) {
  return [id1, id2].sort().join('-');
}

function getConnection(id1, id2) {
  return gameState.connections[connectionKey(id1, id2)] || null;
}

function applyInjury(adventurer, status) {
  adventurer.status = status;
  if (status === 'INJURED') adventurer.injuredRoundsLeft = 1;
}

function checkLevelUp(adventurer) {
  const threshold = DATA.config.xpToLevel[adventurer.level];
  if (threshold && adventurer.xp >= threshold && adventurer.level < 3) {
    adventurer.level++;
    adventurer.hireCost = DATA.config.hireCostByLevel[adventurer.level];
    // Aumenta atributo primário da classe
    const primaryAttrByClass = {
      WARRIOR: 'strength', ROGUE: 'agility',
      MAGE: 'wisdom', CLERIC: 'wisdom',
    };
    adventurer.attributes[primaryAttrByClass[adventurer.class]] =
      Math.min(5, adventurer.attributes[primaryAttrByClass[adventurer.class]] + 1);
  }
}

function synApplies(synergy, classesInParty, missionType) {
  const needed = [...synergy.classes];
  const available = [...classesInParty];
  for (const cls of needed) {
    const idx = available.indexOf(cls);
    if (idx === -1) return false;
    available.splice(idx, 1);
  }
  if (synergy.missionTypes && !synergy.missionTypes.includes(missionType)) return false;
  return true;
}

function hasSynergy(party, classes) {
  return synApplies({ classes }, party.map(a => a.class), null);
}

function pickRandom(arr)        { return arr[Math.floor(Math.random() * arr.length)]; }
function pickRandomN(arr, n)    { return [...arr].sort(() => 0.5 - Math.random()).slice(0, n); }

function advanceRound() {
  gameState.round++;
  // Cura aventureiros feridos (1 rodada de descanso)
  gameState.roster.forEach(a => {
    if (a.status === 'INJURED' && a.injuredRoundsLeft > 0) {
      a.injuredRoundsLeft--;
      if (a.injuredRoundsLeft === 0) a.status = 'HEALTHY';
    }
  });
  gameState.availableMissions = generateMissions(gameState.round);
  gameState.selectedMission = null;
  gameState.selectedParty = [];
}
```

---

## 7. Sistema de Telas (Roteamento)

O roteamento é feito por `gameState.screen`. A função `renderScreen()` chama o renderer correto.

```javascript
const SCREENS = {
  TITLE:       renderTitle,
  GUILD:       renderGuild,
  MISSIONS:    renderMissions,
  PARTY:       renderParty,
  MISSION_GO:  renderMissionGo,
  RESULT:      renderResult,
  GAME_OVER:   renderGameOver,
};

function renderScreen() {
  const fn = SCREENS[gameState.screen];
  if (fn) {
    document.getElementById('app').innerHTML = fn();
    attachEventListeners();
  }
}

function goTo(screen) {
  gameState.screen = screen;
  renderScreen();
}
```

### 7.1 Fluxo de Navegação

```
TITLE ──→ GUILD ──→ MISSIONS ──→ PARTY ──→ MISSION_GO ──→ RESULT
                ↑                                              │
                └──────────────────────── (advanceRound) ─────┘
                                                               │
                                                         (se round > 6)
                                                               ↓
                                                          GAME_OVER
```

Cada tela retorna uma string HTML. Os event listeners são re-attached após cada render via `attachEventListeners()`.

---

## 8. Telas — Especificação Detalhada

### 8.1 TITLE

**Elementos:**
- Logo / título do jogo
- Tagline temática
- Botão "Iniciar" → chama `initGame()`, depois `goTo('GUILD')`

```javascript
function renderTitle() {
  return `
    <div class="screen screen-title">
      <h1 class="game-title">Guild Connections</h1>
      <p class="tagline">Os vínculos entre seus aventureiros definem seu destino.</p>
      <button class="btn btn-primary" data-action="start-game">Abrir as Portas da Guilda</button>
    </div>
  `;
}
```

### 8.2 GUILD (Hub)

**Elementos:**
- Header: Nome da guilda, Rodada X/6, Ouro atual
- Grid de cards de aventureiros (um por membro do roster)
  - Cada card: portrait, nome, classe, nível, status (badge colorido), barra de XP
  - Card esmaecido se DEAD ou INJURED (unavailable)
- Seção de Conexões (lista das conexões existentes com ícone e tipo)
- Botão "Ver Quadro de Missões" → `goTo('MISSIONS')`

```javascript
function renderGuild() {
  const rosterCards = gameState.roster
    .map(adv => `
      <div class="adventurer-card ${adv.status === 'DEAD' ? 'dead' : ''}"
           data-id="${adv.id}">
        <div class="portrait">${adv.portrait}</div>
        <div class="adv-info">
          <span class="adv-name">${adv.name}</span>
          <span class="adv-class">${adv.class} Nv.${adv.level}</span>
          <span class="status-badge status-${adv.status.toLowerCase()}">${adv.status}</span>
          <div class="xp-bar">
            <div class="xp-fill" style="width: ${xpPercent(adv)}%"></div>
          </div>
        </div>
      </div>
    `).join('');

  const connectionsList = Object.entries(gameState.connections)
    .map(([key, conn]) => {
      const [id1, id2] = key.split('-');
      const a1 = gameState.roster.find(a => a.id === id1);
      const a2 = gameState.roster.find(a => a.id === id2);
      if (!a1 || !a2) return '';
      const icon = conn.type === 'CAMARADAGEM' ? '🤝' : '⚔️';
      return `<li>${icon} ${a1.name} & ${a2.name} — ${conn.type}</li>`;
    }).join('');

  return `
    <div class="screen screen-guild">
      <header class="hud">
        <span>Rodada ${gameState.round}/6</span>
        <span>⚙ Guilda do Nexo</span>
        <span>💰 ${gameState.gold} ouro</span>
      </header>
      <section class="roster-grid">${rosterCards}</section>
      <section class="connections-panel">
        <h3>Conexões</h3>
        <ul>${connectionsList || '<li>Nenhuma ainda.</li>'}</ul>
      </section>
      <button class="btn btn-primary" data-action="go-missions">
        📋 Quadro de Missões
      </button>
    </div>
  `;
}
```

### 8.3 MISSIONS (Quadro de Missões)

**Elementos:**
- 3 cards de missão (ou 1 se rodada 6)
- Cada card: nome, tipo, dificuldade (badge), atributos pedidos, tamanho de grupo, recompensa, risco
- Ao clicar em um card → `gameState.selectedMission = mission; goTo('PARTY')`
- Botão "Voltar" → `goTo('GUILD')`

### 8.4 PARTY (Seleção de Grupo)

**Elementos:**
- Header: nome da missão selecionada e atributos pedidos
- Lista de aventureiros disponíveis (excluindo mortos e feridos indisponíveis)
  - Cada linha: portrait, nome, atributos relevantes, custo, checkbox de seleção
  - Ao selecionar: deduz custo previamente (preview), verifica se tem ouro
- Painel lateral fixo (ou seção inferior):
  - Membros selecionados
  - Sinergias ativas (lista de strings)
  - Conexões ativas no grupo (lista)
  - **Chance de Sucesso** (número grande, atualiza em tempo real)
- Botão "Partir" (habilitado só se grupo válido e ouro suficiente)
  - Ao clicar: debita ouro, chama `resolveMission()`, `goTo('RESULT')`
- Botão "Voltar" → `goTo('MISSIONS')`

```javascript
// Atualização em tempo real da chance
function updatePartyPreview() {
  const mission = gameState.selectedMission;
  const partyIds = gameState.selectedParty;
  const chance = partyIds.length >= mission.minParty
    ? calculateSuccessChance(mission, partyIds)
    : null;

  document.getElementById('chance-display').textContent =
    chance !== null ? `${chance}%` : '--';

  const cost = partyIds.reduce((s, id) => {
    const adv = gameState.roster.find(a => a.id === id);
    return s + (adv ? adv.hireCost : 0);
  }, 0);
  document.getElementById('party-cost').textContent = cost;
  document.getElementById('btn-depart').disabled =
    partyIds.length < mission.minParty || cost > gameState.gold;
}
```

### 8.5 MISSION_GO (Animação de partida)

**Elementos:**
- Texto narrativo da missão (descrição expandida)
- Animação CSS simples (fade / pulse) de "missão em andamento"
- Temporizador de 1.5s → automaticamente executa resultado e `goTo('RESULT')`

```javascript
function renderMissionGo() {
  const mission = gameState.selectedMission;
  // A resolução já foi feita antes de navegar para esta tela
  setTimeout(() => goTo('RESULT'), 1800);
  return `
    <div class="screen screen-go">
      <div class="mission-animation">
        <p class="mission-desc">${mission.description}</p>
        <div class="dice-spinner">🎲</div>
        <p>Os aventureiros partem...</p>
      </div>
    </div>
  `;
}
```

### 8.6 RESULT (Resultado)

**Elementos:**
- Badge grande com outcome (SUCESSO / SUCESSO PARCIAL / FALHA / CATASTRÓFICO)
- Detalhes da rolagem: "Chance: X% | Resultado: Y"
- Eventos narrativos (lista de strings do `lastResult.events`)
- Baixas (quem ficou ferido ou morreu, com ícone de status)
- Ouro ganho + XP ganho
- Botão "Continuar" → `advanceRound()` + `goTo(round > 6 ? 'GAME_OVER' : 'GUILD')`

### 8.7 GAME_OVER (Desfecho)

**Elementos:**
- Título dependendo do outcome da missão final
- Aventureiros sobreviventes listados com nome e classe
- Conexões que sobreviveram (listagem emotiva)
- Texto narrativo de encerramento
- Botão "Jogar Novamente" → `initGame(); goTo('TITLE')`

---

## 9. Sistemas de Jogo — Implementação

### 9.1 `attachEventListeners()`

Usa **event delegation**: um único listener no `#app` captura todos os eventos via `data-action`.

```javascript
function attachEventListeners() {
  document.getElementById('app').addEventListener('click', handleClick);
}

function handleClick(e) {
  const action = e.target.closest('[data-action]')?.dataset.action;
  const id     = e.target.closest('[data-id]')?.dataset.id;

  switch (action) {
    case 'start-game':
      initGame();
      goTo('GUILD');
      break;
    case 'go-missions':
      goTo('MISSIONS');
      break;
    case 'select-mission':
      gameState.selectedMission = gameState.availableMissions.find(m => m.id === id);
      goTo('PARTY');
      break;
    case 'toggle-member':
      togglePartyMember(id);
      updatePartyPreview();
      break;
    case 'depart':
      const cost = getPartyCost();
      gameState.gold -= cost;
      resolveMission(gameState.selectedMission, gameState.selectedParty);
      goTo('MISSION_GO');
      break;
    case 'continue':
      advanceRound();
      goTo(gameState.round > 6 ? 'GAME_OVER' : 'GUILD');
      break;
    case 'restart':
      initGame();
      goTo('TITLE');
      break;
  }
}

function togglePartyMember(id) {
  const idx = gameState.selectedParty.indexOf(id);
  const mission = gameState.selectedMission;
  if (idx >= 0) {
    gameState.selectedParty.splice(idx, 1);
  } else if (gameState.selectedParty.length < mission.maxParty) {
    gameState.selectedParty.push(id);
  }
}
```

### 9.2 Feedback Visual da Chance

A chance de sucesso muda de cor conforme o valor:
- `≥ 70%` → verde (`--color-success`)
- `40–69%` → amarelo (`--color-warning`)
- `< 40%` → vermelho (`--color-danger`)

```javascript
function chanceColor(chance) {
  if (chance >= 70) return 'var(--color-success)';
  if (chance >= 40) return 'var(--color-warning)';
  return 'var(--color-danger)';
}
```

### 9.3 Geração Determinista de Roster

O roster inicial sempre contém os 8 aventureiros do `DATA.adventurers`, garantindo pelo menos 2 de cada classe. Isso evita runs impossíveis por falta de diversidade.

### 9.4 Objeto MissionResult

```javascript
{
  outcome: 'FULL_SUCCESS',    // | 'PARTIAL_SUCCESS' | 'FAILURE' | 'CATASTROPHIC'
  chance: 65,                 // chance calculada (%)
  roll: 42,                   // dado rolado (1–100)
  goldEarned: 120,
  xpGained: 30,
  events: ['A missão foi concluída com sucesso.'],
  casualties: [
    { id: 'adv_2', newStatus: 'INJURED' }
  ],
  mission: { /* objeto da missão */ },
}
```

---

## 10. Estética e CSS

### 10.1 Tema Visual

**Estética:** Taverna medieval sombria com toques arcanos. Paleta quente com detalhes âmbar e cinza pedra.

**Fontes (Google Fonts):**
- Display: `Cinzel` (títulos — romana serifada, ar épico)
- Body: `Crimson Pro` (texto corrido — legível, atmosférico)

### 10.2 Variáveis CSS

```css
:root {
  --color-bg:         #1a1510;   /* fundo quase preto */
  --color-surface:    #2a2018;   /* cards e painéis */
  --color-surface-2:  #352a1e;   /* hover, destaque leve */
  --color-border:     #5a4530;   /* bordas */
  --color-accent:     #c8922a;   /* âmbar — ouro, destaque */
  --color-text:       #e8d5b0;   /* texto principal */
  --color-text-muted: #8a7a60;   /* texto secundário */
  --color-success:    #5a9e5a;
  --color-warning:    #c8a030;
  --color-danger:     #b04040;
  --color-dead:       #4a4040;

  --font-display: 'Cinzel', serif;
  --font-body:    'Crimson Pro', serif;

  --radius:  6px;
  --shadow:  0 4px 20px rgba(0,0,0,0.5);
  --transition: 0.2s ease;
}
```

### 10.3 Layout Base

```css
* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  background: var(--color-bg);
  color: var(--color-text);
  font-family: var(--font-body);
  font-size: 16px;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
}

#app {
  width: 100%;
  max-width: 900px;
  padding: 1rem;
}

.screen {
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: translateY(0); }
}
```

### 10.4 Componentes Chave

```css
/* HUD */
.hud {
  display: flex;
  justify-content: space-between;
  padding: 0.5rem 1rem;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  font-family: var(--font-display);
  font-size: 0.9rem;
  margin-bottom: 1.5rem;
}

/* Cards de aventureiro */
.adventurer-card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  padding: 0.75rem;
  cursor: pointer;
  transition: border-color var(--transition), background var(--transition);
}
.adventurer-card:hover        { border-color: var(--color-accent); }
.adventurer-card.selected     { border-color: var(--color-accent); background: var(--color-surface-2); }
.adventurer-card.dead         { opacity: 0.4; pointer-events: none; filter: grayscale(1); }

/* Badges de status */
.status-badge { font-size: 0.75rem; padding: 2px 8px; border-radius: 99px; }
.status-healthy     { background: #2a4a2a; color: #7acc7a; }
.status-injured     { background: #4a3020; color: #c89040; }
.status-traumatized { background: #302040; color: #9070c0; }
.status-dead        { background: #3a2a2a; color: #806060; }

/* Chance display */
.chance-display {
  font-family: var(--font-display);
  font-size: 3rem;
  font-weight: bold;
  text-align: center;
  transition: color 0.3s;
}

/* Botões */
.btn {
  font-family: var(--font-display);
  padding: 0.6rem 1.4rem;
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  cursor: pointer;
  font-size: 0.9rem;
  transition: all var(--transition);
}
.btn-primary {
  background: var(--color-accent);
  color: #1a1510;
  border-color: var(--color-accent);
}
.btn-primary:hover { filter: brightness(1.15); }
.btn-primary:disabled { opacity: 0.4; pointer-events: none; }

/* XP bar */
.xp-bar  { height: 4px; background: var(--color-border); border-radius: 2px; margin-top: 4px; }
.xp-fill { height: 100%; background: var(--color-accent); border-radius: 2px; transition: width 0.4s; }

/* Spinner de dado */
.dice-spinner {
  font-size: 4rem;
  display: block;
  text-align: center;
  animation: spin 0.6s linear infinite;
}
@keyframes spin {
  from { transform: rotate(0deg); }
  to   { transform: rotate(360deg); }
}
```

---

## 11. Ordem de Implementação

Recomendada para um dev solo com tempo limitado:

```
Dia 1 — Fundação
  [x] Estrutura HTML base (index.html, #app, estilos raiz)
  [x] DATA completo (aventureiros, missões, config)
  [x] initGame() + gameState
  [x] renderScreen() + goTo()
  [x] Tela TITLE

Dia 2 — Loop Básico
  [x] renderGuild() (roster sem conexões por enquanto)
  [x] renderMissions() (cards de missão)
  [x] renderParty() (seleção sem preview de chance)
  [x] resolveMission() completo
  [x] renderResult()
  [x] advanceRound()

Dia 3 — Sistemas de Jogo
  [x] calculateSuccessChance() + preview em tempo real
  [x] Sistema de conexões (updateConnection, getConnection)
  [x] Sinergias de classe
  [x] Estados de saúde (injured, traumatized, dead)
  [x] Sistema de XP e level up
  [x] renderGameOver()

Dia 4 — Polish e Missão Final
  [x] Missão Final (round 6, fluxo especial)
  [x] Animação MISSION_GO
  [x] Feedback visual da chance (cores)
  [x] Conexões na tela GUILD
  [x] Testagem do loop completo (início ao fim)

Dia 5 — Buffer / Extras
  [ ] Balanceamento fino
  [ ] Eventos narrativos de relação pós-missão
  [ ] Ajustes de UI e legibilidade
  [ ] Teste em mobile (viewport)
  [ ] Deploy no itch.io
```

---

## 12. Checklist MVP

### Lógica
- [ ] `initGame()` funcional
- [ ] `generateMissions(round)` gera pool correto por rodada
- [ ] `calculateSuccessChance()` com atributos + status + conexões + sinergias
- [ ] `rollMission()` 1–100, 4 outcomes
- [ ] `resolveMission()` aplica ouro, XP, ferimentos, mortes
- [ ] `updateConnection()` cria/atualiza camaradagem e rivalidade
- [ ] `checkLevelUp()` sobe nível corretamente
- [ ] `advanceRound()` cura feridos, gera novas missões
- [ ] Round 6 gera apenas missão final correta

### Telas
- [ ] TITLE com botão de início
- [ ] GUILD mostra roster completo com status
- [ ] GUILD mostra conexões existentes
- [ ] MISSIONS exibe 3 cards (ou 1 no round 6)
- [ ] PARTY permite seleção com preview de chance em tempo real
- [ ] PARTY bloqueia "Partir" se sem ouro ou grupo inválido
- [ ] MISSION_GO com delay antes do resultado
- [ ] RESULT mostra outcome, roll, ouro, XP, baixas
- [ ] GAME_OVER com desfecho narrativo e opção de reiniciar

### Qualidade
- [ ] Nenhum erro de console em fluxo normal
- [ ] Loop completo jogável do início ao fim (6 rounds)
- [ ] Morte permanente funciona (card desaparece do roster)
- [ ] Aventureiros feridos ficam indisponíveis por 1 rodada
- [ ] Ouro nunca vai negativo (bloqueio na UI + lógica)
- [ ] Funciona em Chrome, Firefox e Safari
- [ ] Legível em viewport 375px (mobile mínimo)

---

*TDD v1.0 — Guild Connections*
*Stack: HTML + CSS + JS puro | Arquivo único | Deploy: itch.io / GitHub Pages*
