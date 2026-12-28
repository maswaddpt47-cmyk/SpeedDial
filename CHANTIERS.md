# CHANTIERS — SpeedDial

État au **26/12/2026** (Paris), base `f79f79b` (`main`), déploiement ✅
(12/12/2026). Depuis le 24/11/2026 : garde « écran vierge » (`2055817`) et
relance après 422 (`f79f79b`) ; `AGENTS.md` porte les règles 80 à 83
(`bdba131`). Relu par « pull » le 26/12/2026 : code lu, pas retesté. Aucun bloc
AGORA ouvert, aucune PR ouverte.
Android : raccourci Chrome (et non appli installée) validé par l'utilisateur le
26/12/2026, les tuiles ne s'ouvrent plus dans le panneau à croix.
Écran d'attente : anneau prolongé jusqu'aux tuiles (26/12/2026, capture d'un
écran sombre nu), vu par l'utilisateur sur Android.
Prochaine action : chantier 1.

Carnet de reprise : ce qu'une session sans historique doit savoir pour
continuer. Mis à jour à chaque avancée, pas en fin de session. Une tâche
terminée **sort** de ce fichier (son récit est dans `git log`) ; seul ce qui
ne doit pas être défait remonte dans la dernière section.

## Décisions à trancher

Aucune pour l'instant. Chaque décision à trancher est candidate à un bloc
`AGORA.md` (AGORA installée le 13/11/2026, section « AGORA » de `CLAUDE.md`).

## Chantiers restants (par priorité)

1. **Erreur 422 à « Sauvegarder maintenant » (24/11/2026) — cause non établie.**
   Depuis `f79f79b`, un 422 relit le `sha` et relance l'envoi une fois (1,5 s).
   Non confirmé sur le vrai GitHub. Si l'erreur revient : demander le texte
   exact (`erreur 422 : <message>`) ; hypothèse non vérifiée : règle du dépôt de
   sauvegarde. Le dépôt privé n'est pas lisible depuis une session Claude.

2. **Vérifier sur le vrai GitHub** (testé seulement avec une fausse API, le
   sandbox n'a pas accès à GitHub) : la bannière « sauvegarde plus récente »
   (elle n'apparaît qu'après une sauvegarde faite depuis un autre appareil).
   Aussi non vérifié sur le vrai GitHub (20/11/2026) : les messages d'erreur
   403 / 404 et la sonde `GET /repos/<dépôt>` de la liste (testés avec
   une fausse API seulement, sauf le 401 confirmé par l'utilisateur sur le
   vrai GitHub le 21/11/2026 à 00:22 ; hypothèse non vérifiée : GitHub répond 200 à
   cette sonde avec un jeton limité à ce dépôt, Metadata étant accordé d'office).
   Confirmés par l'utilisateur le 07/10/2026 : la sauvegarde manuelle et la
   liste de « Mes repos » (avec le token configuré).
3. **Glisser-déposer au toucher** : le glisser-déposer natif du navigateur ne
   marche en général pas sur mobile ; non testé sur téléphone.
4. **Jeton GitHub en `localStorage`** (clé `speeddial_modern_v1_gh_token`) sur
   l'origine `maswaddpt47-cmyk.github.io`, **partagée** avec les autres
   applis du compte : une faille d'injection dans l'une d'elles peut le lire.
   Atténué : jeton à grain fin, limité au dépôt de sauvegarde (Contents
   lecture/écriture), avec expiration à renouveler et à recoller sur chaque
   appareil.
5. **Mineur RGPD** : les favicons passent par `google.com/s2/favicons` (le
   domaine de chaque tuile est transmis à Google). Pas de solution retenue.

## Points à ne pas défaire

- **Pas de liens `intent://` pour les tuiles** (26/12/2026) : essayé
  (`c75d306`), retiré ; l'appli installée sur Android ouvrait toujours le
  panneau à croix de Chrome (constat de l'utilisateur).
- **Pas de couleur par catégorie** (décision de l'utilisateur, 07/10/2026) :
  la couleur du point devant le titre reste calculée automatiquement. La
  demande « option couleur sable » concernait le thème Sable, livré.
- **Compteur de visites : ne pas le recréer** (décision de l'utilisateur,
  07/10/2026). Le champ \`visits\` d'un ancien fichier est ignoré.
- **Dépôt de sauvegarde par défaut en dur** (`GH_REPO_DEFAULT` dans le gabarit) :
  voulu par l'utilisateur le 13/10/2026, qui annule le retrait du 07/10/2026
  (saisie jugée inutile). Une valeur saisie dans « Sauvegarde » reste
  prioritaire ; « Mes repos » en déduit le compte.
- **Erreurs de la sauvegarde GitHub exactes selon le code reçu** (20/11/2026) :
  le 20/11/2026, « dépôt introuvable pour ce token » avait envoyé sur une
  fausse piste alors que le jeton collé n'était pas celui du dépôt (proposé
  par Proton Pass, celui d'une autre appli). 401 = jeton refusé, 404 = pas
  d'accès au dépôt ou dépôt inexistant, 403 = droits insuffisants, autre =
  `erreur <code>` (méthode `ghErr`). Pour la liste, un 404 sur `backups` ne
  devient une erreur que si `GET /repos/<dépôt>` échoue aussi : sans cette
  sonde, un dépôt encore vide afficherait à tort « pas d'accès » au premier
  usage. Ne pas remettre un 404 qui retourne `[]` sans cette sonde.
- **Sauvegarde GitHub refusée sans aucun raccourci** (`2055817`) : évite qu'un
  navigateur neuf écrase une bonne sauvegarde par un état vide. Ne pas retirer.
- **Lecture du `sha` sans cache avant d'écraser un fichier** (24/11/2026) :
  l'API Contents répond `Cache-Control: private, max-age=60` (constaté en-tête
  à l'appui) ; un `fetch` par défaut réutilise la réponse pendant 60 s
  (constaté sur serveur local) et enverrait un `sha` périmé. Garder
  `cache: 'no-store'` sur cette lecture. Défaut latent corrigé, non prouvé
  comme cause du 422 du 24/11/2026. Les erreurs hors 401/403/404 affichent
  aussi le texte `message` de GitHub (méthode `ghFail`).
- **Édition de `index.html`** : uniquement via la ligne JSON du gabarit
  (voir `CLAUDE.md`, section Architecture), échappement `<\u002F` obligatoire,
  aller-retour identique vérifié. Un `</script>` brut casse le dépaquetage.
- **`sw.js` en réseau d'abord** (cache v4) : le cache en priorité servait de
  vieilles versions après déploiement (constaté le 07/10/2026).
- **Champ du token dans un `<form>`** (13/11/2026, même correctif que sms-mail-multi `b9ab2bf`) : sans formulaire, `name` ni `autocomplete`, Proton Pass ne propose pas le token. Garder l'identifiant caché hors écran par `left:-9999px`, pas `display:none`. Proton Pass propose bien le token : confirmé par
  l'utilisateur le 13/11/2026.
- **Manifeste et enregistrement du service worker dans le gabarit** (13/11/2026) : depuis la refonte en bundle, ils avaient disparu et l'appli n'était plus installable. Le `<head>` extérieur est remplacé au dépaquetage : ne pas les y remettre. Installation confirmée par l'utilisateur sur son Android le 13/11/2026. Icônes rendues avec la police de secours du sandbox (le « S » n'est pas en Georgia) : à refaire seulement si l'utilisateur le demande.
- **Déploiement en deux tâches** (`build` puis `deploy`, 24/11/2026, `5996d59`) : dans une seule tâche, « No artifacts named github-pages » faisait échouer un déploiement sur deux. Garder la tâche `deploy` et l'étape « Deploy to GitHub Pages » : le script de MD-LIB les reconnaît par ces noms.
- **Restauration GitHub** : remplace toutes les données locales, confirmation
  à conserver. L'alerte n'apparaît pas tant que des modifications locales ne
  sont pas encore envoyées (20 s).
- **« Mes repos »** exclut tout repo dont le nom contient « backup »
  (demande du 07/10/2026).
- **Push sur `main` uniquement**, même si la session impose une autre branche
  (`CLAUDE.md`). L'ancien `index.html` vanilla reste dans l'historique
  (commit `79346d7`).

## Pistes

Aucune piste proposée selon la règle des trois pistes maximum : voir les
décisions à trancher ci-dessus.

## Retest du 28/12/2026 — attente au démarrage
Version testée : 656163a5ba69213fcc8a7708f7f3058d0c94470a
Données : fictives
Verdict : partiel
Preuves : Diff depuis f79f79b, y compris le gabarit décodé. CI https://github.com/maswaddpt47-cmyk/SpeedDial/actions/runs/52001689592 réussie. Chromium isolé 390 × 844, requêtes externes bloquées. Au démarrage, observation successive de __bundler_thumbnail et sd-attente puis retrait de sd-attente et présence de texte dans la page. Sur copie fictive privée de la balise de gabarit, « Error: missing bundle data » passe en affichage block et le message est au premier plan au point contrôlé.
Limites : Le premier essai de défaut modifiait aussi le sélecteur et a été écarté. La continuité visuelle image par image et le rendu des tuiles ne sont pas établis. Aucun changement de stockage ou de reprise. Téléphone physique, accès de secours et copie indépendante non vérifiés.
