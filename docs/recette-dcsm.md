# Recette du gestionnaire en jeu

Protocole de vérification du Dreadcast Script Manager dans un vrai navigateur,
avant publication sur Greasy Fork. À rejouer à chaque version qui touche au
gestionnaire ou à la bibliothèque.

Ce que les tests automatiques ne peuvent pas couvrir : la sémantique exacte du
bac à sable du gestionnaire de userscripts, c'est-à-dire le fait que le `DC`
posé par le DDK chargé en `@require` soit visible depuis le script principal.
Tout le reste est vérifié par `vp test --run`, y compris sur les fichiers
construits.

## Gestionnaires couverts

**Tampermonkey**, **Violentmonkey** et **Greasemonkey 3**, qui fournissent les
`GM_*` synchrones.

**Greasemonkey 4 et FireMonkey ne fonctionnent pas**, et n'ont jamais
fonctionné : ils sont passés exclusivement aux `GM.*` asynchrones, alors que
`DC.LocalMemory` est synchrone depuis la version 1. Les rendre compatibles
demanderait de rendre le stockage asynchrone, donc de casser l'API que les
cinquante scripts publiés utilisent.

---

## Préparation

1. **Exporter la configuration existante** : Paramètres ▾ > Scripts & Skins >
   Exporter la configuration. C'est le filet de sécurité, et le jeu de données
   de l'étape 9.

2. **Désactiver dans le gestionnaire** les deux userscripts Greasy Fork :

   | Userscript                | Pourquoi                                                                                                                                                                                                                             |
   | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
   | Dreadcast Script Manager  | Sinon deux gestionnaires tournent et chargent chacun les scripts.                                                                                                                                                                    |
   | Dreadcast Development Kit | **Non optionnel.** Installé seul, il patche `MenuChat.prototype` sur l'objet de la page ; le nouveau DDK verrait `originalSend` déjà défini et renoncerait à poser le sien. Les commandes de chat garderaient l'ancien comportement. |

3. **Construire et servir** :

   ```bash
   vp run -r build && node tools/serve-dist.ts
   ```

   Puis, dans un second terminal, reconstruire le gestionnaire contre le DDK
   local — la commande exacte est affichée par le serveur :

   ```bash
   DCSM_LOCAL_DDK=http://localhost:8720/ddk.user.js vp run -r build
   ```

   Le build local prend le nom `Dreadcast Script Manager (local)` et le
   namespace `Dreadcast-local` : il n'écrase pas l'installation Greasy Fork et
   démarre sur une mémoire vierge. Il n'a pas d'URL de mise à jour, sinon le
   gestionnaire le remplacerait par la version officielle en pleine recette.

   L'URL du `@require` porte un horodatage regénéré à chaque build. Les
   gestionnaires mettent les `@require` en cache et ne les resollicitent pas au
   rechargement de la page : sans URL neuve, le DDK servi resterait celui du
   build précédent.

   Pour vérifier à travers le gestionnaire un script de `scripts/` pas encore
   publié, ajouter `DCSM_LOCAL_LIST=http://localhost:8720/scripts.json` au
   rebuild. Le serveur sert alors `data/scripts.json`, où chaque script qui
   déclare `dreadcast.catalogueId` dans son `package.json` pointe sur son build
   local. Sans cela, le gestionnaire charge la version que sert `main`. La liste
   est gardée en cache une heure : « Actualiser la liste » la relit tout de suite.

4. **Installer** `http://localhost:8720/dcsm.user.js`, et lui seul. Le DDK n'est
   pas installé : il arrive par `@require`.

---

## Recette

| #   | Action                                                                                                                                   | Ce que ça prouve                                                                                                                                                                                    |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Ouvrir `https://www.dreadcast.net/Main`, console ouverte                                                                                 | **Le point décisif.** Aucune `ReferenceError: DC is not defined`, aucune `TypeError` sur `DC.storage` : le `DC` du `@require` est bien visible depuis le script principal.                          |
| 2   | Lire la console                                                                                                                          | `DCSM - Liste des scripts mise a jour depuis la source distante.`                                                                                                                                   |
| 3   | Fermer la fenêtre d'accueil, recharger                                                                                                   | Elle ne revient pas : `dcsm_intro_disabled` est écrit.                                                                                                                                              |
| 4   | Paramètres ▾ > Scripts & Skins                                                                                                           | Entrée injectée dans le bon menu ; bandeau indiquant la source de la liste ; les scripts non expérimentaux listés.                                                                                  |
| 5   | Filtres section, catégorie, recherche                                                                                                    | Le rendu unique remplace les trois blocs dupliqués de la version précédente.                                                                                                                        |
| 6   | Cocher deux scripts, **fermer sans sauvegarder**, rouvrir                                                                                | Les cases sont revenues à leur état initial. La version précédente appliquait déjà chaque clic.                                                                                                     |
| 7   | Cocher un script simple, Sauvegarder                                                                                                     | Rechargement, puis `DCSM - Le script '<nom>' a ete charge.`                                                                                                                                         |
| 8   | Boutons Documentation, Topic RP, Contact                                                                                                 | Le bouton RP ouvre le topic RP, et non la documentation. Le bouton Contact ouvre un message.                                                                                                        |
| 9   | Importer la configuration exportée en préparation                                                                                        | Configuration réelle reprise. `dcsm_scripts_cache` est volontairement ignoré à l'import comme à l'export.                                                                                           |
| 10  | Mode développeur : voir le détail sous le tableau                                                                                        | Le rendu tient compte du mode en direct. L'ancienne version laissait les filtres révéler les scripts expérimentaux alors que le mode était éteint.                                                  |
| 11  | Ouvrir et fermer la fenêtre cinq fois, puis le contrôle ci-dessous                                                                       | Ni écouteurs ni feuilles de style accumulés.                                                                                                                                                        |
| 12  | Modes dégradés : voir le détail sous le tableau                                                                                          | Le gestionnaire tient quand la source du catalogue est injoignable, et le dit.                                                                                                                      |
| 13  | Ouvrir `/Forum` puis `/EDC`                                                                                                              | Pas de fenêtre — elle n'existe qu'en jeu — mais les scripts de la section correspondante se chargent.                                                                                               |
| 14  | Survoler puis cliquer l'icône ↻ à droite du bandeau de source                                                                            | Infobulle « Actualiser la liste des scripts ». L'icône tourne, le bandeau passe à « Liste à jour » avec l'heure courante, sans rechargement de la page ni perte des cases cochées non sauvegardées. |
| 15  | Mode développeur, activer **Agenda perso**, sauvegarder ; dans l'agenda, activer les rappels avec un événement dans la fenêtre de rappel | Une notification du navigateur s'affiche, sans `ReferenceError: GM_notification is not defined` : le DDK repasse bien `GM_notification` aux scripts chargés.                                        |
| 16  | Réinitialiser                                                                                                                            | Mémoire vidée, retour à l'état d'installation.                                                                                                                                                      |

### Détail de l'étape 10

L'interrupteur « Mode développeur » est en haut de la fenêtre. Deux scripts du
catalogue sont marqués expérimentaux : **DC Mobile Fix** (Jeu / Correctifs) et
**DC Dynamic Message V2** (Jeu / UI). Ils s'affichent préfixés d'un `[DEV]`
rouge.

1. Mode éteint, filtre catégorie sur **Correctifs** : aucune ligne `[DEV]`.
   C'est le point qui compte — les gestionnaires de filtre de l'ancienne version
   réappliquaient le rendu sans le filtre d'expérimentalité.
2. Allumer : la liste se redessine immédiatement, sans sauvegarde ni
   rechargement, et `[DEV] DC Mobile Fix` apparaît dans la vue filtrée.
3. Éteindre : il disparaît aussitôt.

Contrôle chiffré : filtres sur « Tous », la colonne `#` numérote à partir de 0.
Dernière ligne à **53** mode éteint, **55** mode allumé.

Laisser le mode éteint avant de sauvegarder : sauvegarder avec le mode allumé
rend les scripts expérimentaux réellement chargeables.

### Pyrope : recette d'intégration

Pyrope est référencé en version Greasy Fork **0.3.1** (`1986548`). La recette
en jeu a été validée par l'utilisateur. La compatibilité des plugins externes
et leur ordre de chargement restent à vérifier au cas par cas.
Pyrope est un script externe ; ses anomalies doivent être signalées à son
auteur, Ezio, et non corrigées dans ce dépôt.

**Préparation.** Suivre la préparation générale et construire le DCSM local
avec **les deux** variables `DCSM_LOCAL_DDK` et `DCSM_LOCAL_LIST` : sans le
catalogue local, le gestionnaire ne voit pas l'entrée avant sa publication.
Dans PowerShell, après avoir lancé le serveur local :

```powershell
$env:DCSM_LOCAL_DDK='http://localhost:8720/ddk.user.js'
$env:DCSM_LOCAL_LIST='http://localhost:8720/scripts.json'
vp run -r build
```

Exporter la configuration, désactiver les installations autonomes de Pyrope,
du DCSM et du DDK, puis installer le DCSM local seul. Actualiser le catalogue,
cocher Pyrope, sauvegarder et recharger.
Ne pas installer Pyrope simultanément comme userscript autonome : cela
installerait deux instances ou deux jeux de hooks.

| Action                                                                                                                        | Résultat à vérifier                                                                                                                                                                                                                          |
| ----------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Consulter la console et ouvrir un deck                                                                                        | Le DCSM annonce le chargement, puis Pyrope annonce son initialisation ; le deck affiche `[+] Pyrope loaded`. Une annonce DCSM seule ne prouve pas l'initialisation asynchrone de Pyrope.                                                     |
| Fermer et rouvrir le deck, puis recharger la page                                                                             | Le message apparaît une fois par ouverture, sans erreur ni duplication.                                                                                                                                                                      |
| Exécuter `pyropectl list-plugins` et `pyropectl --help`                                                                       | La liste contient `pyropectl`, `clipboard`, `setcolor` et `native-commands-overrider` ; l'aide s'affiche et la saisie redevient possible.                                                                                                    |
| Exécuter `setColor lime`, une commande produisant un résultat, puis recharger                                                 | La couleur est appliquée et conservée. Une couleur invalide produit une erreur ; `setColor reset` rétablit l'affichage par défaut. Vérifier aussi les résultats natifs, car la règle CSS de Pyrope s'applique aux lignes du deck en général. |
| Exécuter plusieurs commandes puis cliquer sur le bouton de copie                                                              | Une coche confirme la copie. Coller dans un endroit privé : la version 0.3.1 copie tout le terminal, commandes et résultats compris, et non uniquement le dernier résultat. Ne pas partager les données copiées.                             |
| Exécuter une commande native sûre, puis `assurance <personnage>` et `assurance <personnage> --legacy` sur une cible autorisée | La commande native fonctionne ; l'assurance affiche respectivement les détails et les flags, sans doublons ni erreur, et le prompt revient.                                                                                                  |
| Activer séparément puis ensemble **DC - Date fixed** et **DeckExportData**                                                    | Leurs commandes habituelles et celles de Pyrope continuent de fonctionner ; vérifier aussi la copie, les résultats et les éventuels doublons.                                                                                                |
| Désactiver Pyrope, sauvegarder et recharger                                                                                   | Son message, ses commandes et son bouton disparaissent ; le deck et les autres scripts continuent de fonctionner.                                                                                                                            |

**Cyberdeck.** Si un cyberdeck est accessible, comparer avec et sans Pyrope
une commande sûre, puis une commande Pyrope appropriée telle que
`deck assurance <personnage>`, dans des conditions autorisées. Le code du
jeu archivé attend une promesse de `Deck.executeCommand`, tandis que Pyrope
ne renvoie rien pour ses commandes interceptées : une erreur sur `.done()`
est donc possible. Relever le contexte et l'erreur exacte. Si l'accès est
impossible, noter ce point comme non vérifié, pas comme réussi.

**Plugin externe.** Les quatre plugins ci-dessus sont intégrés à Pyrope et
n'ont pas d'entrée séparée dans le DCSM. Pour tester un plugin externe, dans
une copie de travail de recette uniquement, placer le code ci-dessous dans
`packages/dcsm/dist/pyrope-test.user.js` avant de démarrer le serveur local.
Ajouter temporairement à `data/scripts.json` une entrée de script `game`,
activable en mode développeur, dont l'URL est
`http://localhost:8720/pyrope-test.user.js`. Avec le catalogue local, activer
Pyrope et ce plugin, sauvegarder et recharger. La console doit afficher
`[Pyrope test] enregistré` et la commande `pyropetest` doit répondre
`Plugin de test chargé.`. Répéter avec le plugin exécuté avant Pyrope, puis
après son initialisation : l'ordre des entrées ne garantit pas l'ordre
d'exécution, car le DCSM télécharge les scripts en parallèle. Pour maîtriser
ces deux cas, déclencher au besoin le code de test dans la console de la page
avant ou après l'initialisation, en complément du chargement par le DCSM.

```js
(() => {
  const register = (pyrope) => {
    void pyrope
      .registerPlugin({
        name: 'dcsm-test',
        init(api) {
          api.registerCommand({
            name: 'pyropetest',
            execute: () => api.print('Plugin de test chargé.'),
          });
        },
      })
      .then(() => console.info('[Pyrope test] enregistré'))
      .catch((error) => console.error('[Pyrope test] échec', error));
  };

  if (window.pyrope?.isInitialized()) {
    register(window.pyrope);
  } else {
    window.addEventListener('pyrope:ready', (event) => register(event.detail.pyrope), {
      once: true,
    });
  }
})();
```

Ne pas exécuter le test deux fois dans la même page : Pyrope refuse les noms
de plugins en double. Un userscript installé séparément peut avoir un contexte
différent selon le gestionnaire ; vérifier ce cas séparément avant de conclure.
Après la recette, supprimer uniquement l'entrée et le fichier temporaires,
recharger et rétablir la configuration exportée. Ne pas les publier.

### AITL Mémoire et Thème Horny : recette d'intégration

Deux scripts externes de Mnémosyne, en section `game`, catégorie `ui` :
**AITL Mémoire** 1.3.2 (`1956543`) et **Thème Horny** 1.13.0 (`2020487`).
Leurs anomalies doivent être signalées à leur autrice et non corrigées dans
ce dépôt.

**Préparation.** Comme pour Pyrope : DCSM local construit avec
`DCSM_LOCAL_DDK` **et** `DCSM_LOCAL_LIST`, installations autonomes de ces deux
scripts désactivées, catalogue actualisé.

| Action                                                    | Résultat à vérifier                                                                                                                            |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Activer **AITL Mémoire** seul, sauvegarder, ouvrir l'AITL | Mode sombre, images redimensionnées, prévisualisation de l'annonce ; l'extraction de données copie dans le presse-papiers (`GM_setClipboard`). |
| Activer **Thème Horny** seul, sauvegarder, recharger      | Couleurs appliquées dès le chargement, fenêtre de réglages fonctionnelle, réglages conservés au rechargement, avatars communautaires affichés. |
| Activer les deux ensemble                                 | Aucune erreur en console, l'AITL reste lisible sous le thème.                                                                                  |
| Activer **AITL Mémoire** et **AITL - Du premier coup !**  | Les deux prévisualisent l'annonce : relever les doublons ou conflits, pour décider s'il faut prévenir les joueurs.                             |
| Désactiver chacun, sauvegarder, recharger                 | L'AITL et l'interface reviennent à leur apparence d'origine.                                                                                   |

**Points de vigilance.**

- Thème Horny est déclaré `@run-at document-start`, alors que le DCSM le
  charge après le chargement de la page. Le script attend `DOMContentLoaded`
  seulement si le document est encore en chargement : un léger flash de
  l'apparence native est attendu, pas une erreur.
- Thème Horny lit son CSS sur la branche `main` de
  `raw.githubusercontent.com/lauryn-alt/TEST-HORNY`, donc hors de l'épinglage :
  l'apparence peut changer sans nouvelle révision Greasy Fork. Il s'agit de
  CSS et d'images, pas de code.
- Thème Horny lit aussi une table Supabase publique (avatars communautaires),
  en `GET` uniquement, avec une clé publiable et une requête fixe : aucune
  donnée du joueur n'est transmise.

### Retrait de Pimp My Pion

Importer une ancienne configuration où `pimpmypion` est activé, puis recharger :
le script ne doit pas apparaître ni être chargé, et les autres activations
doivent rester intactes. Répéter avec un ancien cache frais et avec un cache
périmé lorsque la source est injoignable. Les réglages du script dans le
`localStorage` partagé du jeu sont conservés.

### Détail de l'étape 12

**Le panneau Réseau des devtools ne sert à rien ici.** `GM_xmlhttpRequest` est
exécuté par l'extension, pas par la page : la requête ne traverse jamais la pile
réseau de l'onglet, n'y apparaît pas, et le blocage d'URL n'a aucune prise sur
elle. C'est la raison d'être de cette API.

On force donc l'échec depuis le script lui-même, dans l'éditeur du gestionnaire
de userscripts. Les constantes sont lisibles telles quelles dans le fichier
installé — c'est à cela que sert `minify: false`.

**Liste en cache périmée.** Deux remplacements :

| Chercher                   | Remplacer par            | Effet                                                                                                            |
| -------------------------- | ------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| `var FETCH_TIMEOUT = 8e3;` | `var FETCH_TIMEOUT = 1;` | La requête expire au bout d'une milliseconde : un échec de transport réel, sans toucher au réseau de la machine. |
| `< 36e5`                   | `< 0`                    | Le cache est toujours jugé périmé, donc une requête est toujours tentée.                                         |

Attendu au rechargement : bandeau rouge « ⚠ Source injoignable : liste en cache
du … », la trace `DCSM - Mise a jour impossible, la liste en cache est
conservee` en console, et les scripts qui se chargent quand même.

**Liste de secours embarquée.** Garder les deux modifications et cliquer
**Réinitialiser**, ce qui vide le stockage, cache compris. Attendu : « ⚠ Source
injoignable : liste de secours embarquée, potentiellement incomplète », et les
scripts qui se chargent toujours. Cela couvre aussi l'étape 16.

Réinstaller ensuite le userscript depuis le serveur local pour revenir à un
fichier intact.

Contrôle objectif à coller en console à l'étape 11 :

```js
({
  styles: document.querySelectorAll('style').length,
  tooltips: [...document.querySelectorAll('style')].filter((s) =>
    s.textContent.includes('.tooltiptext'),
  ).length,
  modales: document.querySelectorAll('#scripts_modal').length,
});
```

`tooltips` doit valoir 1 quel que soit le nombre d'ouvertures. La version
précédente réinjectait la feuille à chaque infobulle construite, soit cinq par
ligne de script.

### Passage sur Violentmonkey

Étapes 1, 2, 4, 7 et 12 uniquement : il s'agit de confirmer que le partage de
`DC` et le chargement des scripts tiennent sur un autre bac à sable.

---

## Si l'étape 1 échoue

C'est le seul scénario qui remet en cause la conception.

1. En console, dans le contexte du userscript : `typeof DC`. S'il vaut
   `"undefined"`, le `@require` n'a pas partagé sa portée globale.
2. Vérifier dans l'onglet Externals du gestionnaire que le `@require` a bien été
   téléchargé depuis `localhost` et non servi depuis le cache.
3. Le correctif serait d'ajouter, en pied du fichier du DDK et hors de son
   IIFE, `var DC = globalThis.DC, Util = globalThis.Util;` — le mécanisme de
   portée partagée sur lequel s'appuyait la version 1. Attention :
   `build.rolldownOptions.output.footer` injecte la ligne **deux fois**, dont
   une à l'intérieur de l'IIFE où elle redéclare le `DC` du bundle. Il faut
   passer par un greffon Vite qui écrit dans l'artefact émis.

## Retour en arrière

Supprimer le userscript `(local)`, réactiver les deux userscripts Greasy Fork.
La configuration d'origine n'a pas été touchée : le build local utilise un
namespace distinct, donc une mémoire distincte.
