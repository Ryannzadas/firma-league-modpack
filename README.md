<div align="center">

<img src="./.github/readme/banner.webp" alt="Firma League Modpack & Server Repository — Cobblemon NeoForge 1.21.1 v2.8.0" width="100%" />

<p>
  <a href="https://poke-firma.vercel.app/"><img src="https://img.shields.io/badge/Portal_da_Liga-poke--firma.vercel.app-f59e0b?style=for-the-badge&logo=vercel&logoColor=0b0f17" alt="Abrir o portal da Firma League" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Minecraft-1.21.1-62B47A?style=flat-square&logo=minecraft&logoColor=white" alt="Minecraft 1.21.1" />
  <img src="https://img.shields.io/badge/NeoForge-21.1.248+-E67E22?style=flat-square" alt="NeoForge" />
  <img src="https://img.shields.io/badge/Cobblemon-1.8.4-10B981?style=flat-square" alt="Cobblemon 1.8.4" />
  <img src="https://img.shields.io/badge/Modpack-v2.8.0_(130_mods)-F59E0B?style=flat-square" alt="Versão 2.8.0" />
  <img src="https://img.shields.io/badge/KubeJS-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="KubeJS" />
  <img src="https://img.shields.io/badge/Create_·_Mekanism_·_Powah_·_AE2-38BDF8?style=flat-square" alt="Engenharia Tech" />
  <img src="https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 21" />
</p>

</div>

---

## A Grande Convergência

O repositório oficial da **Firma League (v2.8.0)** reúne as configurações, datapacks, receitas KubeJS, scripts de empacotamento Packwiz e a ponte de integração em tempo real entre o servidor dedicado de **Minecraft 1.21.1 (NeoForge)** e o portal **[poke-firma.vercel.app](https://poke-firma.vercel.app/)**.

Na lore da campanha (*"A Anomalia das 4 Regiões"*), uma ruptura espaço-temporal fundiu fragmentos de **Kanto, Johto, Hoenn e Sinnoh** num mesmo continente, trazendo ginásios, vilas Cobbleverse BCA, santuários lendários, tocas de Raid, masmorras e as quatro mecânicas competitivas (**Mega Evolução, Terastal, Z-Moves e Dynamax**). Como o pulso da fenda queimou a tecnologia antiga da Silph Co. e da Devon Corp, os treinadores precisam reconstruir a infraestrutura da Liga através de **4 Eras de Engenharia**, equilibradas para a rotina de quem trabalha ("filosofia CLT", sem grind maçante e com baús individualizados via **Lootr**).

---

## As 4 Temporadas e Eras da Engenharia

| Temporada | Região & Campanha PvE | Level Cap | Era Tecnológica (KubeJS) | Torneio Oficial PvP |
|---|---|:-:|---|---|
| **1. Liga Kanto** | 8 Ginásios (Brock Nv. 15 → Giovanni) + Elite Four, Campeão Blue e Templo de Mew | **Nv. 60** | **Era Cinética (Create 6.0):** prensas mecânicas, chapas de ferro, ligas de andesita e circuitos básicos com bioenergia de Apricorns para Pokébolas Tier 2, PC e Healing Machine. | **1ª Copa Kanto** — 6v6 Singles (até 1 Mega e/ou 1 Terastal por partida) |
| **2. Liga Johto** | 8 Ginásios (Falkner → Clair), Radio Tower, *Burned/Bell Tower*, *Whirl Islands* e Lance | **Nv. 75** | **Era Termodinâmica (Mekanism + Powah!):** câmara metalúrgica e *Energizing Orb* para Aço Energizado, Pokébolas Tier 3, Mega Bracelet, Tera Orb, Link Cable e Ability Capsules. | **2ª Copa Johto** — 6v6 Singles + Defesa dos Ginásios |
| **3. Liga Hoenn** | 8 Ginásios (Roxanne → Wallace), Templos dos Regis, *Abyssal Cave*, *Magma Chamber*, *Sky Pillar* e Steven | **Nv. 90** | **Era Quântica & Omni Ring (AE2 + Mega Showdown):** fusão de Mega Bracelet, Z-Power Ring, Dynamax Band e Tera Orb no **Omni Ring 4-em-1**, mais PC Portátil Quântico (`box_link`). | **3ª Copa Hoenn** — 6v6 Singles ou 4v4 Doubles VGC |
| **4. Liga Sinnoh** | 8 Ginásios (Roark → Volkner), Três Lagos, *Spear Pillar*, *Hall of Origin* e Campeã Cynthia | **Nv. 100** | **Era Genética:** síntese da **Master Ball**, **Silver/Golden Bottle Caps** (Hyper Training IV 31), **Ability Patches** e calibração de DPS no **Boneco de Treino (`target_dummy`)**. | **Grande Final Mundial & Copa Ubers** — Nv. 100 |

---

## Ponte em tempo real com o portal web (`poke-firma.vercel.app`)

O script [`kubejs/server_scripts/web_sync_bridge.js`](./kubejs/server_scripts/web_sync_bridge.js) conecta o servidor Minecraft ao Cloud Firestore e às Serverless Functions do portal via header `X-Minecraft-Secret`:

```mermaid
flowchart LR
    subgraph MC["Servidor Minecraft (NeoForge 1.21.1)"]
        CBL["Cobblemon 1.8.4 + RCTMod 0.19.2"] --> KJS["KubeJS · web_sync_bridge.js"]
    end
    subgraph WEB["poke-firma.vercel.app (Vercel + Firebase)"]
        API["/api/minecraft/link · /sync · /tournament"] --> FS["Cloud Firestore (onSnapshot)"]
    end
    KJS -->|"X-Minecraft-Secret"| API
```

1. **Vinculação de conta (`/vincular`):** gera no chat um token de uso único (ex.: `FIRMA-8K2P`, válido por 1 hora). Ao colar o código em `poke-firma.vercel.app/perfil`, o treinador recebe o selo **Verificado ✓** e um **Trainer ID sequencial (`TR-001`, `TR-002`...)**.
2. **Sincronização ao vivo (`/sincronizar` + gatilhos automáticos):** atualiza no site, a cada login, captura, evolução, ovo chocado ou fim de luta, as **insígnias conquistadas**, **Level Cap**, **Pokédex (vistos e capturados)**, **Time Atual** (6 Pokémon com IVs, EVs, golpes, item segurado, natureza, habilidade, Tera e Shiny) e todas as **Boxes do PC**.
3. **Torneios automatizados (`MD1` e `MD3`):** quando dois jogadores com partida aberta na chave batalham no servidor, o placar, os KOs e os 6 Pokémon usados por cada treinador são enviados sozinhos para o site, avançando séries Melhor de 1 ou Melhor de 3 sem digitação manual.

---

## Pilares do Modpack (`v2.8.0`)

| Frente | Destaques (130 mods no cliente / 115 no servidor) |
|---|---|
| **Cobblemon & Competitivo** | `Cobblemon 1.8.4` com **1.025 tabelas de spawn Cobbleverse**, `Mega Showdown` + `Z-A Mega` (83 Mega Stones + Omni Ring), `Radical Cobblemon Trainers (RCTMod 0.19.2)`, `Cobblemon Raid Dens`, `MissingMons`, `Cobbreeding`, `SimpleTMs`, `Cobblemon Utility+` e `Only Bottle Caps`, `Battle Extras`, `Effectiveness`, `PokéNav`, `Wiki GUI (/pwiki)` e `CobbleDollars`. |
| **Masmorras & Lendários** | `Legendary Monuments`, `Myths and Legends`, `Cobblemon Legendary Structures`, `Dungeons and Taverns`, `Repurposed Structures`, `Artifacts`, `Simply Swords` (Forja Rúnica), `Target Dummy`, `Lootr` (baús individuais) e `Sparse Structures` (anti-colisão com vilas e ginásios). |
| **Engenharia & Logística** | `Create 6.0.10` + `Crafts & Additions`, `Mekanism 10.7.19` (+ Generators & Tools), `Powah! 6.2.10`, `Applied Energistics 2`, `Industrial Foregoing`, `Tom's Simple Storage`, `Better Furnaces Reforged`, `Sophisticated Backpacks & Storage`, `Traveler's Backpack` e `Carry On`. |
| **Navegação & Desempenho** | `Xaero's Minimap & World Map`, `Waystones`, `Explorer's & Nature's Compass`, `FTB Quests`, `FTB Ultimine`, `Jade`, `JEI`, `Sodium`, `Iris Shaders`, `Lithium`, `FerriteCore`, `ModernFix`, `EntityCulling` e `ImmediatelyFast`. |

---

## Arquitetura do repositório

```text
firma-league-modpack/
├── docs/
│   ├── MODLIST_E_INSTALACAO.md       # catálogo categorizado dos 130 mods e guia passo a passo
│   ├── HISTORIA_E_RP_FIRMA_LEAGUE.md # lore "A Anomalia das 4 Regiões" e as 4 Eras da Engenharia
│   ├── REGRAS_LIGA_POKEMON.md        # regulamento das 4 temporadas, Level Caps, Clauses e torneios
│   └── WEB_INTEGRATION_SPEC.md       # contratos JSON e arquitetura do web_sync_bridge.js
├── kubejs/
│   ├── server_scripts/               # receitas das 4 Eras, progressão e web_sync_bridge.js
│   └── config/                       # configurações do KubeJS
├── config/                           # ajustes finos de Cobblemon, RCTMod, Catch Rate, Xaero's e FTB Quests
├── defaultconfigs/                   # regras padrão do mundo e progressão de treinadores
├── server/
│   ├── datapacks/                    # líderes de ginásio, vilas Cobbleverse BCA e 1.025 tabelas de spawn
│   ├── server.properties             # propriedades do servidor dedicado
│   └── start-server.bat / .sh        # scripts de inicialização com flags JVM otimizadas
├── packwiz/                          # automação de builds de cliente, servidor e quests em Python/PowerShell
├── build_neoforge/                   # overrides de cliente/servidor empacotados
└── MODLIST.md                        # relação técnica bruta dos 130 arquivos .jar, Mod IDs e versões
```

---

## Como instalar e subir o servidor

### 1. Requisitos de ambiente

- **Minecraft:** `1.21.1` com **NeoForge `21.1.248+`**
- **Java:** **Java 21** (obrigatório para o Minecraft 1.21.1)
- **Memória RAM:** `4 GB a 6 GB` (`-Xmx6G`) no cliente · `6 GB a 8 GB` (`-Xmx8G`) no servidor dedicado

### 2. Instalar no cliente (CurseForge, Prism Launcher ou Modrinth App)

1. Crie uma instância **Minecraft 1.21.1** com **NeoForge `21.1.248+`** e aloque entre `4096 MB` e `6144 MB` de RAM.
2. Importe o pacote gerado pelos scripts em `packwiz/` (ou copie `config/`, `defaultconfigs/`, `kubejs/` e os mods listados em [`docs/MODLIST_E_INSTALACAO.md`](./docs/MODLIST_E_INSTALACAO.md)).
3. Entre no servidor e execute `/vincular` para emitir seu `Trainer ID` em [poke-firma.vercel.app](https://poke-firma.vercel.app/).

### 3. Subir o servidor dedicado

```bash
git clone https://github.com/Ryannzadas/firma-league-modpack.git
cd firma-league-modpack/server
# No Windows:
./start-server.bat
# No Linux:
chmod +x start-server.sh && ./start-server.sh
```

<details>
<summary><b>Scripts de automação e empacotamento</b> (<code>packwiz/</code>)</summary>
<br />

A pasta `packwiz/` automatiza a montagem das receitas KubeJS, árvore do FTB Quests, tabelas de loot e pacotes ZIP de cliente e servidor:

| Script | Função |
|---|---|
| `packwiz/build-modpack.ps1` | Pipeline principal no Windows para validar e empacotar o modpack. |
| `packwiz/build_neoforge_recipes_and_core.py` | Gera as receitas integradas das 4 Eras (Create + Mekanism + Powah + AE2 + Cobblemon). |
| `packwiz/build_full_quests.py` | Constrói os capítulos e missões do FTB Quests alinhados aos 4 Atos da campanha. |
| `packwiz/exploration_loot.py` | Configura os *Global Loot Modifiers* de pedras evolutivas, TMs, vitaminas e Tera Shards em masmorras. |
| `packwiz/build_neoforge_zip.py` e `build_server_pack.py` | Empacotam o cliente (`130 mods`) e o servidor dedicado (`115 mods`, removendo mods exclusivamente visuais). |

</details>

<details>
<summary><b>Resumo das Clauses competitivas da Firma League</b> (Smogon / Showdown)</summary>
<br />

- **Species Clause:** proibido repetir dois Pokémon com o mesmo número da Pokédex Nacional no mesmo time.
- **Sleep Clause:** no máximo 1 Pokémon adversário dormindo por vez por ação direta do jogador (*Rest* do próprio oponente não conta).
- **Evasion & OHKO Clause:** proibidos golpes de aumento direto de evasão (*Double Team*, *Minimize*) e movimentos de nocaute instantâneo (*Fissure*, *Guillotine*, *Horn Drill*, *Sheer Cold*).
- **Bag Items Clause:** proibido usar itens de cura da mochila durante duelos PvP; apenas *Held Items* segurados pelo Pokémon são válidos.
- **Limite de fenômenos por partida:** até **1 Mega Evolução E/OU 1 Terastal/Z-Move** por confronto nas Copas Kanto, Johto e Hoenn (*Mega Rayquaza*, *Mega Mewtwo X/Y* e *Primals* ficam reservados à Copa Ubers em Sinnoh).

</details>

---

<div align="center">

<a href="https://hydra-labs-studio.vercel.app">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./public/hydra-labs-selo-escuro.svg" />
    <img src="./public/hydra-labs-selo-claro.svg" alt="Desenvolvido por Hydra Labs" height="28" />
  </picture>
</a>

<sub>Projeto de comunidade e fãs, sem vínculo com Nintendo, Game Freak, Creatures, The Pokémon Company ou Mojang Studios.</sub>

</div>
