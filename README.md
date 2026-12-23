


> [!NOTE]
> ### SHIELD: The Undefined End
>
> Active development is on hold until summer 2027
> (July/August) at the earliest, for personal and
> financial reasons.
>
> All SHIELD projects remain free and open source.
> Community contributions are still welcome.
>
> No confirmed return date.
>
> — Shield-77


# Shield Updater

Application 3DS de Shield-77 pour consulter les releases de ses applications, télécharger leurs CIA et, si l’utilisateur le choisit, les installer. La [release 1.1.26](https://github.com/Shield-77/Shield-Updater/releases/tag/1.1.26) contient **ShieldUpdater.cia** (version CIA interne 30).

**État du code public :** le code de la release 1.1.26 et la version CIA interne **30** sont présents dans cet arbre. Le CIA du dossier source local est identique octet pour octet à celui de la release publique (SHA-256). L'archive ZIP 1.1.24 reste historique. Le fond inférieur et les pistes audio ne sont pas redistribués ici ; une reconstruction depuis ce dépôt diffère donc du CIA officiel. Cette comparaison ne remplace pas une reconstruction indépendante. Les contrôles d'intégrité de l'application ne constituent pas une signature indépendante ni une garantie de sécurité absolue.

## Télécharger / Download

**[ShieldUpdater.cia (1.1.26)](https://github.com/Shield-77/Shield-Updater/releases/download/1.1.26/ShieldUpdater.cia)** · [Toutes les releases](https://github.com/Shield-77/Shield-Updater/releases)

FBI : Remote Install > Scan QR Code.

<img src="docs/cia-qr.svg" width="220" alt="QR FBI du CIA 1.1.26" />

## Découvrir SHIELD

| Application | À quoi elle sert |
|---|---|
| [DJ Lite](https://github.com/Shield-77/Shield-DJ-Lite) / [DJ Standard](https://github.com/Shield-77/Shield-DJ-standard-) | Écouter ses MP3 et OGG |
| [Theme Maker](https://github.com/Shield-77/Shield-Theme-Maker) | Créer des thèmes directement sur 3DS |
| [Theme Music Extractor](https://github.com/Shield-77/Shield-Theme-Music-Extractor) | Retrouver les musiques OGG des thèmes |
| [Photo](https://github.com/Shield-77/Shield-Lecteur-d-images-2d-3d) | Regarder des images |
| [MP4 Player](https://github.com/Shield-77/Shield-MP4-Player) | Regarder des vidéos locales |
| [Optimised Converter](https://github.com/Shield-77/Shield-Optimised-MP4-Converter-) | Préparer des vidéos compatibles |
| [MP3 Downloader](https://github.com/Shield-77/Shield-MP3-downloader) | Enregistrer des pistes audio autorisées |
| [Radio](https://github.com/Shield-77/Shield-Radio-3DS) | Écouter des radios Internet |
| [Online Art](https://github.com/Shield-77/Shield-Online-Art) | Consulter des illustrations (expérimental) |
| [Online Archive](https://github.com/Shield-77/Shield-Online-Archives) | Découvrir les archives audio publiques (expérimental) |
| [Checker](https://github.com/Shield-77/Shield-Checker) | Consulter des informations sur sa console |

## Premier lancement et commandes

Le démarrage affiche le guide, puis demande de choisir entre **télécharger seulement** et **télécharger et installer**. Ce choix précède la vérification des releases. Une mise à jour de Shield Updater est annoncée avec sa version ; elle attend la confirmation de l’utilisateur. Il n’y a pas d’installation automatique.

- **Haut/Bas** : choisir une application.
- **A** : ouvrir la confirmation de téléchargement ou d’installation, selon le mode choisi.
- **B** : revenir ou annuler une opération en cours.
- **X** : relancer la vérification de l’application sélectionnée.
- **SELECT** : ouvrir les options, notamment le mode de téléchargement et la langue.
- **START** : quitter.

En mode « télécharger seulement », le CIA vérifié est placé dans `sdmc:/Shield_Download/`. Le dossier est créé au besoin ; le supprimer plus tard n’empêche pas Shield Updater de démarrer. Un téléchargement identique déjà présent est réutilisé ; un nouveau CIA vérifié remplace l’ancien fichier du même nom. L’application contrôle l’identité du titre, sa version, sa taille et son empreinte avant d’annoncer le succès. Elle ne doit jamais confondre les CIA des applications du catalogue.

Pendant l’exécution, la mise en veille est empêchée pour protéger les transferts et installations. Fermer le clapet ne met donc pas la console en veille ; gardez assez de batterie.

## Identité et sources

- Dépôt : [Shield-77/Shield-Updater](https://github.com/Shield-77/Shield-Updater)
- CIA officiel : [ShieldUpdater.cia](https://github.com/Shield-77/Shield-Updater/releases/download/1.1.26/ShieldUpdater.cia)
- Title ID : `000400000A210400`
- Code public actuel : répertoires [`source/`](source/), [`include/`](include/) et [`tools/`](tools/) ; [ZIP source 1.1.24](Shield-Updater-source-1.1.24.zip) conservé comme archive historique

La release 1.1.24 conserve aussi l’ancien nom de fichier `ShieldUniversalUpdater.cia` pour la transition des anciennes versions. Le code actuel recherche `ShieldUpdater.cia`. Les deux fichiers de cette release correspondent au même CIA ; l’ancien nom ne désigne pas un autre projet.

Le code original est distribué sous **GPL-3.0-only** ([LICENSE](LICENSE)). Les ressources tierces gardent leurs propres conditions : [NOTICE.md](NOTICE.md), [crédits audio du CIA](LICENSES/MUSIC-CREDITS.md) et [licence de la police](assets/LICENSE-AtkinsonHyperlegible.txt). Un fork doit identifier son origine et ses modifications, sans se présenter comme une publication officielle de Shield-77.

**Différence entre source public et CIA officiel :** le fanart de Callie utilisé sur l’écran inférieur du CIA officiel n’est pas inclus dans ce dépôt. Il est crédité à **kamrikeen** ; aucune autorisation de redistribution n’est documentée ici. Le source public reconstruit cet écran avec le visuel SHIELD. Les pistes musicales du CIA officiel sont également absentes du source public : leurs crédits et les autorisations encore incertaines sont détaillés dans [MUSIC-CREDITS.md](LICENSES/MUSIC-CREDITS.md). Le lecteur reste dans le code ; sans pistes, il échoue proprement et l’application fonctionne sans musique. Le CIA déjà publié n’est pas modifié par cette synchronisation documentaire.

## Compiler

Installer devkitPro/devkitARM, libctru, les portlibs 3DS libcurl, Jansson, mbedTLS, Tremor et libogg, puis obtenir séparément `makerom` et `bannertool`. Depuis ce dépôt :

```sh
make cia MAKEROM=/chemin/makerom BANNERTOOL=/chemin/bannertool
```

La sortie attendue est `build/ShieldUpdater.cia`. Une compilation depuis ce source public diffère visuellement et musicalement du CIA officiel 1.1.26. Aucun exécutable des outils de construction n’est distribué dans le source.



## À propos de SHIELD

Je suis lycéen et je développe ces applications gratuitement sur mon temps libre. Les cours passent aussi par là, alors les mises à jour peuvent prendre du temps. J'utilise OpenAI Codex, un assistant de programmation par IA, pour générer le code ; je choisis les fonctionnalités et je teste les applications sur ma 3DS.
