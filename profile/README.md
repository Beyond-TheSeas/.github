<p align="center">
  <img src="wordmark.png" alt="Beyond the Seas" width="680">
</p>

<p align="center">
  <img src="mark.png" alt="" width="72">
</p>

<p align="center">
  <b>Un RPG One Piece sur Minecraft 1.12.2</b> · <b>A One Piece RPG on Minecraft 1.12.2</b><br>
  Forge · Mohist · Bukkit
</p>

<p align="center">
  <a href="#français">Français</a> · <a href="#english">English</a>
</p>

---

## Français

Beyond the Seas est un serveur RPG inspiré de One Piece : navigation entre les îles, combats à base de sorts, quêtes, PNJ et cinématiques. Cette organisation regroupe le code qui le fait tourner.

### Architecture

| Couche | Rôle | Dépôts |
| --- | --- | --- |
| **Client et serveur Forge** | Mécaniques de jeu, interface, modèles et cinématiques. | [Mods](#mods) |
| **Serveur Mohist (Bukkit)** | Sorts, objets RPG, régions et permissions. | [Plugins](#plugins) |
| **Outils de production** | Création et vérification du contenu. | [Outils](#outils) |

### Mods

Les dépôts de mods sont privés.

**Gameplay**

| Dépôt | Description |
| --- | --- |
| [BTS Core](https://github.com/Beyond-TheSeas/BTS-Core) | Cœur du serveur : duels et arènes, groupes, quêtes, boutiques, récompenses et craft lié à MMOItems. |
| [BTS Combat](https://github.com/Beyond-TheSeas/BTS-Combat) | Barre de sorts de combat, temps de recharge et raccourcis par joueur. |
| [BTS Stats](https://github.com/Beyond-TheSeas/BTS-Stats) | Points à répartir entre endurance, dégâts, résistance, vitalité et force. |
| [BTS Log Pose](https://github.com/Beyond-TheSeas/BTS-LogPose) | Découverte des îles et cap vers East Blue, Grand Line et New World. |
| [DynamX Ship Addon](https://github.com/Beyond-TheSeas/BTS-DynamXShipAddon) | Navires DynamX : la barre tourne en gouvernant, le gouvernail suit. |
| [BTS Voice](https://github.com/Beyond-TheSeas/BTS-Voice) | Voix de proximité, avec choix du micro, de la sortie et du rayon. |

**Interface et cartes**

| Dépôt | Description |
| --- | --- |
| [BTS UI](https://github.com/Beyond-TheSeas/BTS-UI) | Nombres de dégâts flottants et animations de l'interface. |
| [BTS Map](https://github.com/Beyond-TheSeas/BTS-Map) | Carte 3D ; les zones non découvertes restent dans le brouillard. |
| [Dynmap](https://github.com/Beyond-TheSeas/BTS-Dynmap) | Carte du monde consultable dans un navigateur. |

**PNJ, modèles et cinématiques**

| Dépôt | Description |
| --- | --- |
| [Custom NPC](https://github.com/Beyond-TheSeas/BTS-CustomNPC) | PNJ, dialogues et quêtes posés dans le monde. |
| [Gecko Addon](https://github.com/Beyond-TheSeas/BTS-Gecko-Addon) | Modèles GeckoLib sur les PNJ, avec animations d'attente et de marche. |
| [Metamorph](https://github.com/Beyond-TheSeas/BTS-Metamorph) | Transformation en créatures, avec leurs capacités quand elles sont prévues. |
| [Animation](https://github.com/Beyond-TheSeas/BTS-Animation) | Modèles Blockbench animés, utilisables comme transformations. |
| [Blockbuster](https://github.com/Beyond-TheSeas/BTS-Blockbuster) | Scènes, acteurs et enregistrement pour les cinématiques. |
| [Aperture](https://github.com/Beyond-TheSeas/BTS-Aperture) | Caméras et mouvements de travelling. |
| [McLib](https://github.com/Beyond-TheSeas/BTS-McLib) | Bibliothèque commune de Metamorph, Blockbuster, Aperture et Animation. |
| [Armourer's Workshop](https://github.com/Beyond-TheSeas/BTS-Armourers-Workshop) | Armures et skins dessinés, portés par les joueurs. |

**Client et infrastructure**

| Dépôt | Description |
| --- | --- |
| [Launcher](https://github.com/Beyond-TheSeas/BTSLauncher) | Lanceur : vérifie les mods, met à jour le client et applique les réglages. |
| [Resource Pack](https://github.com/Beyond-TheSeas/BTS-Resource-Pack) | Pack de textures officiel ; `start.bat` le compacte avec PackSquash. |
| [Git Backup](https://github.com/Beyond-TheSeas/BTS-GitBackup) | Sauvegarde du serveur en archives locales, avec envoi SFTP possible. |

**En développement / phase de test**

| Dépôt | Description | Statut |
| --- | --- | --- |
| [BTS Melee](https://github.com/Beyond-TheSeas/BTS-melee) | Combat au corps à corps : combos au clic gauche propres à chaque arme, animations semi-procédurales et parade / garde. | 🚧 En développement / phase de test |
| [BTS Photon 2](https://github.com/Beyond-TheSeas/BTS-photon-2) | Port de Photon 2 (effets visuels et éditeur de particules de KilaBash) sur Minecraft 1.12.2. | 🚧 En développement / phase de test |

### Plugins

| Dépôt | Description | Accès |
| --- | --- | --- |
| [MagicSpells](https://github.com/Beyond-TheSeas/MagicSpells-BTSCUSTOM) | Sorts sur 1.12.2, particules, et dégâts transmis à MMOItems. | Public |
| [MMOItems](https://github.com/Beyond-TheSeas/Bts-mmoitem) | Objets RPG, gemmes, forge, fourneau et coffre. | Privé |
| [BlockRegen](https://github.com/Beyond-TheSeas/BlockRegen-BTS) | Les blocs minés repoussent selon des presets, objets MMOItems compris. | Public |
| [VarLight](https://github.com/Beyond-TheSeas/VarLight-BTS) | Transforme un bloc en source de lumière, sans torche. | Public |
| [WorldGuard](https://github.com/Beyond-TheSeas/WorldGuard-BTS) | Régions protégées ; le Guava du plugin est isolé pour démarrer sur Mohist. | Public |
| [GroupManager](https://github.com/Beyond-TheSeas/GroupManager-BTS) | Permissions par groupe et par monde, en fichiers ou en base. | Public |
| [BTS Prefix](https://github.com/Beyond-TheSeas/BTS-Prefix) | Envoie les préfixes GroupManager aux clients Forge. | Privé |

### Outils

| Dépôt | Description | Accès |
| --- | --- | --- |
| [Snowstorm MCP](https://github.com/Beyond-TheSeas/snowstorm-mcp) | Serveur MCP qui permet à une IA de concevoir, modifier, prévisualiser et vérifier les particules Blockbuster sans casser les fichiers. | Public |

---

## English

Beyond the Seas is a One Piece-inspired RPG server: island-to-island sailing, spell-based combat, quests, NPCs and cinematics. This organization holds the code that runs it.

### Architecture

| Layer | Role | Repositories |
| --- | --- | --- |
| **Forge client and server** | Gameplay mechanics, interface, models and cinematics. | [Mods](#mods-1) |
| **Mohist server (Bukkit)** | Spells, RPG items, regions and permissions. | [Plugins](#plugins-1) |
| **Production tools** | Building and checking content. | [Tools](#tools) |

### Mods

Mod repositories are private.

**Gameplay**

| Repository | Description |
| --- | --- |
| [BTS Core](https://github.com/Beyond-TheSeas/BTS-Core) | Server core: duels and arenas, parties, quests, shops, rewards and MMOItems-linked crafting. |
| [BTS Combat](https://github.com/Beyond-TheSeas/BTS-Combat) | Combat spell bar, cooldowns and per-player keybinds. |
| [BTS Stats](https://github.com/Beyond-TheSeas/BTS-Stats) | Points to spend on stamina, damage, resistance, vitality and strength. |
| [BTS Log Pose](https://github.com/Beyond-TheSeas/BTS-LogPose) | Island discovery and heading toward East Blue, Grand Line and New World. |
| [DynamX Ship Addon](https://github.com/Beyond-TheSeas/BTS-DynamXShipAddon) | DynamX ships: the wheel turns as you steer and the rudder follows. |
| [BTS Voice](https://github.com/Beyond-TheSeas/BTS-Voice) | Proximity voice chat with microphone, output and range settings. |

**Interface and maps**

| Repository | Description |
| --- | --- |
| [BTS UI](https://github.com/Beyond-TheSeas/BTS-UI) | Floating damage numbers and interface animations. |
| [BTS Map](https://github.com/Beyond-TheSeas/BTS-Map) | 3D map; undiscovered areas stay under fog. |
| [Dynmap](https://github.com/Beyond-TheSeas/BTS-Dynmap) | World map viewable in a web browser. |

**NPCs, models and cinematics**

| Repository | Description |
| --- | --- |
| [Custom NPC](https://github.com/Beyond-TheSeas/BTS-CustomNPC) | NPCs, dialogues and quests placed in the world. |
| [Gecko Addon](https://github.com/Beyond-TheSeas/BTS-Gecko-Addon) | GeckoLib models on NPCs, with idle and walk animations. |
| [Metamorph](https://github.com/Beyond-TheSeas/BTS-Metamorph) | Morph into creatures, with their abilities where defined. |
| [Animation](https://github.com/Beyond-TheSeas/BTS-Animation) | Animated Blockbench models, usable as morphs. |
| [Blockbuster](https://github.com/Beyond-TheSeas/BTS-Blockbuster) | Scenes, actors and recording for cinematics. |
| [Aperture](https://github.com/Beyond-TheSeas/BTS-Aperture) | Cameras and dolly movements. |
| [McLib](https://github.com/Beyond-TheSeas/BTS-McLib) | Shared library for Metamorph, Blockbuster, Aperture and Animation. |
| [Armourer's Workshop](https://github.com/Beyond-TheSeas/BTS-Armourers-Workshop) | Custom-drawn armor and skins worn by players. |

**Client and infrastructure**

| Repository | Description |
| --- | --- |
| [Launcher](https://github.com/Beyond-TheSeas/BTSLauncher) | Launcher: checks mods, updates the client and applies settings. |
| [Resource Pack](https://github.com/Beyond-TheSeas/BTS-Resource-Pack) | Official texture pack; `start.bat` compresses it with PackSquash. |
| [Git Backup](https://github.com/Beyond-TheSeas/BTS-GitBackup) | Server backups to local archives, with optional SFTP upload. |

**In development / test phase**

| Repository | Description | Status |
| --- | --- | --- |
| [BTS Melee](https://github.com/Beyond-TheSeas/BTS-melee) | Melee combat: per-weapon left-click combos, semi-procedural animations and parry / guard. | 🚧 In development / test phase |
| [BTS Photon 2](https://github.com/Beyond-TheSeas/BTS-photon-2) | Port of Photon 2 (KilaBash's visual effects and particle editor) to Minecraft 1.12.2. | 🚧 In development / test phase |

### Plugins

| Repository | Description | Access |
| --- | --- | --- |
| [MagicSpells](https://github.com/Beyond-TheSeas/MagicSpells-BTSCUSTOM) | Spells on 1.12.2, particles, and damage handed to MMOItems. | Public |
| [MMOItems](https://github.com/Beyond-TheSeas/Bts-mmoitem) | RPG items, gems, forge, furnace and chest. | Private |
| [BlockRegen](https://github.com/Beyond-TheSeas/BlockRegen-BTS) | Mined blocks regrow from presets, MMOItems drops included. | Public |
| [VarLight](https://github.com/Beyond-TheSeas/VarLight-BTS) | Turns a block into a light source without a torch. | Public |
| [WorldGuard](https://github.com/Beyond-TheSeas/WorldGuard-BTS) | Protected regions; the plugin's Guava is isolated so it starts on Mohist. | Public |
| [GroupManager](https://github.com/Beyond-TheSeas/GroupManager-BTS) | Per-group and per-world permissions, in files or a database. | Public |
| [BTS Prefix](https://github.com/Beyond-TheSeas/BTS-Prefix) | Sends GroupManager prefixes to Forge clients. | Private |

### Tools

| Repository | Description | Access |
| --- | --- | --- |
| [Snowstorm MCP](https://github.com/Beyond-TheSeas/snowstorm-mcp) | MCP server that lets an AI design, edit, preview and verify Blockbuster particles without breaking the files. | Public |
