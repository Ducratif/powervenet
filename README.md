<p align="center">
  <img src="powerevent_banner.png" alt="PowerEvent – GroupPNJ" width="512">
</p>

<h1 align="center">PowerEvent – GroupPNJ</h1>

<p align="center">
  Groupes PNJ dynamiques • Zones hostiles configurables • Système de récompenses intelligent
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=-lKa2WZUxZs">
    ▶️ Voir la vidéo de présentation
  </a>
</p>

---

## ⚡ Présentation

**PowerEvent** est un script FiveM orienté **événements PVE** : des groupes de PNJ hostiles apparaissent automatiquement dans des **zones de puissance** configurables.  
Les joueurs doivent nettoyer la zone avant la fin de l’attaque pour obtenir des récompenses ; s’ils fuient, ils ne gagnent rien et le groupe passe en **cooldown**.

Tout est piloté via `config.lua` : aucune ligne de code à toucher côté logique.

---

## 🧠 Fonctionnalités principales

- 🔥 **Groupes PNJ dynamiques**
  - Plusieurs groupes (ex. `facile`, `rude`, `ghost`, `demon`) avec :
    - Temps de respawn (`spawnTime` en minutes)
    - Nombre de PNJ (`pnj.count`)
    - Armes (`pnj.weapons`)
    - Modèles / tenues (`pnj.outfits`)
    - Position 3D de la zone (`position` en `vector3`)
- 🎯 **Zone d’engagement**
  - Distance de déclenchement configurable : `Config.Distance`
  - Si le joueur sort de la zone avant la fin → **aucune récompense**
- 🎁 **Récompenses intelligentes**
  - Raretés configurables : `common`, `typical`, `rare`, `legendary`
  - Chances de loot par groupe
  - Quantité min / max par item (`ItemValeur`)
  - Récompenses envoyées uniquement aux **participants restés dans la zone**
- 🧩 **Multi-langue FR / EN**
  - `Config.langage.choix = "fr"` ou `"en"`
  - Tous les textes (`notify`, logs, messages système) dans `Config.fr` / `Config.en`
- 🛰 **Blips dynamiques**
  - Affichage sur la carte de l’état du groupe :
    - 🟢 `disponible` – zone prête
    - 🔴 `en_cours` – événement actif
    - 🟡 `cooldown` – zone en repos
- 📜 **Logs automatiques**
  - Fichiers journaliers dans `logs/YYYY-MM-DD.log`
  - Fichier `reward_logs.txt` pour tracer chaque récompense
- 🛡 **Anti-abus**
  - Les récompenses ne sont données qu’aux joueurs :
    - Ayant participé au combat (`pnjMort`)
    - Présents dans la zone au moment de la validation
- 🔎 **Vérification de version**
  - Le script vérifie automatiquement si une nouvelle version est disponible et affiche un message dans la console.

---

## ✅ Dépendances

- **Framework :**
  - ESX (1.8 / Legacy)  
    Utilise : `ESX = exports['es_extended']:getSharedObject()`
- **Librairie :**
  - [`ox_lib`](https://github.com/overextended/ox_lib) — notifications (`ox_lib:notify`)

Aucune base de données n’est requise : tout passe par ESX et la config.

---

## 📁 Arborescence

```text
PowerEvent/
├─ fxmanifest.lua        # Déclaration de la ressource
├─ config.lua            # Configuration globale (groupes, items, textes)
├─ client/
│  └─ main.lua           # Spawn PNJ, IA, blips, détection de zone (client)
├─ server/
│  └─ main.lua           # Logique serveur, rewards, cooldowns, logs
└─ logs/
   ├─ .keep              # Fichier vide pour garder le dossier
   └─ 2025-..-..log      # Logs journaliers générés automatiquement
```

---

## 🚀 Installation

1. **Télécharger la ressource**
   - Depuis GitHub : onglet **Releases** → télécharger la dernière version (`PowerEvent-vX.X.X.zip`).
   - Extraire le dossier `PowerEvent` dans votre répertoire `resources`.

2. **Renommer le dossier (optionnel mais conseillé)**
   - Exemple : `PowerEvent` ou `[events]/PowerEvent`.
   - Le nom du dossier doit correspondre à celui que vous mettez dans `server.cfg`.

3. **Installer / vérifier les dépendances**
   - `es_extended` (ESX)
   - `ox_lib`

4. **Ajouter la ressource dans `server.cfg`**

   ```cfg
   ensure ox_lib
   ensure es_extended
   ensure PowerEvent
   ```

5. **Configurer la ressource**
   - Ouvrez `config.lua` et adaptez :
     - Langue (`Config.langage`)
     - Distance d’activation (`Config.Distance`)
     - Liste des items (`Config.ItemList`)
     - Groupes (`Config.Groups`)
     - Textes (`Config.fr` / `Config.en`)

6. **Redémarrer le serveur**
   - Redémarrez la ressource ou le serveur.
   - Surveiller la console pour vérifier qu’aucune erreur n’apparaît.

---

## ⚙️ Configuration détaillée (`config.lua`)

### 🌍 Langue

```lua
Config.langage = {
    choix = "fr" -- ou "en"
}
```

- `"fr"` → utilise les textes de `Config.fr`
- `"en"` → utilise les textes de `Config.en`

---

### 📏 Distance d’événement

```lua
Config.Distance = 50.0
```

- Distance (en mètres) autour de `Config.Groups[groupe].position`
- Sert à :
  - Déterminer **quel joueur** déclenche l’événement
  - Définir la zone à respecter pour **garder le droit à la récompense**

---

### 🎒 Items & raretés

```lua
Config.ItemList = {
    common  = {"burger", "water", "ciseaux_medicaux", "gants"},
    typical = {"money", "ammo-shotgun", "rod", "fish", "fish1", "fish2", "chiffon"},
    -- ...
}
```

- 4 catégories principales :
  - `common`
  - `typical`
  - `rare`
  - `legendary`
- Vous mettez ici les **noms exacts** de vos items ESX.

> 💡 Assurez-vous que tous les items existent dans votre base de données/inventaire ESX.

---

### 🎯 Configuration des groupes (`Config.Groups`)

Chaque groupe représente un **événement PNJ** complet.

Exemple : groupe `facile` et `rude` (extraits du script) :

```lua
Config.Groups = {
    facile = {
        spawnTime = 20, -- en minutes
        items = {
            common = { chance = 100 }, -- % de chance par rareté
            typical = { chance = 50 },
            rare = { chance = 0 },
            legendary = { chance = 0 }
        },
        pnj = {
            count = 10, -- Nombre de PNJ
            weapons = {"WEAPON_PISTOL"}, -- Armes possibles
            outfits = {"a_m_m_eastsa_02"} -- Modèles de ped
        },
        ItemValeur = { -- Quantité min/max par item
            burger  = {"1", "3"},
            water   = {"1", "2"},
            money   = {"500", "800"}
        },
        position = vector3(-155.4622, -1080.6492, 30.1394) -- Position de la zone
    },

    rude = {
        spawnTime = 40, -- en minutes
        items = {
            common = { chance = 100 },
            typical = { chance = 65 },
            rare = { chance = 10 },
            legendary = { chance = 1 }
        },
        pnj = {
            count = 15,
            weapons = {"WEAPON_MICROSMG"},
            outfits = { "a_m_m_hillbilly_01" }
        },
        ItemValeur = {
            burger            = {"1", "4"},
            water             = {"1", "3"},
            ciseaux_medicaux  = {"1", "1"},
            gants             = {"1", "1"},
            money             = {"1000", "2500"},
            rod               = {"1", "1"},
            fish              = {"1", "5"},
            fish1             = {"1", "3"},
            sponge            = {"1", "1"},
            WEAPON_PISTOL     = {"1", "1"},
            gpsill            = {"1", "1"}
        },
        position = vector3(-2306.3992, 393.1097, 175.0540)
    },

    -- ghost / demon sont aussi fournis dans le fichier complet
}
```

Autres groupes fournis dans le script :

| Groupe | PNJ | Armes principales          | spawnTime | Remarque                         |
|--------|-----|---------------------------|-----------|----------------------------------|
| facile | 10  | `WEAPON_PISTOL`           | 20 min    | Intro / facile pour petits groupes |
| rude   | 15  | `WEAPON_MICROSMG`         | 40 min    | Plus dense, récompenses variées |
| ghost  | 20  | `WEAPON_BATTLERIFLE`      | 100 min   | Niveau élevé, zone reculée      |
| demon  | 40  | `WEAPON_RAILGUN`          | 120 min   | End-game, rewards très puissants |

---

### ➕ Créer un nouveau groupe

1. Copier un bloc existant dans `Config.Groups`.
2. Renommer la clé (ex. `hardcore = { ... }`).
3. Adapter :
   - `spawnTime`
   - `pnj.count`, `pnj.weapons`, `pnj.outfits`
   - `ItemValeur`
   - `position`
4. Sauvegarder et redémarrer la ressource.

Dès que le groupe existe dans `Config.Groups`, il est pris en compte **automatiquement** par la logique serveur.

---

### 💬 Textes & notifications (`Config.fr` / `Config.en`)

En bas de `config.lua`, vous trouverez deux blocs :

```lua
Config.fr = {
    Sortie_de_zone = "Sortie de zone",
    Sortie_de_zone1 = "Tu as quitté la zone avant la fin du combat !",
    -- ...
}

Config.en = {
    Sortie_de_zone = "Left the zone",
    Sortie_de_zone1 = "You left the zone before the fight ended!",
    -- ...
}
```

Vous pouvez adapter tous les messages :
- logs console
- titres / descriptions des notifications `ox_lib`
- textes d’alerte, etc.

---

## 🎮 Fonctionnement in-game

1. Le serveur parcourt périodiquement `Config.Groups`.
2. Pour chaque groupe :
   - Vérifie s’il est :
     - libre
     - en cours
     - en cooldown
   - Envoie un blip **disponible** sur la carte.
3. Le joueur le plus proche de la zone (dans `Config.Distance`) peut déclencher l’événement :
   - Le serveur lui envoie l’événement `groupepnj:spawn`.
   - Le client crée les PNJ, les arme et les lance au combat.
4. À chaque mort de PNJ :
   - Le client informe le serveur (`groupepnj:pnjMort`).
   - Le serveur :
     - Comptabilise les kills
     - Suit les participants
     - Met à jour le nombre de PNJ restants
5. Un thread serveur vérifie régulièrement :
   - Qui est encore **dans la zone**
   - Si tout le monde est parti → le groupe passe en cooldown sans récompense
6. Quand tous les PNJ sont morts :
   - Le serveur identifie les joueurs **ayant participé** et **encore présents dans la zone**
   - Donne les récompenses via `RewardPlayer`
   - Log chaque récompense dans `reward_logs.txt`
   - Passe le groupe en cooldown, puis le libère à la fin du timer.

---

## 🧾 Logs & Debug

### Logs journaliers

- Chemin : `PowerEvent/logs/YYYY-MM-DD.log`
- Contenu :
  - Spawn des groupes
  - Cooldowns
  - Entrée / sortie de zone
  - Erreurs éventuelles
  - Informations sur les récompenses envoyées

### Logs de récompenses

- Fichier : `PowerEvent/reward_logs.txt`
- Format par ligne :

```text
[YYYY-MM-DD HH:MM:SS] Group: <nom_du_groupe> | Player: <Nom> [<Identifier>] | ID: <ServerID> received a reward.
```

> Utiles pour tracer les loots et vérifier qu’il n’y a pas d’abus.

---

## 🛠 Conseils & bonnes pratiques

- Adapter **les positions** des groupes à votre mapping & level design.
- Vérifier que tous vos items existent (`items` + `ItemValeur`).
- Commencer par des groupes faciles (`facile`) pour tester le flux complet.
- Lire les fichiers de logs en cas de bug, ils sont très verbeux.
- Ne pas mettre des `spawnTime` trop bas sur des groupes très lourds (beaucoup de PNJ) pour éviter la surcharge.

---

## 🤝 Support & communauté

Vous avez une question, un bug ou une suggestion d’amélioration ?  

<p align="center">
  <a href="https://discord.gg/kpD8pQBBWm">
    <img src="https://img.shields.io/badge/Discord-Ducratif%20Support-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Rejoindre le Discord">
  </a>
</p>

---

## 📜 Licence / Crédit

- Script créé par **Ducratif**
- Merci de **ne pas revendre** ce script ni le republier sans autorisation.
- Utilisation autorisée sur vos serveurs FiveM (publics ou privés).

---

## 🔗 Liens utiles

- 💾 GitHub : https://github.com/Ducratif/powervenet
- 🎬 Vidéo showcase : https://www.youtube.com/watch?v=-lKa2WZUxZs
- 💬 Support / Suggestions : https://discord.gg/kpD8pQBBWm
