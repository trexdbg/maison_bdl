# Maison BDL

Application de pilotage de rénovation résidentielle. Priorité : travaux, puis représentation spatiale et finances.

> Dépôt public : ne pas commiter les plans réels, adresses, photos, devis nominatifs, données financières personnelles ni clés. Les exemples sont fictifs. L'application réelle devra rester privée et authentifiée.

## Feuille de route

| Priorité | Module | Périmètre |
|---|---|---|
| P0 | Travaux | Projets, lots, tâches, statuts, priorités, dépendances, artisans, dates, estimations min/max, devis, engagé, payé, alertes |
| P0 | Maison 2D/3D | Géométrie commune, niveaux, pièces, états existant/projeté, sélection et liaison aux travaux |
| P1 | Planning | Calendrier, Gantt, dépendances bloquantes, chemin critique |
| P1 | Documents | Plans cotés, photos avant/après, devis, factures, autorisations, versionnage et accès privé |
| P1 | Finances | Budget par lot, reste à engager/payer, provisions, écarts, trésorerie |
| P2 | Scénarios | Comparaison des variantes, phasage et investissement locatif |

## Prototype

Ouvrir `index.html` dans un navigateur (ou servir le dossier via `python -m http.server 8000`). Prototype sans dépendance, avec données de démonstration locales, sans backend. Le dessin n'est ni un relevé de la maison ni un plan d'exécution. La 3D est volumétrique et schématique.

## Suivi des travaux

- Projet > lot > tâche ; statuts : à étudier, à chiffrer, planifié, en cours, bloqué, terminé.
- Fiche : zone, description, priorité, responsable, dates, dépendances, budget bas/haut, montant engagé et payé, documents et preuves de réception.
- Les devis ne sont pas des dépenses ; le payé ne s'ajoute pas à l'engagé. Un montant inconnu reste inconnu.
- Les travaux structurels et administratifs exigent une validation préalable ; le logiciel ne se substitue pas aux professionnels.

## Maison : une seule source géométrique

- Niveaux, pièces, murs, ouvertures et objets identifiés, coordonnées métriques et provenance des mesures.
- Chaque intervention référence des identifiants de zones/objets ; le budget et le statut sont lus depuis les travaux.
- Vue 2D : plans par niveau, cotations vérifiées, zoom, calques existant/démolition/construction, sélection des pièces.
- Vue 3D : orbite, zoom, niveaux isolables, toit masquable, coupe, sélection et mêmes calques.
- Variantes indépendantes : état existant figé, état projeté et scénarios datés ; aucune variante ne remplace le relevé source.
- Import initial : plans et mesures vérifiés, puis modélisation progressive. Une dimension non mesurée doit être signalée.
- Évolutions : import/export JSON, SVG/PDF pour plans, format 3D interopérable, stockage privé, tests et sauvegardes.

## Premier chantier type : conversion d'un garage

Exemple de structure : relevé, faisabilité structurelle, autorisations, réseaux, ouvertures, isolation/ventilation, aménagement et réception. Ordonnancement à valider avec les professionnels. Aucun détail réel de la propriété n'est stocké dans ce dépôt public.
