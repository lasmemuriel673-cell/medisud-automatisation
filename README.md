# MédiSud : simulation d'une commande avant et après l'automatisation du SI

Simulation animée et interactive du processus « commande client » d'une entreprise fictive de distribution de matériel médical (MédiSud), réalisée dans le cadre d'un projet de cours en PGE 1 à Aivancity (Introduction aux systèmes d'information).

**Voir la démo :** https://lasmemuriel673-cell.github.io/medisud-automatisation/

## Ce que montre le projet

- **Un processus modélisé en BPMN** : 8 couloirs (un par service), des tâches, 3 passerelles exclusives et des événements de début et de fin.
- **Deux modes de comparaison** :
  - **Avant** : le processus actuel, avec des tâches manuelles (appels, mails, recopies dans le logiciel de gestion, rapports papier) ;
  - **Après** : le processus cible, où un ERP et un CRM en SaaS se transmettent les données automatiquement.
- **Deux scénarios et un mode libre** : une commande simple, une commande complexe (rupture de stock et installation par un technicien), et un mode où l'utilisateur répond lui-même aux questions des passerelles.
- **Des indicateurs en temps réel** : le temps administratif, les appels, les recopies, les étapes automatisées, le délai pour le client et une jauge d'humeur du client.

## Compétences mobilisées

- **Analyse de processus et de système d'information :** modélisation BPMN, repérage des zones grises, cartographie applicative.
- **Aide à la décision :** comparaison de scénarios, choix d'une solution ERP et CRM en SaaS.
- **Développement web :** HTML, CSS et JavaScript, avec une animation SVG faite à la main, sans bibliothèque.

## Lancer le projet

Ouvrez `index.html` dans un navigateur : aucune installation n'est nécessaire.

## Avertissement

MédiSud est une entreprise fictive, issue d'un cas pédagogique. Les durées et les délais affichés sont des ordres de grandeur, donnés à titre d'illustration.
