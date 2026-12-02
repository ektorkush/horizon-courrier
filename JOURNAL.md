# Journal de bord

## 2 décembre 2026 (nuit) — Ergonomie, visionneuse et dossiers

- Rappels récurrents : l'analyse repère les obligations qui reviennent (TVA, CFE, cotisations, échéances de contrat) et propose des rappels ; cocher un rappel crée automatiquement le suivant. Les dates déduites du calendrier officiel sont signalées « à vérifier ».
- Nouvelle fiche courrier : synthèse en haut (titre, montant, échéance, urgence, références), document au centre, tâches à droite avec la décision toujours visible.
- Visionneuse intégrée : zoom par curseur avec repère 100 % et zooms prédéfinis, ajustement à la largeur de lecture, page entière, rotation, navigation entre pages, déplacement à la main, plein écran, téléchargement.
- Identité visuelle : typographie Geist, palette encre et papier, icônes vectorielles, trois niveaux d'arrondi seulement.
- Dossiers : création, renommage et suppression ; l'analyse suggère un nouveau dossier quand aucun ne convient, et les expéditeurs récurrents rangés en vrac sont proposés comme dossiers.
- Connexion par mot de passe en plus du lien par e-mail.

**Prochaine étape** : test sur une dizaine de courriers réels, puis app mobile.

## 2 décembre 2026 (soir) — Premier courrier réel traité

- Base de données en ligne dans l'UE (Dublin), fonctions serveur déployées, app web lancée.
- Premier document réel : un mémento fiscal de l'administration. Expéditeur, type de document, résumé et 7 références (SIRET, numéros d'obligations fiscales, n° de TVA) extraits correctement ; rangé dans « Impôts » ; reconnu comme simple information, donc aucune tâche créée.
- Trois corrections de mise en route : droits d'accès aux tables, format de réponse imposé à l'IA, affichage des erreurs.

**Prochaine étape** : tester sur une dizaine de courriers variés (URSSAF, banque, assurance, relance, publicité), puis app mobile.

## 2 décembre 2026 — Lancement et semaine 1

**Décisions**
- Cible : TPE et indépendants. Pour eux, chaque courrier administratif compte.
- Logiciel d'abord, pas de matériel : le téléphone et les scanners existants suffisent pour capturer le courrier.
- Une seule porte d'entrée pour les scanners et les e-mails : une adresse de dépôt par entreprise. Pas d'accès direct aux boîtes mail pour démarrer : une règle de transfert suffit et évite des semaines de validation de sécurité chez les fournisseurs de messagerie.
- Hébergement dans l'Union européenne, à Dublin.
- Valeur centrée sur le courrier administratif (URSSAF, impôts, banque, assurances, juridique). Depuis le 1er septembre 2026, les factures entre entreprises basculent progressivement vers les plateformes agréées ; nous les enverrons vers l'outil comptable du client plutôt que de les dupliquer.

**Construit**
- Modèle de données multi-entreprises avec isolation appliquée par la base.
- Moteur de lecture : type de courrier (20 catégories), résumé, montant, échéance, urgence, références, dossier et tâches proposés ; contrôle strict des réponses de l'IA (dates impossibles, montants inventés, dossiers inexistants rejetés).
- Réception des e-mails signée et vérifiée (pièces jointes PDF/images, ou corps du message).
- App web : courriers à valider, validation en un clic, tâches, dossiers avec recherche, réglages (adresse de dépôt, abonnement agenda).
- Flux agenda iCalendar avec rappel deux jours avant l'échéance.
- Tests automatiques : moteur, signature des e-mails, agenda, et cloisonnement entre entreprises.

**Prochaine étape** : app mobile.
