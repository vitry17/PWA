# Ressources GitHub & Open Source

> Repos gratuits avec licences compatibles usage commercial  
> Dernière mise à jour : 2026-12-08

---

## 1. PWA Audioguide — Plateformes complètes

### AudioGuideKit (player-react) ⭐ Recommandé
- **Repo** : [audioguidekit/player-react](https://github.com/audioguidekit/player-react)
- **Licence** : MIT
- **Stack** : React, PWA, offline-first, self-hosted
- **Ce qu'il fait** : Player audio guide complet pour musées, galeries, institutions culturelles. Fonctionne hors ligne.
- **Pertinence** : Base idéale pour le Lot 3 / intégration des contenus audio des Lots 1 & 2.
- **Site** : [audioguidekit.org](https://audioguidekit.org/)

### appmuseus
- **Repo** : [humbertblanco/appmuseus](https://github.com/humbertblanco/appmuseus)
- **Licence** : MIT
- **Stack** : Laravel, Filament, Tailwind CSS
- **Ce qu'il fait** : App web audioguide multilingue avec QR codes, descriptions audio, support langue des signes, statistiques visiteurs.
- **Pertinence** : Modèle de CMS pour gestion des contenus audio multilingues.

### SmartCompanion audioguide-app
- **Repo** : [smartcompanion-app/audioguide-app](https://github.com/smartcompanion-app/audioguide-app)
- **Licence** : BSD-2-Clause ⚠️ (compatible commercial mais vérifier les clauses)
- **Stack** : PWA
- **Ce qu'il fait** : PWA pour musées et institutions culturelles, support offline optionnel.

### WalkingTour (avec ElevenLabs)
- **Repo** : [kgelpes/walkingtour](https://github.com/kgelpes/walkingtour)
- **Licence** : À vérifier
- **Stack** : PWA, GPS, ElevenLabs
- **Ce qu'il fait** : Visite audio GPS-triggered, offline (cache audio + tuiles carte), **utilise ElevenLabs pour la narration**.
- **Pertinence** : Référence directe pour l'intégration ElevenLabs dans une PWA audioguide.

### maltaGuide
- **Repo** : [dexxrat/maltaGuide](https://github.com/dexxrat/maltaGuide)
- **Licence** : À vérifier
- **Stack** : PWA offline-first, géolocalisation, TTS navigateur
- **Ce qu'il fait** : Audio guide offline avec narration déclenchée par géolocalisation. Zéro backend, zéro API key.
- **Pertinence** : Architecture offline-first sans dépendance serveur — utile pour le contexte WiFi limité du MAD.

---

## 2. ElevenLabs — SDK & Intégration

### ElevenLabs JS (SDK officiel)
- **Repo** : [elevenlabs/elevenlabs-js](https://github.com/elevenlabs/elevenlabs-js)
- **Licence** : MIT
- **Packages** :
  - `elevenlabs` — SDK Node.js
  - `@elevenlabs/client` — SDK navigateur (pour PWA)
  - `@elevenlabs/react` — Wrapper React
- **Pertinence** : SDK officiel pour la génération TTS. Le package `@elevenlabs/client` est la bonne entrée pour une PWA.

### ElevenLabs Sound Effects
- **URL** : [elevenlabs.io/sound-effects](https://elevenlabs.io/sound-effects/ambient)
- **Ce qu'il fait** : Génération de sons d'ambiance par IA.
- **Pertinence** : Pour l'habillage sonore des POI (bruitages, ambiances historiques).

---

## 3. Données muséales — Open Data

### POP (Plateforme Ouverte du Patrimoine)
- **Repo** : [betagouv/pop](https://github.com/betagouv/pop)
- **Licence** : Open source (État français)
- **Ce qu'il fait** : Agrège 8 bases du Ministère de la Culture dont Joconde (catalogue des collections des musées de France, 660 000+ notices).
- **Open Data** : Téléchargement sur [data.culture.gouv.fr](https://data.culture.gouv.fr) et [data.gouv.fr](https://data.gouv.fr)
- **⚠️ Copyright** : Certains contenus (textes, images) restent soumis au droit d'auteur. Les données factuelles (titres, dates, dimensions, matériaux) sont libres.
- **Pertinence** : Source de données structurées sur les œuvres du MAD pour alimenter la recherche documentaire des rédacteurs.

### MAD — Ressources en ligne
- **Collections en ligne** : [madparis.fr](https://madparis.fr) — parcours permanent, descriptions
- **Plan de visite PDF** : [bat_plan_guide_mad_2024_v12.pdf](https://madparis.fr/IMG/pdf/bat_plan_guide_mad_2024_v12.pdf)
- **Livret de visite Mode** : [parcours_mode_livret_visite_fr](https://madparis.fr/IMG/pdf/parcours_mode_livret_visite_fr_pages_simples.pdf)
- **Photothèque** : [ph.madparis.fr](https://ph.madparis.fr/en)
- **4 thèmes du parcours permanent** :
  1. Une époque, un art de vivre
  2. Formes et usages
  3. Matériaux et techniques
  4. Décor intérieur et sources d'inspiration
- **Bloomberg Connects** : App gratuite actuellement utilisée par le musée

### Met Museum Collection API (référence)
- **URL** : [metmuseum.org/articles/met-collection-api-2](https://www.metmuseum.org/articles/met-collection-api-2)
- **Pertinence** : Modèle d'API de collection muséale — 406 000 images CC0. Référence architecturale pour structurer les données POI.

---

## 4. Sons libres de droits — Habillage sonore

### Freesound.org ⭐ Recommandé
- **URL** : [freesound.org](https://freesound.org)
- **Licences** : CC0, CC-BY, CC-BY-NC (vérifier par fichier)
- **Ce qu'il fait** : Base collaborative de samples audio. Field recordings, ambiances, bruitages.
- **Pertinence** : Source principale pour sons d'ambiance, bruitages historiques, sons d'atelier (forge, tissage, verrerie...).

### OpenGameArt
- **URL** : [opengameart.org](https://opengameart.org)
- **Licences** : CC0 majoritairement
- **Pertinence** : Ambiances, effets sonores utilisables sans restriction.

### free-sfx
- **Repo** : [arnofaure/free-sfx](https://github.com/arnofaure/free-sfx)
- **Licence** : CC-BY 4.0
- **Ce qu'il fait** : Package de sound effects avec preview navigateur.

### Wikimedia Commons — Free Media Resources
- **URL** : [commons.wikimedia.org/wiki/Commons:Free_media_resources/Sound](https://commons.wikipedia.com/wiki/Commons:Free_media_resources/Sound)
- **Licences** : Variables (CC-BY majoritaire pour les originaux)
- **Pertinence** : Sons d'environnement, musiques du domaine public.

---

## 5. Génération audio / Podcast — Outils de production

### Podcastfy
- **Repo** : [souzatharsis/podcastfy](https://github.com/souzatharsis/podcastfy)
- **Licence** : CC BY-NC-SA 4.0 ⚠️ **Non-commercial — usage interne uniquement**
- **Ce qu'il fait** : Transforme des documents (PDF, sites, images) en épisodes podcast multi-speakers.
- **Pertinence** : Pour le prototypage de scripts — transformer la documentation des œuvres en premières ébauches de narration. Pas pour le livrable final (licence NC).

### podvoice
- **Repo** : [aman179102/podvoice](https://github.com/aman179102/podvoice)
- **Licence** : MIT
- **Ce qu'il fait** : Transforme des scripts Markdown en audio multi-speakers via Coqui XTTS v2 (local).
- **Pertinence** : Pour le prototypage de maquettes audio à partir des scripts, sans coût ElevenLabs.

### Audacity
- **URL** : [audacityteam.org](https://www.audacityteam.org/)
- **Licence** : GPL-3.0
- **Ce qu'il fait** : Éditeur audio open source — enregistrement, montage, mixage.
- **Pertinence** : Post-production, masterisation, export multi-format (mp3, ogg, wav, aiff).

### Ardour
- **URL** : [ardour.org](https://ardour.org/)
- **Licence** : GPL-2.0
- **Ce qu'il fait** : DAW complet, édition non-destructive, mixage multipiste.
- **Pertinence** : Post-production professionnelle, habillage sonore complexe.

---

## Matrice de recommandation par phase

| Phase | Outil recommandé | Usage |
|-------|-----------------|-------|
| Recherche documentaire | POP / Joconde + madparis.fr | Données œuvres, contexte historique |
| Écriture des scripts | Claude + Skill écriture audio | Rédaction des 50 POI |
| Prototypage audio | podvoice (MIT) ou Podcastfy (interne) | Maquettes rapides sans coût |
| Production voix | ElevenLabs (@elevenlabs/client) | Génération TTS professionnelle |
| Habillage sonore | Freesound.org + ElevenLabs SFX | Sons d'ambiance libres de droits |
| Post-production | Audacity / Ardour | Montage, mixage, mastering |
| Export multi-format | ffmpeg | Conversion mp3, ogg, wav, aiff |
| Intégration PWA | AudioGuideKit (MIT) | Player offline-first |
