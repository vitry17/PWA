# Roadmap — PWA Audioguide Musée des Arts Décoratifs

> Procédure adaptée n°2026_014 — Lots 1 & 2  
> Dernière mise à jour : 2026-12-08

---

## Vision

Concevoir et produire les contenus audioguidés du parcours permanent du Musée des Arts Décoratifs (MAD), diffusés via une Progressive Web App, pour offrir une expérience de visite immersive, accessible et multilingue à plus de 600 000 visiteurs annuels.

---

## Phase 1 — Redéploiement de l'audioguide (mars 2027 → octobre 2027)

Objectif : lancement de la nouvelle offre audioguidée **semaine 41 (octobre 2027)**.

### Jalons clés

| Jalon | Date | Dépendances |
|-------|------|-------------|
| Notification des lots 1 et 2 | Mars 2027 (S9) | Fin de consultation |
| Réunion de lancement Lot 1 + Lot 2 | S10 2027 | Notification |
| **M1** — Conception générale "Découverte" validée | 02/04/2027 | Réunion de validation |
| **M2** — Conception générale "Famille" validée | 16/04/2027 | Réunion de validation |
| **M3** — Contenus détaillés "Découverte" livrés | 07/05/2027 | M1 |
| **M4** — Contenus détaillés "Famille" livrés | 21/05/2027 | M2 |
| **M5** — Traductions EN "Découverte" livrées | 04/06/2027 | M3 |
| **M6** — Traductions EN "Famille" livrées | 18/06/2027 | M4 |
| **M7** — Contenus définitifs "Découverte" validés pour intégration | Mi-juin 2027 | M5 + relecture MAD |
| **M8** — Contenus définitifs "Famille" validés pour intégration | Fin juin 2027 | M6 + relecture MAD |
| **M9** — Enregistrement & post-production "Découverte" terminés | 16/07/2027 | M7 |
| **M10** — Enregistrement & post-production "Famille" terminés | 30/07/2027 | M8 |
| **M11** — Livraison Phase 1 — disponible tous publics FR + EN | Octobre 2027 (S41) | M9 + M10 + Lot 3 |

### Planning détaillé Lot 1 — Parcours "Découverte"

| Étape | Durée | Période |
|-------|-------|---------|
| Conception générale | 3 semaines | 15/03 → 02/04/2027 |
| Conception détaillée (30 POI) | 5 semaines | 05/04 → 07/05/2027 |
| Traduction EN | 2 semaines | 24/05 → 04/06/2027 |
| Enregistrement, habillage sonore, post-production | 4 semaines | 21/06 → 16/07/2027 |
| **Total (délais de validation inclus)** | **19 semaines** | **15/03 → 30/07/2027** |

### Planning détaillé Lot 2 — Parcours "Famille"

| Étape | Durée | Période |
|-------|-------|---------|
| Conception générale | 5 semaines | 15/03 → 16/04/2027 |
| Conception détaillée (20 POI) | 5 semaines | 19/04 → 21/05/2027 |
| Traduction EN | 2 semaines | 07/06 → 18/06/2027 |
| Enregistrement, habillage sonore, post-production | 4 semaines | 05/07 → 30/07/2027 |
| **Total (délais de validation inclus)** | **24 semaines** | **15/03 → 31/08/2027** |

### Contraintes transverses

- **Délai de validation MAD** : 10 jours ouvrables par livrable
- **Délai de reprise** : variable, à intégrer dans le planning
- **Coordination Lot 3** : format des fichiers audio compatible PWA + CMS
- **Iconographie** : préparation en interne MAD (sélection + cession de droits)

---

## Phase 2 — Enrichissement de l'offre (post-lancement → fin de marché)

Objectif : constituer progressivement une collection de parcours sonores pour des publics diversifiés.

### Prestations complémentaires Lot 1 (BPU)

- Adaptation "Découverte" en langue européenne supplémentaire
- Adaptation "Découverte" en langue extra-européenne
- Création de 10 POI supplémentaires (FR + EN) — mise à jour
- Création de 5 POI supplémentaires (FR + EN) — mise à jour
- Création de nouveaux parcours adultes (formats 30 ou 20 POI, FR + EN)
- Parcours "invité" (format interview, 20 POI)

### Prestations complémentaires Lot 2 (BPU)

- Adaptation "Famille" en langue européenne supplémentaire
- Adaptation "Famille" en langue extra-européenne
- Création de 5 POI supplémentaires (FR + EN) — mise à jour

### Sessions de test

- Lot 1 : maquettes audio testées par les équipes du musée
- Lot 2 : session de test in situ avec panel de visiteurs (enfants + accompagnants)

---

## Dépendances externes

| Dépendance | Responsable | Impact |
|------------|-------------|--------|
| Pré-sélection des POI et documentation œuvres | MAD (conservation + médiation) | Bloque la conception détaillée |
| Synthèse des réflexions thématiques | MAD (médiation) | Bloque la conception générale |
| Couverture WiFi du musée | MAD (technique) | Impact le mode offline de la PWA |
| Lot 3 — PWA et CMS | Prestataire Lot 3 | Format des livrables audio |
| Lot 4 — Parc d'audioguides physiques | MAD (gré à gré) | Format de compatibilité audio |

---

## Risques identifiés

| Risque | Probabilité | Impact | Mitigation |
|--------|-------------|--------|------------|
| Retard validation MAD (10j ouvrables) | Moyenne | Fort | Buffer dans le planning, livrables par lots |
| Indisponibilité des salles pour tests | Faible | Moyen | Planifier les tests hors périodes de forte affluence |
| Incompatibilité format audio / Lot 3 | Faible | Fort | Coordination technique précoce avec Lot 3 |
| Turnover dans les équipes de rédaction | Faible | Fort | Documentation des choix éditoriaux dès M1 |
| Rejet du casting voix par MAD | Moyenne | Moyen | 2 propositions par voix, validation avant enregistrement |
