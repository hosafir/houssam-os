# Houssam OS — Version 3

Application personnelle en français pour piloter la discipline, la progression professionnelle vers un poste de National Sales Manager, l’activité KAM, la formation, le sport et les bilans.

La V3 relie désormais tout le système : **Vision → Objectifs → Projets → Actions → Planning → Revue → Recommandations**.

La mise à jour **V3.1** ajoute automatiquement un programme de développement personnalisé issu des échanges avec Houssam. Aucune saisie initiale n’est nécessaire.

Le démarrage officiel est configuré au **23 juillet 2026**. Toutes les statistiques, progressions, habitudes, formations, projets et historiques de démonstration sont remis à zéro une seule fois. Les parcours et actions préparés sont conservés, mais marqués comme non réalisés.

Une heure de développement est réservée automatiquement de **19h00 à 20h00, du lundi au vendredi**, pendant cinq semaines : leadership/management, anglais, stratégie KAM, marketing/science et éloquence/préparation NSM.

Le parcours **Executive English for Pharma Leaders** réserve 30 minutes chaque jour de 19h00 à 19h30 : 10 minutes d’écoute, 10 minutes de parole, 5 minutes d’expressions et 5 minutes de révision. Il inclut les thèmes quotidiens, les prompts de conversation, un carnet d’expressions, neuf jalons mensuels et les conseils pour les trajets.

## Lancement

### Méthode la plus simple

Double-cliquez sur `index.html`. L’application s’ouvre dans votre navigateur et fonctionne immédiatement, sans installation.

### Avec un petit serveur local (facultatif)

Dans ce dossier, lancez l’une de ces commandes puis ouvrez l’adresse affichée :

```bash
python -m http.server 8080
```

L’application sera disponible sur `http://localhost:8080`.

## Application Android installable

La version actuelle est une PWA complète : manifeste, icônes Android, mode plein écran, raccourcis et fonctionnement hors ligne. Elle doit être publiée sur une adresse HTTPS avant de pouvoir être installée normalement sur Android. Consultez `DEPLOIEMENT.md`.

## Données

- Les données sont conservées dans le stockage local du navigateur.
- Utilisez **Paramètres → Exporter mes données** pour créer une sauvegarde JSON.
- Utilisez **Importer une sauvegarde** pour restaurer un export.
- L’export `.ics` crée un calendrier compatible avec Google Calendar, Outlook et Apple Calendar.
- Les données ne quittent jamais l’appareil.

## Modules inclus

- Tableau de bord quotidien, score, streak, 3 priorités et progression.
- Centre d’actions avec domaines, priorités, échéances, filtres et taux d’exécution.
- Cockpit quotidien guidé avec rituel du matin et fermeture du soir.
- Portefeuille de projets avec progression, statut, échéance et prochaine étape.
- Création directe d’une action depuis un projet.
- Agenda hebdomadaire interne avec blocs de temps et export ICS.
- Plannings normal, déplacement, samedi et dimanche.
- Habit tracker sur 7 jours et score sur 63.
- Vision 360° : carrière, famille, santé, finances, apprentissage et sérénité.
- Objectifs annuels, trimestriels, mensuels et hebdomadaires.
- Académie NSM avec sept axes de progression.
- Check-in bien-être : sommeil, énergie, humeur et hydratation.
- Coach local avec recommandations calculées à partir des données enregistrées.
- Revue hebdomadaire guidée et historique des bilans.
- 8 parcours personnalisés et 48 étapes : leadership, management/NSM, anglais, éloquence, KAM, marketing pharma, expertise scientifique et énergie.
- 16 actions initiales déjà planifiées avec des échéances progressives.
- Migration automatique : le programme est ajouté une seule fois sans effacer les données existantes.
- Sport débutant, séances proposées et historique.
- Journal quotidien, revue hebdomadaire et bilan mensuel.
- Comptes clés, visites et prochaines étapes KAM.
- Statistiques et graphiques.
- Thème clair/sombre, horaires, import/export et données de démonstration.

## Philosophie d’utilisation

1. **Chaque matin** : consulter Aujourd’hui, définir les trois priorités et le prochain bloc.
2. **Pendant la journée** : centraliser les engagements dans Actions et tracer les visites KAM.
3. **Chaque soir** : compléter les habitudes, le check-in bien-être et préparer demain.
4. **Chaque dimanche** : réaliser la revue hebdomadaire, ajuster les objectifs et la Vision 360°.
5. **Chaque mois** : exporter une sauvegarde JSON et faire un bilan mensuel.

## Compatibilité

Navigateurs récents : Chrome, Edge, Firefox et Safari. L’interface est adaptée aux écrans mobiles et aux ordinateurs.
