# Architecture technique — PWA Audioguide MAD

> Vision d'ensemble pour les Lots 1, 2 et leur intégration avec le Lot 3  
> Dernière mise à jour : 2026-12-08

---

## 1. Vue d'ensemble

```
┌─────────────────────────────────────────────────────────┐
│                    VISITEUR                              │
│              (smartphone ou audioguide)                  │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│              PWA — Progressive Web App                  │
│  ┌──────────┐ ┌──────────┐ ┌───────────┐ ┌──────────┐  │
│  │  Player  │ │Navigation│ │Transcripts│ │  Offline  │  │
│  │  Audio   │ │  POI     │ │  FR / EN  │ │  Cache   │  │
│  └──────────┘ └──────────┘ └───────────┘ └──────────┘  │
│                   Service Worker                        │
└──────────────────────┬──────────────────────────────────┘
                       │
          ┌────────────┴────────────┐
          ▼                         ▼
┌──────────────────┐    ┌──────────────────────────┐
│   CMS (Lot 3)    │    │   CDN / Stockage audio   │
│                  │    │                          │
│ - Gestion POI    │    │ - Fichiers audio FR/EN   │
│ - Contenus texte │    │ - Format optimisé (mp3)  │
│ - Métadonnées    │    │ - Format master (wav)    │
│ - Statistiques   │    │ - Habillages sonores     │
└──────────────────┘    └──────────────────────────┘
```

## 2. Pipeline de production des contenus (Lots 1 & 2)

```
Phase 1 : RECHERCHE                Phase 2 : ÉCRITURE              Phase 3 : PRODUCTION
─────────────────────              ──────────────────               ──────────────────────
                                                                   
┌─────────────────┐                ┌─────────────────┐             ┌─────────────────┐
│ Documentation   │                │ Scripts FR      │             │ ElevenLabs TTS  │
│ MAD             │───────────────▶│ (30 ou 20 POI)  │────────────▶│ ou Studio       │
│ - Cartels       │                │                 │             │ - 2 voix/langue │
│ - Dossiers      │                │ Skill:          │             │ - 4 profils     │
│ - Pré-sélection │                │ ecriture-audio  │             └────────┬────────┘
└─────────────────┘                └─────────────────┘                      │
                                                                           ▼
┌─────────────────┐                ┌─────────────────┐             ┌─────────────────┐
│ Open Data       │                │ Traduction EN   │             │ Habillage       │
│ - POP/Joconde   │                │ (natifs pro)    │             │ sonore          │
│ - madparis.fr   │                │                 │             │ - Freesound.org │
│ - Gallica       │                │                 │             │ - CC0 / CC-BY   │
└─────────────────┘                └─────────────────┘             └────────┬────────┘
                                                                           ▼
                                                                   ┌─────────────────┐
                                                                   │ Post-production  │
                                                                   │ - Mixage         │
                                                                   │ - Mastering      │
                                                                   │ - Export multi   │
                                                                   │   mp3/ogg/wav    │
                                                                   │                  │
                                                                   │ Skill:           │
                                                                   │ direction-artist.│
                                                                   └────────┬────────┘
                                                                            ▼
                                                                   ┌─────────────────┐
                                                                   │ LIVRABLES       │
                                                                   │ - Audio master   │
                                                                   │ - Audio optimisé │
                                                                   │ - Transcriptions │
                                                                   │   FR + EN        │
                                                                   └─────────────────┘
```

## 3. Structure des données — POI

Chaque Point d'Intérêt (POI) est un objet structuré :

```json
{
  "id": "poi-001",
  "parcours": "decouverte",
  "ordre": 1,
  "titre": {
    "fr": "Bienvenue au musée des Arts décoratifs",
    "en": "Welcome to the Museum of Decorative Arts"
  },
  "localisation": {
    "etage": 3,
    "aile": "Lefuel",
    "salle": 2,
    "periode": "Moyen Âge — Renaissance"
  },
  "oeuvre": {
    "titre": "Titre de l'œuvre",
    "artiste": "Artiste ou manufacture",
    "date": "vers 1400",
    "materiaux": "Bois, ivoire, dorure",
    "numero_inventaire": "PE 123"
  },
  "audio": {
    "fr": {
      "voix_1": { "url": "/audio/fr/poi-001-v1.mp3", "duree_sec": 118 },
      "voix_2": { "url": "/audio/fr/poi-001-v2.mp3", "duree_sec": 121 }
    },
    "en": {
      "voix_1": { "url": "/audio/en/poi-001-v1.mp3", "duree_sec": 115 },
      "voix_2": { "url": "/audio/en/poi-001-v2.mp3", "duree_sec": 119 }
    }
  },
  "transcription": {
    "fr": "Texte complet de la narration française...",
    "en": "Full text of the English narration..."
  },
  "orientation_suivant": {
    "fr": "Dirigez-vous maintenant vers la salle 3...",
    "en": "Now head towards room 3..."
  },
  "iconographie": {
    "image_principale": "/img/poi-001.jpg",
    "credits": "© MAD / Jean Tholance"
  },
  "metadata": {
    "duree_cible_sec": 120,
    "mots_cles": ["Moyen Âge", "ivoire", "coffret"],
    "theme_fil_rouge": "Les objets du quotidien au Moyen Âge"
  }
}
```

## 4. Organisation des fichiers audio

```
audio/
├── decouverte/
│   ├── fr/
│   │   ├── master/           # WAV non compressé
│   │   │   ├── poi-001-v1.wav
│   │   │   └── poi-001-v2.wav
│   │   └── optimise/         # Prêts à diffuser
│   │       ├── mp3/
│   │       │   ├── poi-001-v1.mp3
│   │       │   └── poi-001-v2.mp3
│   │       ├── ogg/
│   │       └── aiff/
│   └── en/
│       ├── master/
│       └── optimise/
├── famille/
│   ├── fr/
│   │   ├── master/
│   │   └── optimise/
│   └── en/
│       ├── master/
│       └── optimise/
└── sfx/                      # Habillage sonore partagé
    ├── ambiances/
    ├── bruitages/
    └── musiques/
```

## 5. Organisation du repo

```
PWA/
├── .claude/
│   └── skills/
│       ├── ecriture-audio-musee.md      # Skill : écriture de scripts audio
│       └── direction-artistique-audio.md # Skill : direction artistique
├── docs/
│   ├── ROADMAP.md
│   ├── ARCHITECTURE.md
│   ├── GITHUB_RESOURCES.md
│   ├── lot-1/
│   │   ├── PRD.md
│   │   ├── STORIES.md
│   │   └── CONTENT_PLAN.md
│   ├── lot-2/
│   │   ├── PRD.md
│   │   ├── STORIES.md
│   │   └── CONTENT_PLAN.md
│   └── skills/
│       └── SKILLS_GUIDE.md
├── content/                              # Contenus de production
│   ├── decouverte/
│   │   ├── conception-generale/
│   │   │   ├── trame-scenariste.md
│   │   │   └── liste-poi.md
│   │   ├── scripts/
│   │   │   ├── fr/
│   │   │   │   ├── poi-001-intro.md
│   │   │   │   ├── poi-002.md
│   │   │   │   └── ...
│   │   │   └── en/
│   │   └── notes-production/
│   │       ├── casting.md
│   │       ├── habillage-sonore.md
│   │       └── post-production.md
│   └── famille/
│       ├── conception-generale/
│       ├── scripts/
│       └── notes-production/
├── audio/                                # Fichiers audio (gitignore — LFS ou externe)
├── .gitignore
└── Annexes/                              # Documents source du marché
    ├── CCTP_Lots 1-2.pdf
    ├── Annexe 1_ Plan de visite MAD 2026.pdf
    └── Annexe 2_Retroplanning projet.xlsx
```

## 6. Stratégie offline (contraintes WiFi MAD)

Le CCTP mentionne que la couverture WiFi est "en cours de déploiement". L'architecture doit fonctionner sans WiFi fiable :

1. **Pré-téléchargement** : le visiteur télécharge le parcours complet à l'entrée (WiFi d'accueil) ou avant la visite
2. **Service Worker** : cache les fichiers audio et les données POI pour une utilisation 100% offline
3. **Taille estimée** : ~300 Mo par parcours/langue (30 POI × ~8 Mo par fichier mp3 192kbps × 2 min)
4. **Fallback** : audioguides physiques (Lot 4) pour les visiteurs sans smartphone

## 7. Formats de livraison

| Format | Usage | Bitrate/Qualité |
|--------|-------|-----------------|
| WAV | Master (archivage, Lot 4) | 44.1 kHz / 16 bit |
| MP3 | PWA — streaming/cache | 192 kbps |
| OGG | PWA — fallback navigateurs | 192 kbps |
| AIFF | Audioguides physiques (Lot 4) | 44.1 kHz / 16 bit |

## 8. Conventions de nommage

```
{parcours}-{poi_number}-{langue}-{voix}.{format}

Exemples :
decouverte-001-fr-v1.mp3
decouverte-001-en-v2.ogg
famille-015-fr-v1.wav
```
