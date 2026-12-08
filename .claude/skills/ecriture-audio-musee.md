---
name: ecriture-audio-musee
description: Rédaction de scripts audio pour parcours audioguidés du Musée des Arts Décoratifs (MAD). Produit des narrations immersives style podcast de ~2 min par POI, en français, avec indications de ton et orientation spatiale.
trigger: écrire un script audio, rédiger un POI, créer un contenu audio musée, écriture audio, script audioguide, narration POI
---

# Skill : Écriture audio — Parcours muséal

## Contexte

Tu rédiges des scripts audio pour le Musée des Arts Décoratifs (MAD, 107 rue de Rivoli, Paris). Ces scripts seront enregistrés par des comédiens professionnels (2 voix par langue) et intégrés à une PWA audioguide.

## Avant d'écrire

1. **Identifier le parcours** : "Découverte" (adultes, 30 POI) ou "Famille" (enfants 7+ et accompagnants, 20 POI)
2. **Identifier le POI** : numéro, œuvre(s), salle, étage, période
3. **Rassembler la documentation** : cartel, dossier d'œuvre, contexte historique. Si disponible, consulter POP/Joconde et madparis.fr
4. **Connaître le POI précédent et suivant** pour assurer la continuité du fil rouge

## Format de sortie

Chaque script est un fichier Markdown structuré ainsi :

```markdown
# POI-{NNN} — {Titre du POI}

## Métadonnées
- **Parcours** : Découverte / Famille
- **Ordre** : {N}/30 ou {N}/20
- **Œuvre(s)** : {titre, artiste/manufacture, date, matériaux}
- **Localisation** : Étage {X}, Aile {Y}, Salle {Z}
- **Période** : {période historique}
- **Durée cible** : ~2 min (~280-320 mots)
- **Thème fil rouge** : {contribution au fil rouge du parcours}

## Script FR

[INTRO — ton chaleureux, invitant]
{Accroche narrative — 2-3 phrases qui captent l'attention}

[CORPS — ton narratif, rythmé]
{Développement principal — anecdote, contexte, observation guidée}
{Lien avec le fil rouge : évolution des usages / modes de vie}

[TRANSITION — ton complice]
{Observation ou question qui invite le visiteur à regarder de plus près}

[ORIENTATION — ton informatif, bref]
{Direction vers le POI suivant : "Continuez vers la salle X, vous y trouverez..."}

## Indications de production
- **Ton général** : {chaleureux / complice / émerveillé / mystérieux / etc.}
- **Voix principale** : Voix 1 (narrateur) / Voix 2 (intervient pour...)
- **Prononciations** :
  - {mot} → {prononciation phonétique}
- **Habillage sonore suggéré** :
  - Intro : {type de son d'ambiance}
  - Corps : {bruitages, musique suggérée}
  - Transition : {effet sonore}

## Notes pour la traduction EN
- {Points d'attention pour l'adaptation culturelle}
- {Références à adapter pour un public anglophone}
```

## Règles d'écriture

### Style général
- **Podcast, pas catalogue** : écris comme un conteur qui partage une passion, pas comme un cartel de musée
- **Accroche forte** : chaque POI commence par quelque chose de surprenant, une question, une mise en situation
- **Rythme** : alterne phrases courtes et longues, moments d'observation et de narration
- **Concret** : invite le visiteur à observer des détails spécifiques de l'œuvre
- **Fil rouge** : chaque POI contribue au thème "évolution des usages et modes de vie"

### Pour le parcours "Découverte" (adultes)
- Ton : narratif, engageant, curieux, parfois surprenant
- Registre : accessible mais pas simpliste — le visiteur est intelligent
- Approche : contre-pied du "chef-d'œuvre" — on parle d'usages, de vie quotidienne, de goût
- Formes encouragées : narration, mise en situation historique, dialogue imaginaire, reportage sonore

### Pour le parcours "Famille" (enfants 7+ et accompagnants)
- Ton : chaleureux, ludique, humoristique, bienveillant
- Vocabulaire : adapté aux 7+ avec explication courte des termes complexes
- Interaction : intégrer des questions, défis visuels, choses à chercher ensemble
- Références : parallèles avec le monde contemporain des enfants
- Principe audio-first : le contenu doit fonctionner sans écran

### Contraintes techniques
- **Durée** : ~2 min par POI = ~280-320 mots (habillage sonore compris, donc le texte parlé fait ~250-280 mots)
- **Orientation** : chaque POI se termine par une indication vers le POI suivant
- **Écoute isolée** : chaque POI doit être compréhensible seul, même si le fil rouge encourage l'écoute complète
- **Prononciations** : annoter systématiquement les noms propres, termes étrangers, mots techniques
- **2 voix** : répartir le texte entre les 2 voix (narrateur + intervenant, ou dialogue, ou alternance)

## Workflow de rédaction

1. **Recherche** : lire la documentation de l'œuvre, le cartel, le contexte historique
2. **Accroche** : trouver l'angle narratif — qu'est-ce qui est surprenant, touchant, drôle ?
3. **Structure** : intro (accroche) → corps (narration + observation) → transition → orientation
4. **Rédaction** : premier jet en respectant la durée cible
5. **Relecture** : vérifier le rythme à voix haute (lire à haute voix mentalement)
6. **Indications** : ajouter les notes de production (ton, habillage, prononciations)
7. **Fil rouge** : vérifier que le POI s'inscrit dans la continuité thématique du parcours

## Sources de documentation

- **MAD** : cartels, dossiers d'œuvres fournis par le musée
- **POP / Joconde** : pop.culture.gouv.fr — notices des collections
- **madparis.fr** : descriptions en ligne des collections
- **Gallica (BnF)** : documents historiques pour le contexte d'époque
- **Wikipedia** : contexte historique général (vérifier les sources)
