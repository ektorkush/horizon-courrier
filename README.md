# Horizon Courrier

**Le courrier administratif des TPE et des indépendants, lu, classé et transformé en tâches — sans rien laisser passer.**

Un projet [Horizon Makers](https://horizonmakers.fr), construit en public.
Ce dépôt raconte **ce que nous construisons, pourquoi et comment**. Le code source reste privé.

---

## Le problème

Chez un artisan, un commerçant ou un consultant indépendant, le courrier s'empile : URSSAF, impôts, banque, assurances, fournisseurs, mises en demeure. Une enveloppe oubliée, c'est une échéance ratée, une majoration ou une relance d'huissier.

Les mêmes demandes arrivent aussi par e-mail, noyées entre les newsletters.

## Ce que fait Horizon Courrier

1. **Capture** : le courrier entre par n'importe quel canal — scanner ou imprimante du bureau, photo depuis le téléphone, e-mail transféré.
2. **Lecture par l'IA** : expéditeur, type de courrier, résumé en une phrase, montant, échéance, références (n° de facture, de contrat, de dossier).
3. **Classement** : le document est rangé dans le bon dossier (Impôts, URSSAF, Banque, Assurances, Clients, Fournisseurs…).
4. **Tâches proposées** : « Payer l'appel de cotisations URSSAF avant le 15 janvier », « Répondre à la mise en demeure »…
5. **Validation humaine** : rien n'est créé sans un clic de l'utilisateur. Il corrige, coche, valide.
6. **Agenda** : les échéances validées apparaissent dans Google Agenda, Apple Calendrier ou Outlook, avec un rappel. Une tâche cochée met l'agenda à jour.
7. **Calendrier des obligations** : à partir du SIREN et de quelques questions, les déclarations et paiements de l'année (Urssaf, TVA, CFE, impôts) avec leur source officielle, et une alerte quand un avis attendu n'est pas arrivé.

Chaque proposition de l'IA est signalée comme telle, avec son niveau de fiabilité et la phrase du document qui la justifie.

La publicité et les simples informations sont reconnues et mises de côté, sans créer de tâche. Les obligations qui reviennent (TVA, cotisations, déclarations annuelles) deviennent des rappels récurrents. L'utilisateur peut créer ses propres dossiers, et l'app lui en suggère d'après le courrier reçu.

## Comment ça marche

```mermaid
flowchart LR
    A[Scanner / imprimante<br/>scan vers e-mail] --> E
    B[E-mails transférés<br/>Gmail, Outlook…] --> E
    C[App mobile<br/>photo du courrier] --> P
    D[App ordinateur<br/>dossier surveillé, scan réseau] --> P
    E[Adresse de dépôt<br/>propre à chaque entreprise] --> P
    P[Lecture IA<br/>+ classement + tâches] --> V{Validation<br/>en un clic}
    V --> F[Dossiers]
    V --> T[Tâches]
    T --> K[Agenda du client]
```

### Compatible avec tous les scanners, sans pilote
Plutôt que d'écrire un pilote par marque, Horizon Courrier s'appuie sur ce que tous les appareils savent déjà faire :
- **le scan vers e-mail** des imprimantes multifonctions, vers une adresse de dépôt unique par entreprise ;
- **le dossier surveillé** : n'importe quel scanner, même ancien ou en USB, enregistre dans un dossier que l'app ordinateur envoie automatiquement ;
- **le scan réseau sans pilote** (protocole eSCL / AirScan) pour les scanners récents.

### Les e-mails, sans accès à votre boîte
Pas besoin de nous donner accès à votre messagerie : une simple règle de transfert (« tout ce qui vient de l'URSSAF, des impôts et de ma banque ») envoie les e-mails utiles vers l'adresse de dépôt.

Si l'adresse reçoit aussi du bruit, un tri en deux temps s'en charge :
- les newsletters, publicités, spams et réponses automatiques sont repérés avant toute analyse ;
- l'IA distingue ensuite une publicité d'une vraie prise de contact (client, prospect, particulier).

Les messages de l'administration ne sont jamais écartés. Rien n'est supprimé : les messages mis de côté restent consultables, et chacun peut fixer ses règles (toujours accepter une adresse, bloquer un domaine).

### Briques techniques (vue d'ensemble)
| Brique | Choix |
|---|---|
| Base de données, fichiers, authentification | Postgres managé, hébergé dans l'UE (Dublin) |
| Lecture des documents | Modèle d'IA multimodal (lit directement PDF et photos, sans OCR séparé) |
| Réception des e-mails | Fournisseur d'e-mails entrants, région UE |
| App web | React |
| App mobile (iOS / Android) | React Native |
| App ordinateur (Mac / Windows) | Tauri |
| Agenda | Abonnement iCalendar standard (compatible avec tous les agendas) |

## Sécurité et confidentialité

Le courrier d'une entreprise est sensible. Nos engagements, formulés honnêtement :

- **Hébergement dans l'Union européenne**, données chiffrées en transit et au repos.
- **Isolation stricte** entre entreprises, appliquée directement par la base de données (et testée automatiquement).
- **Fichiers privés**, accessibles uniquement via des liens temporaires.
- **Le fournisseur d'IA n'entraîne pas ses modèles** sur les documents traités.
- **L'humain valide toujours** avant qu'une tâche ou une échéance ne soit créée.
- Ce n'est **pas** du chiffrement « de bout en bout » : l'IA doit lire le document pour le classer. Nous préférons le dire clairement.

## Feuille de route

- [x] **Semaine 1** — Moteur de lecture IA, adresse de dépôt (scanners + e-mails), app web de validation, dossiers, tâches, agenda *(premier courrier réel lu et classé le 2 décembre 2026 ; ajoutés le même jour : visionneuse de documents, rappels récurrents, gestion et suggestion de dossiers, filtrage des e-mails)*
- [x] Réception des e-mails en production (adresse de dépôt sur scan.horizonmakers.fr, région UE) *(3 décembre 2026)*
- [x] Mise en ligne automatique, double authentification, transparence de l'IA, calendrier des obligations *(3 décembre 2026)*
- [ ] **En cours** — Test sur une dizaine de courriers réels
- [ ] **Semaine 2** — App mobile iOS / Android : scan du courrier avec détection automatique des bords
- [ ] **Semaine 3** — App ordinateur Mac / Windows : dossier surveillé et scan réseau
- [ ] **Semaine 4** — Bêta privée avec 5 à 10 TPE
- [ ] Ensuite — Connexion directe Outlook / Gmail, envoi des factures vers les outils comptables, traitement IA 100 % UE

Le détail de l'avancement est dans le [journal de bord](JOURNAL.md).

## Vous êtes une TPE ou un indépendant ?

Nous cherchons des entreprises pour la bêta. Contact : [horizonmakers.fr](https://horizonmakers.fr)

---

© 2026 Horizon Makers — Tous droits réservés. Ce dépôt est documentaire ; le code source n'est pas publié.
