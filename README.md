# SafeWork – Protection du travailleur isolé (PTI)

Application web (un seul fichier `index.html`) : SOS vers les SST, minuteur de prévoyance,
formulaire de prise en charge de la victime, statistiques en camemberts,
export Excel avec graphiques.

## Contenu

- `index.html` : l'application complète
- `firebase-messaging-sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png` : notifications et installation sur l'écran d'accueil (à déposer à côté de `index.html`)
- `functions/`, `firebase.json` : fonction serveur qui envoie les notifications aux SST inscrits
- `version.json` : numéro de version publié (voir « Versions et mises à jour »)
- `database.rules.json` : règles Firebase (voir « Sécurité » avant la mise en production)

## 1. Mise en ligne sur GitHub Pages

1. Créer un dépôt GitHub (ex. `safework-pti`) et y déposer `index.html` à la racine.
2. Dépôt > Settings > Pages > Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. L'application est disponible à `https://<votre-compte>.github.io/safework-pti/`.

Le site doit être en HTTPS (c'est le cas de GitHub Pages) : le son et les notifications l'exigent.

## 2. Alertes partagées entre appareils (Firebase, facultatif)

Sans Firebase, l'application fonctionne mais chaque appareil ne voit que ses propres alertes.

1. Console Firebase > créer un projet > Build > **Realtime Database** > Créer une base.
2. Onglet « Règles » : coller le contenu de `database.rules.json` > Publier.
3. Paramètres du projet > Vos applications > ajouter une application Web : copier la configuration.
4. Dans `index.html`, repérer le bloc `FIREBASE_CONFIG` et renseigner `apiKey`, `authDomain`,
   `databaseURL`, `projectId`, `appId`.
5. Pousser le fichier modifié sur GitHub. En haut de l'écran, le message passe à
   « ☁️ Connecté : alertes partagées en temps réel ».

## 3. Utilisation

- **Travailleur** : choisir son hall, appuyer sur SOS (5 s pour annuler) ou lancer un minuteur de prévoyance.
- **SST / Superviseur** : appuyer sur « Activer l'alarme » (une fois par session) ; chaque SOS non pris en charge
  fait sonner et vibrer l'appareil, avec une relance rouge après 2 minutes.
- **Superviseur** : statistiques, bouton d'export Excel (alertes, statistiques, camemberts).
- **Rapport d'intervention** : une fois la prise en charge « Clôturée », le superviseur voit un bouton
  « 🖨️ Imprimer le rapport » sous l'alerte (une seule page A4 : alerte, intervention, état de la victime, signatures ; la taille du texte s'ajuste
  automatiquement pour que tout tienne sur la page).

## 4. Notifications gratuites aux SST (application ntfy)

Solution **100 % gratuite** : l'application **ntfy** (Android et iPhone) reçoit les SOS sur le téléphone, écran verrouillé.
Elle demande la base Firebase de l'étape 2 (forfait gratuit « Spark ») pour partager la liste des SST ; pas de forfait payant.

### Mise en route
1. **Superviseur** : onglet Superviseur > « SST inscrits » > ajouter chaque SST. Un sujet ntfy secret est créé pour chacun.
2. **Chaque SST** : installer ntfy (Play Store, F-Droid ou App Store), ouvrir SafeWork > onglet SST, choisir son nom,
   puis « S'abonner dans ntfy ». Si le lien ne s'ouvre pas : « Copier le sujet », puis dans ntfy touchez **+**, collez le sujet
   (serveur ntfy.sh).
3. **Tester** : bouton « 🔔 Tester », puis verrouiller l'écran : la notification « ✅ Test SafeWork » doit arriver.
4. À chaque SOS, l'application envoie une notification de **priorité maximale** à chaque SST actif abonné.
   Le travailleur voit « ✔ N SST prévenus », ou un message d'échec lui disant d'appeler (15/18/112).

### Réglages du téléphone (une fois par SST)
- **Android** :
  - dans ntfy > Paramètres > Notifications : activer « Keep alerting for highest priority » (alarme répétée
    jusqu'à ce qu'on balaie la notification, pour la priorité maximale) ;
  - Réglages Android > Applications > ntfy > Notifications : ouvrir le canal de priorité maximale (« Urgent »)
    et activer « Ignorer Ne pas déranger » ;
  - désactiver l'optimisation de batterie pour ntfy.
- **iPhone** : autoriser les notifications. Les alertes critiques (qui passent outre le mode silencieux) ne sont pas
  prises en charge : ajouter ntfy aux applications autorisées du mode Concentration utilisé.

### Limites et sécurité
- Le nom du sujet joue le rôle de **mot de passe** : quiconque le connaît peut lire ou envoyer des messages sur ce sujet.
  Les sujets sont enregistrés dans la liste des SST, lisible par toute personne connaissant l'adresse de la base
  (règles ouvertes). Les messages contiennent le nom du travailleur et le lieu.
- **Pas de rappel automatique** : un seul message par SOS (le bandeau rouge de relance dans l'application reste actif).
  Seul le SOS envoie une notification, pas l'alerte de prévoyance.
- Le service public ntfy.sh gratuit a des quotas de messages (voir ntfy.sh) ; ntfy peut aussi être auto-hébergé.

## 5. Option payante : notifications Firebase (forfait Blaze)

Cette option remplace ntfy et ajoute des rappels automatiques, mais exige le forfait Firebase Blaze (carte bancaire).
Elle s'active en renseignant `VAPID_KEY` dans `index.html`.


Seuls les SST **inscrits dans la liste** reçoivent les SOS, sur leur téléphone, même page fermée.

### Fonctionnement
1. Le superviseur ajoute les SST dans la carte « SST inscrits » (onglet Superviseur).
2. Chaque SST ouvre l'application sur son téléphone, onglet SST, choisit son nom et appuie sur
   « Activer les notifications » (une seule fois par téléphone).
3. À chaque SOS, la fonction serveur envoie une notification haute priorité **uniquement** aux SST
   actifs de la liste qui ont activé les notifications. Un SST « suspendu » ne reçoit plus rien.
4. Tant que le SOS n'est pas pris en charge, un **rappel** est renvoyé chaque minute (15 minutes maximum).

### Mise en place
1. **Clé Web Push** : console Firebase > Paramètres du projet > Cloud Messaging > Certificats Web Push >
   « Générer une paire de clés ». Copier la clé publique dans la constante `VAPID_KEY` de `index.html`.
2. **Fichiers à la racine du site** : `index.html`, `firebase-messaging-sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`.
3. **Fonction serveur** (nécessite le forfait Firebase **Blaze**, avec carte bancaire ; le coût est nul ou
   quasi nul pour quelques alertes) :
   - dans `functions/index.js`, remplacer `SITE_URL` par l'adresse de votre site ;
   - installer les outils : `npm install -g firebase-tools`, puis `firebase login` ;
   - dans ce dossier : `firebase use <votre-projet>` puis `firebase deploy --only functions,database`.
   - la région `us-central1` correspond à une base dont l'URL se termine par `firebaseio.com`. Si votre base
     est dans une autre région (URL en `europe-west1.firebasedatabase.app`), changez `region` dans le fichier.
4. **iPhone** : iOS 16.4 ou plus ; ouvrir le site dans Safari > Partager > « Sur l'écran d'accueil »,
   puis activer les notifications depuis l'application installée. Sur Android, Chrome suffit.

### Voir l'alerte sur un téléphone verrouillé
La notification s'affiche sur l'écran de verrouillage, avec vibration, si le téléphone l'autorise. À régler **une fois**
sur chaque téléphone de SST :
- **Android** : Réglages > Applications > Chrome (ou l'application installée) > Notifications > catégorie du site
  SafeWork : importance « Urgent » (son et fenêtre contextuelle), affichage sur l'écran de verrouillage : « Afficher tout le contenu ».
  Désactiver aussi l'optimisation de batterie pour Chrome.
- **iPhone** : installer l'application sur l'écran d'accueil, puis Réglages > Notifications > SafeWork : autoriser,
  « Écran verrouillé » coché, bannières « Persistantes ». Vérifier que les modes Concentration (Ne pas déranger,
  Travail…) autorisent SafeWork.
- **Test** : onglet SST > choisir son nom > « Tester la réception (écran verrouillé) », puis verrouiller l'écran :
  la notification « ✅ Test SafeWork » doit arriver en quelques secondes.

### Ce que cette solution fait, et ne fait pas
- C'est une **notification** haute priorité avec vibration, pas une vraie sonnerie d'appel : le son est celui des
  notifications du téléphone. Elle ne passe pas outre le mode « Ne pas déranger » ni un volume coupé.
- Selon la marque et l'économie de batterie (Xiaomi, Huawei, Samsung…), certains téléphones retardent les
  notifications : désactiver l'optimisation de batterie pour le navigateur ou l'application installée.
- Pour une vraie sonnerie sur téléphone verrouillé, il faut un **appel téléphonique automatisé** ou un **SMS**
  (service payant, ex. Twilio, branché sur la même fonction) ou une application native avec alarme plein écran.
- Chaque SST doit tester sa réception avant le démarrage (déclencher un SOS de test).

## Versions et mises à jour

Le numéro de version s'affiche en haut de l'écran (à côté du titre) et en bas de page, avec la date.

À chaque mise en ligne :
1. Changer `APP_VERSION` et `APP_DATE` dans `index.html` (ex. `1.0.1`).
2. Mettre le même numéro dans `version.json`.
3. Déposer les deux fichiers sur GitHub.

L'application compare régulièrement son numéro à celui de `version.json` (au démarrage, toutes les 10 minutes et
au retour sur la page). Si le site propose une version plus récente, un bandeau rouge « Nouvelle version
disponible » apparaît avec un bouton **Mettre à jour**. Si aucun bandeau n'apparaît, l'application est à jour.

## Mot de passe superviseur

L'onglet Superviseur demande un mot de passe (mémorisé pour la session du navigateur, bouton « Se déconnecter »).
Le mot de passe est enregistré sous forme d'empreinte (SHA-256) dans la constante `SUP_HASH` de `index.html` ; il n'apparaît pas en clair dans les fichiers.

Pour en choisir un autre : ouvrir la console du navigateur (F12), coller la ligne suivante en remplaçant
`MON_MOT_DE_PASSE`, puis copier le résultat dans la constante `SUP_HASH` de `index.html` :

```js
crypto.subtle.digest('SHA-256',new TextEncoder().encode('safework:'+'MON_MOT_DE_PASSE')).then(b=>console.log([...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,'0')).join('')))
```

Attention : cette protection est faite dans le navigateur, sans serveur. Elle empêche l'accès normal à l'écran
superviseur, mais une personne technique pourrait la contourner et lire les données dans la base Firebase.
Pour une vraie protection, utilisez Firebase Authentication et restreignez les règles de la base.

## Limites à connaître

- Sans notifications push, l'alarme ne sonne que si la page est ouverte sur l'appareil.
- La vibration n'est pas disponible sur iPhone depuis un navigateur.
- Il n'y a pas de détection automatique de chute ou d'immobilité.
- Les graphiques de l'export Excel sont des images, pas des graphiques Excel natifs.
- Ne pas présenter cette application comme un dispositif de sécurité certifié sans validation réglementaire.

## Sécurité (important avant la production)

- Les jetons de notification sont stockés dans `pti/sstTokens`, en écriture seule : les visiteurs ne peuvent pas les lire.
- Le champ « Tél. » de la liste des SST est **lisible par toute personne connaissant l'adresse de la base** : ne le
  renseignez pas tant que l'accès n'est pas restreint.


Les règles fournies ouvrent la base en lecture et écriture à toute personne connaissant l'adresse :
elles servent à tester. L'application enregistre des informations sur la santé de personnes
(blessures, état de la victime) : avant un usage réel, ajoutez une authentification
(Firebase Authentication) et restreignez les règles, par exemple `".read": "auth != null"`,
et vérifiez les obligations RGPD (information des salariés, durée de conservation, accès).
