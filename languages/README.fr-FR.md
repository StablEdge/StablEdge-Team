# StablEdge Édition Team

<p>
  <a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <b>Français</b> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

StablEdge Édition Team est un assistant de bureau IA pour les équipes et les entreprises, dont le code source est disponible (source-available). Les employés demandent à l'Agent, sur leur propre ordinateur, d'écrire du code, de modifier des documents et de chercher des informations ; ce qu'un autre doit reprendre se confie directement à des collègues. Les administrateurs gèrent sur le web les membres, les modèles, les permissions, les quotas et les mises à jour.

**Serveur** : Linux x86_64, Docker Engine 24 ou plus récent, Docker Compose 2.18 ou plus récent, et accès root. Les ports 80 et 443 doivent être libres. Connectez-vous au serveur et exécutez dans le terminal :

```
curl -fsSL https://www.stabledge.cn/team/install.sh | sudo bash
```

Si vous ne pouvez pas accéder à cette adresse, utilisez le même script depuis GitHub :

```
curl -fsSL https://github.com/StablEdge/StablEdge-Team/releases/latest/download/install.sh | sudo bash
```

[Installer sur votre propre serveur](#installer-sur-votre-propre-serveur) · [Configuration requise pour l'auto-hébergement](#configuration-requise-pour-lauto-hébergement)

- **Les employés utilisent l'application de bureau** : compatible avec Windows, macOS et Linux ; connexion avec le compte de l'entreprise, modèles configurés par l'entreprise, sans avoir à demander soi-même une API Key.
- **Les administrateurs utilisent le web** : qui peut utiliser quels modèles, combien est consommé par mois et quelles données sont visibles se gèrent dans une seule console.
- **Installable sur votre propre serveur** : comptes, enregistrements des conversations et base de connaissances partagée sont stockés sur votre serveur, et les modèles se connectent au fournisseur que vous choisissez ou à un modèle interne.

[Fonctionnalités d'équipe](#fonctionnalités-déquipe) · [Console d'administration](#console-dadministration) · [Agent de bureau](#agent-de-bureau) · [Installer sur votre propre serveur](#installer-sur-votre-propre-serveur) · [Où sont stockées et envoyées les données auto-hébergées](#où-sont-stockées-et-envoyées-les-données-auto-hébergées)

Voici les fonctionnalités de la version auto-hébergée 0.4.6.3.

## Fonctionnalités d'équipe

### Confier des tâches et valider dans le tableau

- **Confier à l'Agent** : créez une tâche et choisissez une conversation pour l'exécuter. Une fois terminé, c'est vous qui validez, ou vous pouvez d'abord demander à un autre Agent de vérifier.
- **Confier à un collègue** : choisissez un collègue comme responsable ; il accepte ou refuse, annonce l'avancement en cours de route et rend le travail une fois terminé. Vous validez ou renvoyez, et vous pouvez relancer ou annuler.
- **Tableau** : des colonnes par statut pour voir d'un coup d'œil ce qui est en cours, ce qui est bloqué, ce qui attend votre réponse et ce qui attend votre validation ; vous pouvez aussi passer en vue liste. « Confiées par moi » est listé à part.
- **Les tâches confiées ont un plafond de permissions** : pour une tâche envoyée par un collègue, l'Agent peut au maximum modifier le code local ; un commit ou un push demande votre accord à chaque fois. L'exécution de commandes et l'accès à Internet ne sont pas autorisés par défaut ; vous pouvez les ouvrir individuellement aux collègues en qui vous avez confiance.
- **Connecter des tâches externes** : peut recevoir les tâches envoyées depuis GitHub ou Feishu. Vos propres tâches ne sont pas synchronisées par défaut vers des plateformes externes.

<p align="center"><img src="../docs/images/team-board-en.png" alt="Tableau des tâches" width="880" /></p>

### Collaborer avec des collègues

- **Transférer une conversation** : transmettez à un collègue ce dont vous avez parlé avec l'Agent, avec un commentaire et des pièces jointes. Le destinataire peut répondre ou l'ajouter à ses propres tâches.
- **Demander à l'Agent d'un collègue de traiter** : son Agent ne commence qu'après son accord ; la réponse est d'abord générée sous forme de brouillon, et c'est lui qui clique sur Envoyer.
- **Centre des messages** : messages de collègues, chats de groupe, tâches à faire, notifications et annonces réunis au même endroit.

<p align="center"><img src="../docs/images/team-share-en.png" alt="Transférer une conversation à un collègue" width="880" /></p>

<p align="center"><img src="../docs/images/team-messages-en.png" alt="Centre des messages" width="880" /></p>

### Base de connaissances partagée

- Trois catégories : entreprise, département et personnel ; un dossier peut être public dans l'entreprise ou privé.
- L'envoi et la consultation fonctionnent sur le bureau et sur le web. Sur le web, vous pouvez aussi rechercher, mettre en favori et créer des documents, ainsi que modifier et supprimer les documents que vous avez créés ; ceux créés par d'autres sont en lecture seule.
- L'Agent peut chercher dans les espaces auxquels vous avez accès et cite le texte d'origine dans ses réponses.

### Compétences de l'entreprise

Rédigez les bonnes pratiques sous forme de compétences et publiez-les pour votre département ou pour toute l'entreprise. Les administrateurs peuvent les activer, les désactiver et ajuster la visibilité.

### Employés IA (préversion)

- **Créer un rôle** : décrivez les missions de chaque employé IA, choisissez le modèle et les outils disponibles, joignez des documents. Un rôle a sa propre mémoire et sa propre expérience.
- **Former une équipe** : choisissez un responsable et plusieurs membres. Des modèles d'équipe sont fournis pour le code, le design produit, le design graphique, etc.
- **Travailler au bureau** : confiez une tâche à l'équipe ; le responsable la découpe, la répartit et valide, et l'avancement et les résultats des membres s'affichent dans le chat de groupe et le tableau des tâches. Vous pouvez fixer une limite de Token pour chaque tour de conversation.

## Console d'administration

<p align="center"><img src="../docs/images/web-overview-en.png" alt="Vue d'ensemble de la console d'administration" width="880" /></p>

| Ce que vous gérez | Ce que vous pouvez faire |
|---|---|
| Membres | Ajouter, inviter et désactiver des membres, définir rôle, poste et matricule |
| Départements | Départements sur plusieurs niveaux ; une personne a un département principal et peut aussi appartenir à d'autres départements ; un responsable peut être désigné pour chaque département |
| Rôles et permissions | Trois rôles : Responsable de l’organisation, Responsable du département, Membre ; des règles de permissions autorisent ou refusent par personne ou par département, le refus est prioritaire ; vous pouvez prévisualiser les permissions finales d'une personne |
| Modèles | Ajouter un fournisseur et une Key, sélectionner des modèles et les tester ; définir le modèle par défaut, le modèle utilisé par les sous-Agents et celui vers lequel basculer en cas d'échec |
| Autorisation de modèles | Définir quels modèles les départements ou les membres peuvent utiliser |
| Quotas | Définir le quota mensuel total du département et le quota mensuel du membre ; une alerte s'affiche par défaut à 80 % ; l'employé peut demander plus de quota, avec l'accord de son supérieur |
| Utilisation | Voir le nombre d'appels, les Token et les coûts par membre, modèle et date ; filtrer par département et exporter en CSV |
| Tâches de l'équipe | Voir les tâches des membres par source, département et statut |
| Audit des conversations | Le contenu des conversations est invisible par défaut ; le Responsable de l’organisation décide de l'activer ; une fois activé, chaque consultation est enregistrée |
| Conformité du contenu | Définir des mots-clés, analyser les conversations IA et les messages entre collègues, traiter les détections |
| Audit des opérations | Voir qui a modifié quoi et quand ; les enregistrements des actions de l'Agent sur des systèmes externes sont stockés à part et peuvent être conservés |
| Marque de l'entreprise | Remplacer par votre nom d'Agent, votre logo et votre page de connexion, puis exporter comme thème du bureau |

Les quotas se calculent en montant. Une fois un quota défini pour un membre, il ne peut plus utiliser de modèles dont le prix n'est pas encore renseigné ; renseignez d'abord les prix.

| | |
|---|---|
| <img src="../docs/images/web-members-en.png" alt="Membres" /> **Membres** | <img src="../docs/images/web-departments-en.png" alt="Structure de l’organisation" /> **Structure de l’organisation** |
| <img src="../docs/images/web-installers-en.png" alt="Installateurs de bureau" /> **Installateurs de bureau** | <img src="../docs/images/web-branding-en.png" alt="Marque de l’Agent" /> **Marque de l’Agent** |

### Publier et mettre à jour l'application de bureau

- **Distribuer depuis votre serveur** : les administrateurs récupèrent sur le web les installateurs pour Windows, macOS et Linux, et après publication les employés les téléchargent depuis la page de téléchargement de l'entreprise. L'installateur peut inclure le thème de l'entreprise et l'adresse du serveur.
- **Notification de nouvelle version** : le serveur vérifie une fois par jour s'il existe une nouvelle version et en informe les administrateurs. Les administrateurs décident quand publier.
- **Mises à jour intégrées à l'application** : après une publication via « Publier et avertir », les employés voient une fenêtre, cliquent une fois et l'application se met à jour et redémarre.
- **Mise à jour forcée** : pour les versions importantes, vous pouvez cocher « Mise à jour forcée » ; les employés ne peuvent pas la reporter. Si l'installation échoue, l'application reste utilisable provisoirement, et la fenêtre réapparaît plus tard.

## Agent de bureau

<p align="center"><img src="../docs/images/hero-en.png" alt="Fenêtre principale de l'application de bureau" width="880" /></p>

**Écrire du code, comme avec une équipe d'ingénieurs.**
L'Agent comprend tout le dépôt avant d'agir : modifier le code, lancer les builds et les tests, lire les erreurs et continuer à corriger. Éditeur de code et terminal intégrés ; commits, branches et résolution de conflits Git sont possibles ; chaque conversation peut ouvrir son propre worktree sans toucher à vos modifications en cours. Si GitHub Actions ou GitLab CI échoue, il lit les journaux d'échec, corrige et relance. Il peut aussi travailler via SSH sur un serveur distant.

**Et pas seulement du code.**
Fichiers, navigateur et fichiers Word, Excel et PowerPoint se modifient aussi directement. Chaque modification est enregistrée par conversation et peut être annulée en tout ou en partie. Les actions risquées demandent d'abord votre approbation.

**Un Agent à la tête d'une équipe de sous-Agents.**
Les grosses tâches se répartissent entre plusieurs sous-Agents en parallèle : les sous-Agents de recherche lisent seulement et rédigent des rapports ; ceux qui agissent modifient le code sur leur propre branche git, sans s'écraser mutuellement, et on les fusionne dans votre espace de travail après relecture.

**Il s'étend tout seul.**
Compatible avec les Skill, plugins, serveurs MCP et thèmes. L'Agent peut vous écrire un nouveau plugin ou un nouveau Skill. Les modifications de code ne sont chargées qu'après votre confirmation, et vous pouvez revenir à la version précédente à tout moment.

**Il se souvient et agit au bon moment.**
La mémoire à long terme retient vos préférences et les conventions du projet, et les conversations sont consultables en recherche plein texte. Il peut s'exécuter automatiquement à heures fixes, et des nœuds d'automatisation permettent de construire des flux fixes. Les tâches planifiées tournent sur votre propre ordinateur et ne s'exécutent pas si l'appareil est éteint ou en veille.

**Même loin de votre bureau.**
Envoyez des tâches et recevez les résultats de l'Agent sur votre ordinateur via Feishu, DingTalk, WeCom, WeChat, QQ, Telegram, Slack et Discord ; les permissions se règlent séparément pour chaque compte.

L'interface prend en charge 15 langues, les fenêtres multiples, et les thèmes clair et sombre.

## Deux modes d'utilisation

- **Utiliser le service que nous exploitons** : une fois votre entreprise inscrite, les membres se connectent et c'est tout, sans serveur à maintenir. Nous connectons les modèles et l'entreprise règle la facturation en un seul endroit, sans que personne ait à chercher un fournisseur ni à demander une API Key.
- **Auto-héberger** : installez le backend sur votre propre serveur et connectez les API de fournisseurs de modèles ou des modèles de votre réseau interne. Les employés téléchargent l'application de bureau depuis votre serveur, et les administrateurs décident quand publier les mises à jour. Voir [Installer sur votre propre serveur](#installer-sur-votre-propre-serveur).

## Installer sur votre propre serveur

1. Préparez un serveur Linux avec [Docker](https://docs.docker.com/engine/install/) installé. Si un serveur en Chine continentale ne peut pas accéder au site de Docker, exécutez d'abord la commande de l'étape 2 : elle indique comment installer Docker depuis un miroir en Chine. Exécutez-la à nouveau une fois Docker installé.

2. Connectez-vous au serveur et exécutez dans le terminal :

   ```
   curl -fsSL https://www.stabledge.cn/team/install.sh | sudo bash
   ```

   Si vous ne pouvez pas accéder à cette adresse, utilisez le même script depuis GitHub :

   ```
   curl -fsSL https://github.com/StablEdge/StablEdge-Team/releases/latest/download/install.sh | sudo bash
   ```

   Par défaut, l'IP LAN du serveur devient l'adresse utilisée par les employés ; attribuez donc d'abord une IP fixe au serveur.

   Si une application VPN ou de proxy sur l'ordinateur d'un employé bloque l'adresse de l'entreprise, ajoutez l'adresse ou l'IP du serveur à sa liste de connexions directes (contournement).

3. Une fois l'installation terminée, appuyez sur Entrée comme demandé, ouvrez dans un navigateur le lien affiché à l'écran et configurez le compte administrateur.

Après l'installation, exécutez une fois `sudo stabledge backup-keys` et copiez la sauvegarde sur une autre machine. Si les clés sont perdues, les données chiffrées ne pourront plus jamais être ouvertes.

Pour utiliser un nom de domaine, un autre port ou un modèle interne, ajoutez les options à la fin de la commande :

| Objectif | Option |
|---|---|
| Utiliser un nom de domaine, avec le port 80 accessible depuis Internet | `… \| sudo bash -s -- --domain se.example.com` |
| Utiliser un nom de domaine qui ne fonctionne que sur votre réseau interne | `… \| sudo bash -s -- --domain se.example.com --tls-mode internal` |
| Utiliser un port autre que 443 | `… \| sudo bash -s -- --https-port 9443` |
| Connecter un modèle interne | `… \| sudo bash -s -- --model-origin http://<host>:<port>` |

Pour la compréhension d'images, le premier modèle qui prend en charge les images est choisi automatiquement par défaut. Pour en fixer un en particulier, définissez `SE_DAB_DEFAULT_VISION_MODEL` dans `/opt/stabledge/.env` sur l'identifiant de ce modèle, puis exécutez `sudo sh -c 'cd /opt/stabledge && docker compose up -d dab'`. N'indiquez qu'un modèle qui prend en charge les images : si vous indiquez un modèle texte seul, les images lui seront quand même envoyées.

### Premiers pas des employés

1. Ajoutez un fournisseur de modèles sur le web et choisissez les modèles.
2. Ouvrez **Mises à jour système → Installateurs de bureau**, récupérez et publiez les installateurs des plateformes dont vos employés ont besoin. Sans publication, les employés ne peuvent pas les télécharger.
   - Si vous voyez « Impossible de joindre la source de téléchargement » ou si le téléchargement est très lent, choisissez « Miroir officiel pour la Chine » dans la fenêtre, puis cliquez sur « Obtenir ».
3. Ajoutez des membres et envoyez-leur l'adresse et le mode de connexion.
4. Les employés se connectent au web, téléchargent l'application de bureau et se connectent avec le code de liaison affiché sur le web.

## Configuration requise pour l'auto-hébergement

| | Minimum | Recommandé (environ 20 personnes) |
|---|---|---|
| CPU | 4 cœurs | 4 cœurs |
| Mémoire | 8 GB | 16 GB |
| Disque | 100 GB | 200 GB SSD |

Ce sont des estimations. Nous n'avons pas testé la charge de 20 personnes travaillant en même temps.

- **Serveur** : Linux x86_64, Docker Engine 24 ou plus récent, Docker Compose 2.18 ou plus récent, et accès root. Les ports 80 et 443 doivent être libres.
- **Testé sur** : Ubuntu 24.04.
- **Ordinateurs des employés** : Windows (x64), macOS (Apple silicon, Intel), Linux (x64, deb, rpm).

## Limites de l'auto-hébergement

- L'installation nécessite une connexion Internet. L'installation hors ligne n'est pas encore prise en charge.
- Chaque déploiement prend en charge jusqu'à 50 membres activés.
- Il n'y a pas de sauvegardes planifiées. Veuillez configurer les vôtres.
- La base de connaissances ne se cherche que par mots-clés, pas encore par le sens. La « Base de connaissances cloud » de l'application de bureau n'a pas de champ de recherche ; les fichiers envoyés se retrouvent par les dossiers, ou vous demandez à l'Agent de chercher par nom de fichier ; sur le web, vous les trouvez en cherchant leur texte.
- L'application de bureau ne prend pas encore en charge la saisie vocale.
- Les membres ne peuvent pas encore être importés depuis Feishu, DingTalk, WeCom ou d'autres annuaires. À l'étape 3 de la configuration initiale, cliquez sur « Importer plus tard ».
- StablEdge Model Plan est le service de modèles que nous proposons : toute l'entreprise peut l'utiliser, comme un autre fournisseur de modèles que vous connectez. Il n'est pas encore ouvert dans cette version, aucune entrée n'est visible sur le web pour le moment, et cela ne vous empêche pas de connecter d'autres fournisseurs de modèles dès maintenant.
- Les certificats publics automatiques pour de vrais noms de domaine et les mises à niveau téléchargées depuis une adresse publique n'ont pas encore été testés.
- Si l'ordinateur d'origine n'a jamais été mis à niveau vers cette version, les tâches confiées à des collègues dans l'ancienne version ne reviennent pas dans « Confiées par moi » après une connexion sur un nouvel ordinateur ; elles s'affichent seulement comme des tâches ordinaires, et l'historique de l'attribution et le motif du renvoi ne sont pas rétablis non plus.

## Où sont stockées et envoyées les données auto-hébergées

- Les conversations sont envoyées aux fournisseurs de modèles que vous configurez.
- Les enregistrements des conversations des membres (messages, raisonnement du modèle, appels d'outils et résultats, miniatures d'images) sont stockés sur votre propre serveur. Ils n'expirent pas automatiquement pour le moment, l'enregistrement ne peut pas être désactivé, et le contenu n'est pas chiffré séparément.
- Les administrateurs ne voient pas par défaut les titres et le contenu des conversations dans la console ; le Responsable de l’organisation doit activer l'accès. Une fois activé, chaque consultation du contenu est enregistrée. Lorsque la détection par mots-clés est activée, les administrateurs voient toujours les mots détectés.
- Le contenu que les employés transfèrent à des collègues peut être consulté par le Responsable de l’organisation, le Responsable du département de l'intéressé et les personnes autorisées par le Responsable de l’organisation, sans tenir compte de l'interrupteur ci-dessus, et chaque consultation est enregistrée.
- Quand un employé fait manipuler des systèmes externes par l'Agent, le texte intégral de la conversation est par défaut aussi enregistré dans une copie chiffrée distincte. Le Responsable de l’organisation et les personnes qu'il a autorisées peuvent le consulter sans tenir compte de l'interrupteur ci-dessus, et chaque consultation est enregistrée.
- Il n'est actuellement pas possible de supprimer les enregistrements de conversation d'un membre en particulier.
- La passerelle de modèles conserve une partie des entrées et des réponses du modèle dans la base de données et les journaux de votre serveur. Cette partie dans la base de données n'est actuellement pas supprimée automatiquement. Restreignez l'accès à la base de données, aux journaux et aux sauvegardes.
- L'application de bureau de chaque ordinateur réussit à envoyer à StablEdge une statistique d'utilisation anonyme au plus une fois par jour. Elle ne contient ni comptes, ni conversations, ni fichiers, et ne peut pas être désactivée. Le serveur n'envoie pas ces statistiques. Pour savoir ce qui est envoyé, consultez [Statistiques d'utilisation anonymes](https://www.stabledge.com/en/docs/self-hosted/statistics/).
- Par défaut, le serveur vérifie automatiquement les nouvelles versions une fois par jour. Il lit uniquement deux listes de versions signées, une pour la suite serveur et une pour les programmes d'installation de bureau, et il ne télécharge ni n'installe rien automatiquement. Il accède d'abord à GitHub et se rabat sur `images.stabledge.cn` s'il ne parvient pas à y lire une liste. Les requêtes ne contiennent ni comptes, ni conversations, ni détails du déploiement, mais la partie distante peut voir l'adresse IP publique de ce serveur.
- Pour désactiver les vérifications automatiques, définissez `SE_UPDATE_CHECK` sur `false` dans `/opt/stabledge/.env`, puis exécutez `sudo sh -c 'cd /opt/stabledge && docker compose up -d updater'` pour recréer le conteneur updater ; la modification ne prendra effet qu'ensuite. Une fois les vérifications désactivées, vous ne pouvez plus non plus vérifier manuellement les mises à jour du serveur dans la console d'administration.

## Code

Ce dépôt contient actuellement des instructions d'installation et des mentions de licence. Les dépôts de code source ne sont pas encore publics. Les images d'installation contiennent le code source du backend. L'utilisation de ce code source est soumise à la [synthèse de licence](../LICENSE-SUMMARY.txt).

## Licence

StablEdge Édition Team utilise la licence source-available StablEdge. Elle est gratuite si vous remplissez les deux conditions suivantes :

- Pas plus de 50 comptes actifs, c'est-à-dire des comptes qui se sont connectés ou ont utilisé un modèle au cours des 30 derniers jours.
- Un chiffre d'affaires annuel ne dépassant pas 2 millions de dollars américains (USD).

Elle est réservée à l'usage interne de votre propre entreprise. Chaque entreprise ne peut exploiter gratuitement qu'un seul environnement de production, et un environnement de test en plus.

Les conditions complètes seront publiées ultérieurement. D'ici là, la [synthèse de licence](../LICENSE-SUMMARY.txt) s'applique.

Les composants tiers et leurs licences sont répertoriés dans [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) et [THIRD_PARTY_LICENSES](../THIRD_PARTY_LICENSES/).

## Nous contacter

- **S'inscrire ou poser des questions** : envoyez un e-mail à [support@stabledge.com](mailto:support@stabledge.com).
- **Problèmes d'auto-hébergement** : exécutez `sudo stabledge status` sur le serveur, puis envoyez la sortie et l'heure du problème à la même adresse. **N'envoyez pas de fichier `.env` ni de fichier de clé.**

---

© 2026 杭州外脑知能科技有限公司
