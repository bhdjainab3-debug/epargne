# 🌸 Mon carnet

Une petite application avec **trois parties**, accessibles depuis l'écran d'accueil :

- **🌸 Épargne** : suivre ton épargne vers un objectif, en te demandant le moins d'effort possible, une fois par mois.
- **💼 Candidatures** : suivre tes candidatures de stage et ne jamais oublier une relance.
- **📈 Bourse** : un portefeuille virtuel (argent fictif) pour t'entraîner à investir, avec un journal de tes décisions.

## Partie Épargne

- Tu entres le **solde de ton compte épargne** (un seul champ).
- Tu importes le **relevé CSV de ta banque** : les dépenses sont classées automatiquement par catégorie, et l'appli retient tes corrections.
- Le tableau de bord montre ta progression, ta trajectoire, ce qu'il faut épargner chaque mois, tes dépenses par catégorie, des alertes et une projection.

🔒 **Tes données restent sur ton appareil.** Pas de connexion à ta banque, rien n'est envoyé sur internet. Tout est enregistré dans le navigateur de ton téléphone ou de ton ordinateur.

---

## 1. Mettre l'appli en ligne (une seule fois, environ 5 minutes)

L'appli est une page web. Pour l'ouvrir sur iPhone, il lui faut une adresse (un lien). GitHub en fournit une gratuitement avec **GitHub Pages**.

> ⚠️ GitHub Pages n'est gratuit que pour les projets **publics**. Rendre le projet public montre le **code** de l'appli, **jamais tes chiffres** : ils restent dans ton navigateur et ne vont jamais dans le projet. Les données d'exemple (noms, montants) sont inventées.

1. Va sur **github.com** et ouvre le projet **epargne**.
2. Clique sur **Settings** (l'icône d'engrenage, en haut à droite du projet).
3. *Rendre le projet public* : tout en bas de la page, dans **Danger Zone**, clique sur **Change visibility** → **Make public**, puis confirme.
4. Dans le menu de gauche, clique sur **Pages**.
5. Sous **Build and deployment** → **Source**, choisis **Deploy from a branch**.
6. Sous **Branch**, choisis la branche qui contient l'appli (`main` une fois le travail fusionné, sinon `claude/savings-tracker-app-s2hhd9`), dossier **/ (root)**, puis **Save**.
7. Attends 1 à 2 minutes, puis recharge la page : GitHub affiche l'adresse de ton appli, du genre
   `https://bhdjainab3-debug.github.io/epargne/`

## 2. L'installer sur ton iPhone

1. Ouvre le lien ci-dessus dans **Safari** (pas dans Chrome).
2. Touche le bouton **Partager** (le carré avec une flèche vers le haut).
3. Choisis **Sur l'écran d'accueil**, puis **Ajouter**. (Si tu avais déjà ajouté l'ancienne version « Épargne », supprime l'icône et ajoute-la à nouveau pour avoir le nouveau nom « Carnet ». Tes données ne sont pas touchées.)
4. Une icône de fleur rose 🌸 apparaît : à partir de maintenant, **ouvre toujours l'appli depuis cette icône**.

> 💡 Sur iPhone, l'appli ouverte depuis l'icône et l'appli ouverte dans Safari ont chacune leur propre mémoire. Utilise toujours l'icône pour retrouver tes données.

## 3. Sur ton ordinateur

- Ouvre le même lien dans ton navigateur habituel (Chrome, Safari, Edge, Firefox) et ajoute-le à tes favoris.
- **Sans internet / sans GitHub** : tu peux aussi télécharger `index.html` et l'ouvrir d'un double-clic. Ça marche de la même façon.

> 💡 L'iPhone et l'ordinateur **ne se synchronisent pas** (c'est le prix du « rien ne part en ligne »). Choisis un appareil principal pour ta mise à jour mensuelle. Pour passer tes données de l'un à l'autre : **Réglages → Sauvegarder** sur le premier, puis **Réglages → Restaurer une sauvegarde** sur le second.

---

## Ta routine mensuelle (2 minutes)

Au début de chaque mois, ouvre l'appli → onglet **Mon mois** :

1. **Mon solde d'épargne** : regarde dans l'appli ING le montant de ton compte épargne, tape-le, **Enregistrer**.
2. **Mon relevé ING** : exporte le fichier CSV du mois écoulé (les explications sont dans l'appli, sous « Comment obtenir le fichier chez ING ? »), puis **Choisir mon fichier CSV**.
3. S'il reste des opérations « À classer » : choisis leur catégorie **une seule fois**. L'appli crée une règle et ne te le redemandera plus.
4. **Réglages → Sauvegarder (télécharger)** pour garder une copie de secours (range-la dans iCloud Drive).

C'est tout. Le tableau de bord se met à jour tout seul.

## Comment les calculs fonctionnent

- **Trajectoire nécessaire** : ton objectif est réparti **en proportion de tes revenus prévus**. Tu gagnes ~620 €/mois de février à juin, puis ~1 950 €/mois en juillet-août. L'appli s'attend donc à ce que tu épargnes davantage l'été, quand tu gagnes plus. C'est plus réaliste qu'une ligne droite.
- **À épargner chaque mois** : ce qui reste à épargner, réparti sur les mois restants de la même façon (selon tes revenus).
- **Projection** : ton taux d'épargne réel jusqu'ici (montant épargné ÷ revenus reçus) appliqué aux revenus encore à venir.
- **Alertes sur les dépenses** : comparaison des deux derniers mois importés, catégorie par catégorie (alerte si une catégorie augmente de plus de 25 % et de plus de 15 €).

Tout se modifie dans **Réglages** : objectif, date limite, début du suivi, revenus prévus mois par mois, noms des catégories, règles de classement.

## Partie Candidatures

- **+ Ajouter** : entreprise et poste (obligatoires), puis si tu veux : ville, lien de l'offre, contact (nom + e-mail), date d'envoi, dates du stage, rémunération, notes.
- **Statuts** : À envoyer → Envoyée → Relancée → Entretien 1 → Entretien 2 / test → Offre reçue → Acceptée / Refusée / Sans réponse. Tu changes le statut directement dans la liste, en un geste. L'appli garde l'historique avec les dates.
- **Relances** : si une candidature reste « Envoyée » ou « Relancée » (ou s'il n'y a pas de nouvelles après un entretien) pendant **10 jours**, une alerte apparaît. Si tu as noté l'e-mail du contact, le bouton **« Écrire l'e-mail »** ouvre ta messagerie avec un message de relance déjà rédigé. Le délai se change dans **Réglages**.
- **En haut de la page** : candidatures envoyées, en attente de réponse, entretiens, taux de réponse. Les filtres (En cours, À envoyer, À relancer, Terminées) et la recherche t'aident à t'y retrouver.
- **Réglages → Exporter mes candidatures** : un fichier qui s'ouvre dans Excel.

La sauvegarde (Réglages → Sauvegarder) contient **à la fois** ton épargne et tes candidatures.

## Essayer tout de suite

Dans chaque partie, clique sur **« Voir un exemple »** : l'appli se remplit de données inventées pour que tu puisses explorer. Tu peux aussi importer le fichier `exemple-releve-ing.csv` (un faux relevé ING) pour voir le classement automatique en action. Ensuite, **« Effacer l'exemple et commencer »**.

## Les fichiers du projet

| Fichier | À quoi il sert |
|---|---|
| `index.html` | Toute l'appli : épargne + candidatures (affichage + calculs) |
| `manifest.webmanifest`, `icon-*.png` | Nom et icône pour l'écran d'accueil de l'iPhone |
| `sw.js` | Permet d'ouvrir l'appli sans connexion internet |
| `exemple-releve-ing.csv` | Un faux relevé ING pour tester l'import |

## Partie Bourse (portefeuille virtuel)

- **Argent fictif** : 5 000 € au départ, 2 € de frais par ordre (modifiable dans **Réglages**).
- **Marché** : environ 140 ETF et actions (Belgique, France, Espagne, Europe, États-Unis). « Cours ↗ » lance une recherche : tu trouves le prix toi-même et tu le saisis à l'achat. Tu peux ajouter n'importe quel titre manquant.
- **Chaque achat ou vente demande un « pourquoi »** : c'est ce raisonnement qu'on relit aux bilans.
- **Portefeuille** : valeur totale, performance, cash, prix de revient moyen (frais inclus) et plus ou moins-value par position. « Mettre à jour le cours » pour suivre l'évolution.
- **Journal** : toutes tes opérations et tes notes (actus, réactions).
- **Copier pour le bilan avec Claude** : copie un résumé complet à coller dans la conversation.

La sauvegarde (Réglages → Sauvegarder) contient aussi ton portefeuille.
