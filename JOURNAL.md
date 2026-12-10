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

### Filtrage des e-mails

L'adresse de dépôt va recevoir tout ce qu'une boîte mail reçoit, y compris le bruit. Le tri se fait maintenant en deux étapes :

1. **Avant l'IA, sur les en-têtes du message.** Un envoi de masse se reconnaît à ses en-têtes : lien de désabonnement, liste de diffusion, plateforme d'e-mailing. Un spam est signalé par le fournisseur, et une réponse automatique l'est par ses propres marqueurs. Ces messages sont écartés sans être analysés, ce qui ne coûte rien. Les expéditeurs de l'administration (impots.gouv, URSSAF, CAF, Ameli…) ne sont jamais écartés, même lorsqu'ils envoient en masse.
2. **Pendant l'analyse, sur le contenu.** L'IA distingue une publicité ou une newsletter d'une vraie prise de contact. Le message d'un particulier ou d'un prospect qui écrit pour un sujet précis devient une demande de contact, avec une tâche « Répondre à… » à valider.

Rien n'est supprimé : les messages écartés sont rangés dans un onglet « Filtrés » qui indique la raison du tri. Chaque message peut y être repêché en un clic. L'utilisateur peut aussi poser ses propres règles : toujours accepter une adresse, bloquer un domaine.

### Bilan du 2 décembre et suite

Fin de la première journée : le cœur du produit fonctionne de bout en bout sur du vrai courrier, de la lecture IA jusqu'à l'agenda.
- **Prochaine étape :** brancher la réception des e-mails en production (domaine scan.horizonmakers.fr), puis tester sur une dizaine de courriers réels avant d'attaquer l'app mobile.

## 3 décembre 2026

### La réception des e-mails est en service
L'adresse de dépôt de chaque entreprise fonctionne désormais pour de vrai. Les e-mails passent par un service de réception hébergé en Union européenne, qui les transmet à l'application ; la messagerie habituelle du domaine n'est pas touchée. Premier essai sur trois vrais messages :
- une inscription à une certification, transférée depuis Gmail, a été lue avec son échéance et rangée ;
- une newsletter transférée a été reconnue et mise de côté ;
- une prise de contact a été classée dans « Clients », avec la tâche « Répondre à… ».

### Leçons du premier essai
- **E-mails transférés :** l'expéditeur technique est celui qui transfère, souvent une adresse Gmail. L'application retrouve maintenant l'expéditeur d'origine dans le message cité.
- **Messageries grand public :** l'application ne propose plus de bloquer tout un domaine comme gmail.com ou orange.fr, ce qui écarterait tous les particuliers. Seule l'adresse précise peut être bloquée.
- **Lecture des e-mails :** les liens de suivi interminables sont remplacés par une étiquette courte qui affiche seulement le site.

### Confort
- Un point vert sur l'icône Courrier signale le courrier à valider, et le nombre apparaît dans le titre de l'onglet.
- **Sous-dossiers :** l'arborescence va jusqu'à trois niveaux (par exemple Clients › Dupont › Devis). L'IA range le courrier dans le sous-dossier le plus précis.
- **Glisser-déposer :** on peut réordonner les dossiers, ranger un dossier dans un autre ou déplacer un courrier, avec un repère qui montre où il va tomber.

### En ligne, et plus sûr
- L'application est accessible sur son adresse définitive, et chaque modification validée par les tests est mise en ligne automatiquement, base de données comprise.
- Les e-mails de connexion partent du domaine horizonmakers.fr au lieu d'un expéditeur générique.
- **Double authentification** facultative : un code à 6 chiffres en plus du mot de passe ou du lien. La règle est appliquée par la base de données elle-même : un mot de passe volé ne suffit pas à lire les courriers.
- Mode sombre, réglages réorganisés, tâches filtrables par dossier.

### L'IA montre ses preuves
Chaque courrier porte la mention « Lu par l'IA » avec un niveau de fiabilité. Sous chaque échéance et chaque tâche proposée, l'application cite la phrase du document qui la justifie. Une citation que l'on ne retrouve pas mot pour mot dans le texte est écartée : l'IA ne peut pas inventer sa preuve. Cela va dans le sens des exigences de transparence du règlement européen sur l'IA.

### Le calendrier des obligations
Nouvel onglet **Échéances**. À partir du SIREN, l'application interroge l'annuaire officiel des entreprises, pose quelques questions (statut, TVA, rythme Urssaf, salariés) et établit les déclarations et paiements des douze prochains mois : chiffre d'affaires Urssaf, TVA, CFE, déclaration de revenus, DSN, facturation électronique. Chaque échéance cite sa source officielle.
- Les dates que l'administration fixe au cas par cas (TVA entre le 15 et le 24 du mois, déclaration de revenus selon le département) sont marquées « à vérifier », avec l'alerte au plus tôt.
- Les reports de week-end et de jours fériés sont calculés.
- La fin du régime simplifié de TVA au 1er janvier 2027 est prise en compte : dernière déclaration annuelle pour 2026, puis déclarations trimestrielles ou mensuelles.
- **Courrier attendu, pas reçu** : à partir du 15 novembre, si aucun avis de CFE n'est arrivé, l'application le signale. Cet avis n'est jamais envoyé par la poste ; c'est le genre d'oubli qui coûte une majoration.

**Prochaine étape** : test sur une dizaine de courriers réels, puis recherche des premières entreprises de la bêta.

## 4 décembre 2026 (nuit) — Accueil, données et préparation de la bêta

- **Bandeau d'accueil** sur la page Courrier : bonjour, nombre de courriers à valider et prochaine échéance, sur un fond de lignes d'encre qui ondulent doucement (en pause hors écran, figé si l'utilisateur limite les animations).
- **Bien démarrer** : trois étapes vérifiées d'après les données réelles (profil de l'entreprise, premiers e-mails transférés, premier courrier validé), avec l'adresse de dépôt copiable en un clic.
- **Vos données** : export complet en une archive (documents d'origine rangés par dossier, tableaux ouvrables dans Excel, données complètes) et suppression définitive du compte, directement depuis les réglages.
- Textes légaux rédigés (mentions, conditions d'utilisation, confidentialité, sous-traitants), en relecture avant publication.

**Prochaine étape** : test sur une dizaine de courriers réels, publication des textes légaux, puis recherche globale et export comptable.

## 5 décembre 2026 — Réception fiabilisée, prix et textes légaux en ligne

- **E-mails transférés depuis Outlook** : le courrier d'origine, joint en pièce jointe, est désormais ouvert et lu ; l'expéditeur réel est retrouvé même quand le message a été transféré plusieurs fois.
- **Logos de signature ignorés** : les petites images décoratives des e-mails ne créent plus de faux courriers.
- **Pas de doublons** : un même courrier envoyé deux fois (même pièce jointe ou même texte) n'est enregistré qu'une fois.
- **Prix fixés** après comparaison avec les outils voisins : bêta gratuite jusqu'au 31 mars 2027, puis Solo à 12 € HT par mois et TPE à 24 € HT par mois, tarif fondateur pour les 50 premiers clients, 30 jours d'essai sans carte bancaire.
- **Textes légaux publiés** dans l'app, lisibles sans compte : mentions légales, conditions d'utilisation, confidentialité et liste des sous-traitants. L'acceptation est indiquée à la connexion et enregistrée avec la version des textes.

**Prochaine étape** : test sur des courriers papier photographiés, puis recherche globale et export comptable.

## 5 décembre 2026 (soir) — Logo, page de présentation, recherche, export comptable et alertes

- **Logo** : un timbre bleu à bords perforés, avec un soleil orange posé sur l'horizon. Il figure dans l'app, sur l'écran de connexion, dans les e-mails de connexion, en icône d'onglet et en icône d'application.
- **Page de présentation** en ligne sur [horizonmakers.fr/courrier](https://horizonmakers.fr/courrier/). Juste sous l'accroche, une liste montre les huit choses que fait Horizon Courrier, chacune avec un exemple concret.
- **Recherche dans tous les courriers** : par expéditeur, objet, numéro de facture ou de contrat, montant ou dossier, sans tenir compte des accents. Chacun ne trouve que les courriers de son entreprise ; la base de données elle-même l'impose.
- **Export comptable** : on choisit une période (mois, trimestre, année ou dates libres) et on obtient une archive à envoyer au comptable. Elle contient un tableau Excel des courriers (montant, échéance, références) et les pièces d'origine, classées par date.
- **Alertes par e-mail** :
  - un récapitulatif à 7 h, envoyé seulement les jours où une échéance approche, où une tâche passe en retard ou quand un courrier attend d'être validé ;
  - une alerte immédiate pour un courrier critique.

  Chaque utilisateur les règle lui-même, et chaque e-mail permet de se désabonner en un clic.

- **Équipe** : le propriétaire invite par e-mail jusqu'à deux utilisateurs et un comptable. Le comptable consulte les courriers et télécharge l'export comptable, sans rien pouvoir modifier ; la base de données elle-même l'en empêche. Un même compte peut suivre plusieurs entreprises et passer de l'une à l'autre, chacune restant cloisonnée.

**Prochaine étape** : activer l'envoi des alertes, puis l'abonnement payant.

## 7 décembre 2026 — Alertes activées et abonnement

- **Alertes par e-mail en service** : l'envoi passe par Resend, comme les e-mails de connexion. Un premier récapitulatif d'exemple est bien arrivé.
- **Abonnement** : les offres Solo et TPE se paient par carte via Stripe, au mois ou à l'année, avec un tarif fondateur pour les 50 premiers abonnés. On peut s'abonner pendant la bêta, mais rien n'est prélevé avant le 1er avril 2027. Les prix, la TVA et l'espace client (carte, factures, résiliation) sont créés automatiquement dans Stripe. Testé de bout en bout en mode test.

**Avant d'encaisser pour de vrai** : passer l'hébergement en offre commerciale, compléter les mentions de facturation dans Stripe, puis remplacer la clé de test par la clé réelle.

## 10 décembre 2026 — Vérifier avant de payer

Horizon Courrier contrôle désormais chaque courrier qui demande un paiement avant que l'entreprise ne paie :

- L'IBAN est comparé à celui des paiements précédents au même fournisseur. Un changement de banque ou de pays déclenche une alerte rouge.
- L'entreprise émettrice est vérifiée dans le répertoire officiel : elle doit exister, être active et porter le bon nom.
- L'adresse d'envoi est examinée : un domaine qui imite un vrai (« edf-facturation.fr », « ursaf.fr ») ou inhabituel pour ce fournisseur est signalé.
- L'IA relève les phrases typiques des arnaques (« notre banque a changé », « à régler aujourd'hui », « restez discret ») et les cite telles quelles.
- En cas de doute, l'app propose un contre-appel au numéro des courriers précédents, jamais à celui du courrier suspect.

Les IBAN ne sont jamais conservés en clair dans l'historique. C'est une aide à la décision, pas une garantie.
