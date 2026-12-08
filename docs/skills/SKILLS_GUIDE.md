# Guide des Skills Claude — PWA Audioguide MAD

> Comment utiliser les skills de production de contenus

---

## Skills disponibles

### 1. `ecriture-audio-musee`

**Quand l'utiliser** : pour rédiger un script audio pour un POI (Point d'Intérêt) du parcours.

**Comment l'invoquer** :
```
Utilise le skill ecriture-audio-musee pour rédiger le POI-005 du parcours Découverte.
Œuvre : Coffret en ivoire, XIVe siècle, Salle 4, Étage 3.
Documentation : [coller le texte du cartel ou du dossier d'œuvre]
POI précédent : POI-004 (Les tapisseries, Salle 3)
POI suivant : POI-006 (Le cabinet de curiosités, Salle 7)
```

**Ce qu'il produit** :
- Script structuré en Markdown avec métadonnées
- Texte français ~280-320 mots (= ~2 min parlé)
- Répartition entre Voix 1 et Voix 2
- Indications de ton pour les comédiens
- Prononciations annotées
- Suggestions d'habillage sonore
- Notes pour la traduction EN
- Indication d'orientation vers le POI suivant

---

### 2. `direction-artistique-audio`

**Quand l'utiliser** : pour prendre des décisions créatives et techniques sur la production audio.

**Cas d'usage** :

| Besoin | Exemple de prompt |
|--------|-------------------|
| **Casting** | "Prépare un brief de casting pour les 2 voix FR du parcours Découverte" |
| **Habillage sonore** | "Propose une palette sonore pour les POI du Moyen Âge (salles 2-9)" |
| **Post-production** | "Vérifie la checklist de post-production pour le POI-012" |
| **Cohérence** | "Compare le ton des POI 005 et 012 — sont-ils cohérents ?" |
| **ElevenLabs** | "Quels paramètres ElevenLabs pour une voix de narrateur chaleureux adulte ?" |
| **Validation** | "Prépare une grille d'écoute pour la validation MAD des maquettes" |

**Ce qu'il produit** :
- Recommandations argumentées et actionnables
- Spécifications techniques (niveaux, formats, paramètres)
- Checklists de validation
- Briefs pour les prestataires (comédiens, ingénieurs son)

---

## Workflow complet de production d'un POI

```
1. RECHERCHE
   └─ Lire la documentation de l'œuvre (cartel, dossier, POP/Joconde)
   
2. ÉCRITURE (skill: ecriture-audio-musee)
   └─ Rédiger le script FR structuré
   └─ Vérifier la durée (~280-320 mots)
   └─ Vérifier le lien avec le fil rouge
   └─ Vérifier l'orientation vers le POI suivant
   
3. VALIDATION INTERNE
   └─ Relecture croisée avec les autres POI
   └─ Vérification de la cohérence narrative
   
4. VALIDATION MAD (10 jours ouvrables)
   └─ Envoi pour relecture par conservation + médiation
   └─ Intégration des retours
   
5. TRADUCTION EN
   └─ Briefer le traducteur avec les notes du script
   └─ Validation MAD de la traduction
   
6. PRODUCTION AUDIO (skill: direction-artistique-audio)
   └─ Enregistrement ou génération ElevenLabs
   └─ Habillage sonore
   └─ Post-production et mixage
   └─ Export multi-format
   
7. VALIDATION MAD FINALE (DÉFINITIVE)
   └─ Écoute et validation des fichiers audio
   └─ ⚠️ Pas de modification ultérieure possible
   
8. LIVRAISON
   └─ Fichiers master + optimisés
   └─ Transcriptions FR + EN
   └─ Métadonnées POI (JSON)
```

---

## Bonnes pratiques

1. **Toujours commencer par la recherche** — ne pas écrire sans avoir lu la documentation
2. **Lire à voix haute** — le script doit sonner naturellement à l'oral
3. **Compter les mots** — rester dans la fourchette 250-280 mots de texte parlé
4. **Penser binaural** — le visiteur écoute avec des écouteurs, exploiter les 2 voix
5. **Ne pas oublier l'orientation** — le visiteur doit savoir où aller ensuite
6. **Documenter les sources** — pour chaque fait historique, noter la source
7. **Tester le rythme** — alterner phrases courtes et longues, narration et observation
