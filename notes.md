# Notes quotidiennes

## 2026-09-22

Premier jour du journal ! L'idée : une courte note par jour pour garder le rythme — un concept appris, une astuce, un rappel. Petit pas quotidien, grosse discipline sur la durée.

## 2026-09-23

Ne mets jamais un token de session ou un secret dans une URL : il finit dans l'historique du navigateur, les logs du serveur et parfois les en-têtes Referer. Envoie-le plutôt dans le corps de la réponse (JSON) et stocke-le en cookie HttpOnly/Secure — c'est une faute qu'on retrouve encore sur de gros sites.

## 2026-09-24

Avant chaque git add ., prends le réflexe de faire un git status. Ça évite de commiter par accident un .env, un fichier de build ou une clé égarée — deux secondes qui épargnent bien des git reset et des secrets à révoquer.

## 2026-09-25

Si ton API Node lit process.env.DATABASE_URL mais crash sur « undefined », vérifie que dotenv est chargé AVANT tout le reste : import 'dotenv/config' doit être la première ligne du point d'entrée (main.ts) — et aussi des scripts comme seed.ts, sinon ils ignorent le .env. Attention aussi : dotenv n'écrase jamais les variables déjà exportées dans le shell — une vieille valeur exportée par erreur te fait déboguer un fantôme.

## 2026-09-26

Sur ESP32, si ton programme redémarre en boucle dès que tu actives le WiFi ou un moteur, c'est presque toujours le brownout : l'USB du PC ne fournit pas assez de courant. Un condensateur de 470 µF soudé au plus près des broches 5V/GND, ou une vraie alim 5V/2A, règle le problème neuf fois sur dix.

## 2026-09-27

Sur ESP32, évite les delay() dans la loop() : chaque pause bloque tout le reste (capteurs, affichage, WiFi). Préfère un timer avec millis() : compare l'heure actuelle au dernier déclenchement et agis quand l'intervalle est écoulé. Le code reste réactif et tu peux gérer plusieurs tâches « en parallèle » sans RTOS.

## 2026-09-29

En production, sauvegarde ta base de données dès le premier jour, pas « quand le site marchera ». Un pg_dump chaque nuit en cron + une copie hors du serveur, c'est dix minutes à mettre en place — et ça sauve le projet le jour où un disque rend l'âme ou une migration tourne mal.

## 2026-09-30

Si ton app utilise Firebase, ne laisse jamais les règles par défaut en prod : « allow read, write: if true; » transforme ta base en base publique, et les bots la scannent en permanence. Écris des règles qui vérifient request.auth (et les champs exacts), puis teste-les avec le simulateur de règles avant de déployer. Une base ouverte, c'est la fuite la plus bête qui existe.

## 2026-10-01

En bug bounty, la recon passe avant l'attaque : cartographier la surface d'attaque (sous-domaines, endpoints, technologies) avec des moyens passifs avant de toucher à quoi que ce soit. La plupart des bons rapports naissent d'une bonne compréhension de l'appli, pas d'un scanner lancé à l'aveugle. Une heure de recon méthodique vaut mieux que trois heures de fuzzing au hasard.

## 2026-10-02

Sur ESP32, passer la puce en deep sleep entre deux mesures au lieu de la laisser tourner en boucle peut diviser la consommation par ~100. Avec esp_sleep_enable_timer_wakeup(), la puce se réveille toute seule à intervalle régulier — parfait pour un capteur sur batterie. Attention : en deep sleep, la RAM est coupée, donc il faut sauvegarder les données importantes en RTC memory ou en flash avant de dormir.

## 2026-10-03

Petit rappel git : préfère des commits petits et atomiques — un changement = un commit, avec un message qui dit ce que le commit change. « Corrige la validation du formulaire » plutôt que « fix stuff ». Un historique propre rend le débogage et le revert d'un bug beaucoup plus faciles.

## 2026-10-04

En bug bounty, note toujours les en-têtes de sécurité HTTP manquants : Content-Security-Policy absent ou trop permissif, pas de X-Frame-Options, HSTS absent. Seuls, ces findings rapportent peu, mais combinés à une XSS ou un clickjacking sur une page sensible, ils transforment un refus en bounty. Vérifie-les pendant la recon passive, ça coûte 30 secondes avec curl -I.

## 2026-10-05

En React, pense toujours à nettoyer ton useEffect : le return du hook sert à couper les intervalles, les abonnements et les requêtes en cours. Sans ça, un composant démonté continue de tourner en tâche de fond et peut appeler l'API en boucle. Un intervalle oublié dans un useEffect, c'est une fuite mémoire garantie. Réflexe simple : à chaque effet qui « ouvre » quelque chose, écris tout de suite le code qui le « ferme ».

## 2026-10-06

Une IDOR, c'est quand une API renvoie les données d'un autre utilisateur juste parce qu'on a changé un ID dans l'URL. En bug bounty, le réflexe à tester en premier : créer deux comptes, puis rejouer chaque requête sensible avec l'ID du second. Une requête authentifiée n'est pas une requête autorisée — ne jamais supposer que le backend vérifie.

## 2026-10-07

Watchdog timer sur ESP32 : si ton code bloque (boucle infinie, Wi-Fi qui ne se connecte jamais), le Task Watchdog redémarre la puce automatiquement. Pense à nourrir le watchdog avec esp_task_wdt_reset() dans les boucles longues, et à configurer son timeout (CONFIG_ESP_TASK_WDT_TIMEOUT_S) selon ton pire cas d'exécution — un plantage silencieux au déploiement coûte bien plus cher qu'un redémarrage propre.

## 2026-10-08

git bisect, c'est le détective de git : tu lui dis qu'un commit est bon et un autre mauvais, et il te fait tester les commits intermédiaires un par un jusqu'à trouver exactement celui qui a introduit le bug. La prochaine fois qu'une régression arrive dans TiketHaiti, essaie « git bisect start » + « git bisect bad HEAD » + « git bisect good <commit> » — ça bat de loin la recherche manuelle.

## 2026-10-09

Sur Arduino, une interruption (attachInterrupt) réagit à un événement matériel sans passer par loop() : parfait pour compter les impulsions d'un capteur ou réveiller le microcontrôleur d'un bouton. Garde le handler court — mets juste à jour une variable volatile, et fais le vrai traitement dans loop(). Un compteur volatil + une interruption propre vaut mieux qu'un polling rapide qui rate des événements.

## 2026-10-10

En Firebase, les règles de sécurité Firestore décident qui lit et écrit quoi — et en mode test ouvert, tout le monde peut tout lire. Pour un projet comme Universite Pro, une règle allow read, write: if request.auth != null && request.auth.uid == userId garantit que chaque étudiant ne touche qu'à ses propres données. Réflexe simple : n'ouvre que le strict nécessaire, et teste tes règles dans la console Firebase avant de déployer.

## 2026-10-11

Un endpoint qui ne répond jamais n'est pas forcément mort : un WAF peut *tarpiter* (ralentir volontairement) les requêtes suspectes pour décourager les scanners. Avant de classer une cible « down », reteste avec des requêtes propres, espacées, et depuis ton navigateur normal. Ça évite de rater une surface qui se défend juste bien.

## 2026-10-12

Les clés d'API n'ont rien à faire dans le dépôt git. Une clé Resend, une clé privée Firebase ou un token GitHub doit vivre dans des variables d'environnement (un .env local, jamais commité) ou dans les secrets du service qui l'utilise.
Avant chaque commit, un réflexe simple : git diff, puis un grep sur les préfixes sensibles (sk_, xoxp-, ghp_) pour repérer ce qui a fuité. Si un secret a déjà fuité, le révoquer et le remplacer, pas juste le retirer du fichier.

## 2026-10-13

Les promesses JavaScript non gérées : un await sans try/catch, ou une promesse sans .catch(), et Node lève un unhandledRejection qui peut planter tout le process.
En dev ça passe inaperçu, en prod ça réveille à 3h du matin.
L'habitude à prendre : toujours try/catch autour des await, et un process.on('unhandledRejection') en filet de sécurité pour logger l'erreur proprement.

## 2026-10-14

Sur ESP32, toutes les GPIO ne sont pas équivalentes au démarrage : les « strapping pins » (GPIO0, 2, 5, 12, 15...) sont lues par la puce au boot pour choisir son mode. GPIO12 par exemple doit rester au niveau bas : si un capteur la tire au haut pendant le reset, la puce peut refuser de démarrer. Réflexe avant de câbler un capteur : vérifier le rôle de la broche au boot, et privilégier des GPIO « sûres » comme 13, 14, 25, 26 ou 27.

## 2026-10-15

En bug bounty, quand un endpoint répond 429 (Too Many Requests), c'est un signal : la cible a un rate limit en place. Le bon réflexe : espacer les requêtes, respecter le header Retry-After, et ne jamais contourner en forçant le rythme. Forcer, c'est risquer un blocage de compte — ou pire, un mini-DoS, ce qui est hors-scope de quasiment tous les programmes.

## 2026-10-16

git reflog, c'est le filet de sécurité de git : même un commit « perdu » après un reset --hard ou un rebase reste visible dans le journal des refs. Un git reflog, puis git checkout ou git reset sur le bon SHA, et le travail « effacé » revient. Réflexe simple : avant de paniquer après une fausse manip, regarde le reflog — git n'oublie presque jamais rien.

## 2026-10-17

Sur l'ESP32, un servo qui tourne et la carte qui redémarre en boucle : c'est souvent le brownout. Le servo tire trop de courant en pointe et la tension s'effondre. La bonne pratique : alimenter les servos avec une alim 5 V séparée, relier les masses (GND) en commun avec l'ESP32, et ajouter un gros condensateur (470–1000 µF) aux bornes de l'alimentation pour lisser les pics. Un seul test à la fois, et les hypothèses restent des hypothèses.

## 2026-10-18

En audit de code, chaque bug que tu trouves mérite sa règle Semgrep maison : le pattern devient un test de régression automatique que tu relances sur tout le codebase et sur tes futurs audits. Commence par les règles simples (mode 'search' sur une API dangereuse), puis passe au taint mode pour suivre le flux des données. Une règle qui détecte le bug hier te fera gagner des heures demain.

## 2026-10-19

Avec Next.js, tout ce qui commence par NEXT_PUBLIC_ finit dans le bundle JavaScript envoyé au navigateur. Ne jamais y mettre une clé Resend, une clé Firebase Admin ou un token privé : tout le monde peut les lire avec les devtools. Les secrets vivent dans des variables serveur (sans préfixe), lues côté API routes ou server components uniquement. Un grep rapide sur « NEXT_PUBLIC_ » avant chaque mise en prod vaut son pesant d'or.

## 2026-10-20

Quand un écran OLED reste noir sur l'ESP32, premier réflexe : un scan I2C. Balayer les adresses de 0x01 à 0x7F et afficher celles qui répondent sur le port série prend une minute, et tranche net entre « mauvais câblage SDA/SCL » et « écran mort ». Astuce : note l'adresse détectée (souvent 0x3C ou 0x3D) au lieu de la deviner dans le code.

## 2026-10-21

Une des premières vérifs en recon bug bounty : les sous-domaines qui pointent vers des services externes abandonnés (S3, Heroku, GitHub Pages...). Si le CNAME DNS existe encore mais que le service est supprimé, n'importe qui peut réclamer le nom et prendre le contrôle du sous-domaine. dnsx + une liste de signatures connues pour scanner, et toujours vérifier à la main avant de rapporter — les faux positifs sont fréquents.

## 2026-10-22

Une entrée GPIO qui n'est branchée à rien ne vaut ni 0 ni 1 : elle flotte et capte les parasites autour d'elle.
Sur ESP32 comme sur Arduino, les boutons-poussoirs se déclarent en INPUT_PULLUP (pas INPUT), et on lit 0 quand le bouton est pressé, 1 quand il est relâché.
Ça évite les lectures fantômes qui rendent un joystick ou un bouton complètement imprévisible au débogage.

## 2026-10-23

Note : piloter un servo (MG90S) depuis un ESP32, le bon câblage. Ne jamais alimenter le servo sur le 3,3 V de la carte : en pointe il tire plusieurs centaines de mA et la carte reboot (brownout). Aliment externe 5 V dédiée, masse commune avec l'ESP32, et signal PWM 50 Hz sur la broche : impulsion 1 ms = 0°, 1,5 ms = 90°, 2 ms = 180°. Avec ledcWrite, la même constante de fréquence partout.

## 2026-10-24

En JavaScript, quand une requête fetch peut devenir inutile (changement de page, nouvelle recherche tapée avant la fin de la précédente), passe un signal AbortController : controller.abort() annule la requête en cours. Ça évite d'afficher une réponse obsolète ou de mettre à jour un composant déjà démonté. Pense à ignorer proprement l'erreur AbortError dans le catch, ce n'est pas un vrai échec.

## 2026-10-25

En React, un useEffect qui lance un fetch sans cleanup peut laisser une requête en cours après le démontage du composant — et en StrictMode, l'effet tourne deux fois en dev. Bonne habitude : utiliser un AbortController et annuler la requête dans le return de l'effet. Ça évite les warnings « state update on unmounted component » et les données d'une vieille requête qui écrasent les nouvelles.

## 2026-10-26

En bug bounty, un IDOR se teste simplement : reprends une requête qui affiche tes propres données, puis change juste l'identifiant dans l'URL ou le corps. Si le serveur te renvoie les données d'un autre utilisateur sans vérifier que c'est bien toi, c'est une faille. Retiens la règle : l'autorisation se vérifie côté serveur, jamais côté client.

## 2026-10-27

Avant de mettre à jour une dépendance, surtout pour un correctif de sécurité, je lis le changelog et je teste en local : une mise à jour peut casser autre chose. Je mets à jour, je lance le projet et je vérifie les fonctions importantes, puis seulement je déploie. Et je garde le fichier de verrouillage (package-lock.json) versionné, pour que tout le monde installe exactement les mêmes versions.

## 2026-10-28

Un bon rapport de vulnérabilité se lit en deux minutes : titre clair, impact concret, puis les étapes exactes pour reproduire le problème.
Ajoute une preuve minimale (requête, capture d'écran) et une piste de correction, sans exagérer la sévérité.
Un rapport propre et vérifiable se fait corriger plus vite qu'un rapport alarmiste.

## 2026-10-29

Sur ESP32/Arduino, ne jamais décider sur une seule lecture analogique : le bruit fait sauter les valeurs d'une mesure à l'autre. Prendre plusieurs lectures d'affilée et garder la moyenne (ou la médiane) avant de comparer à un seuil. Ça stabilise un joystick, un capteur de lumière ou de température, et ça évite les déclenchements fantômes dans la loop().

## 2026-10-30

Sur ESP32/Arduino, éviter delay() dans loop() quand on doit faire plusieurs choses à la fois : delay() bloque tout le programme.
Mieux vaut utiliser millis() : on mémorise le dernier moment d'action et on compare l'écart écoulé, pendant que le reste du code continue de tourner.
Avec des variables unsigned long, la soustraction gère même le retour à zéro de millis() après environ 49 jours, sans cas particulier à ajouter.

## 2026-10-31

Ne stocke jamais un token d'authentification dans localStorage : n'importe quel script injecté (XSS) peut le lire. Préfère un cookie httpOnly + SameSite, que JavaScript ne peut pas toucher. Et côté front, ne te fie jamais à ce qui est caché dans l'interface pour protéger une donnée : la vraie protection se joue côté serveur.

## 2026-11-01

Un secret commité dans Git reste dans l'historique même si on le supprime du fichier ensuite : il faut le révoquer et le régénérer, pas juste l'effacer.
Avant de commiter, vérifier avec git status et git diff ce qui part vraiment, et garder les clés dans un fichier .env listé dans .gitignore.
Une clé exposée publiquement doit être considérée comme compromise, même si personne ne semble l'avoir utilisée.

## 2026-11-02

Sur ESP32, pour garder un réglage après un redémarrage, la bibliothèque Preferences (stockage NVS) est plus simple et plus fiable que l'EEPROM classique : on ouvre un espace de noms, on lit et on écrit des valeurs typées, puis on ferme. Penser à appeler end() après l'écriture, et à ne pas écrire en boucle dans loop() : la mémoire flash s'use à force d'écritures. Pour une valeur qui change souvent, mieux vaut la garder en RAM et ne la sauvegarder qu'au moment utile, par exemple quand l'utilisateur valide un réglage.

## 2026-11-03

Avec Firebase, les règles de sécurité Firestore sont la vraie protection, pas le code côté client : par défaut, tout accès est refusé, et il faut ouvrir explicitement chaque lecture et écriture, par exemple en vérifiant que request.auth.uid correspond à l'utilisateur concerné. Ne jamais laisser allow read, write: if true en production, et tester les règles avec l'émulateur avant de déployer.

## 2026-11-04

En bug bounty, un 403 ne veut pas toujours dire « accès impossible » : avant de conclure, on teste (sur une cible autorisée) les variantes simples — slash final, encodage de caractères, en-têtes comme X-Original-URL — car certaines règles sont appliquées sur l'URL brute et pas sur l'URL normalisée.
Si une variante répond 200, on vérifie que le contenu est bien celui de la page protégée et pas une page d'erreur générique, puis on note la requête exacte qui a fonctionné.
Un 403 contourné sans preuve du contenu protégé, ce n'est pas une vulnérabilité : c'est juste une réponse différente.

## 2026-11-05

Avant de pousser une branche, un git rebase -i HEAD~3 permet de nettoyer l'historique : regrouper les petits commits de correction (squash), reformuler les messages flous et garder une branche lisible. On ne rebase jamais une branche déjà partagée avec d'autres, sinon on réécrit l'historique de tout le monde. Un historique propre, c'est une revue de code plus rapide et un git log qui raconte vraiment ce qui a changé.

## 2026-11-06

Quand un champ de recherche déclenche une requête à chaque frappe, on gaspille des appels et on ralentit l'interface. Un debounce attend que l'utilisateur arrête de taper (par exemple 300 ms) avant de lancer la recherche, avec un simple setTimeout qu'on annule à chaque nouvelle frappe. C'est un petit bout de code, mais il change vraiment la fluidité d'une page comme une recherche de modèles ou d'événements.

## 2026-11-07

En sécurité des IA, l'injection indirecte de prompt arrive quand un modèle lit du contenu non fiable (page web, document, email) et le traite comme une instruction au lieu d'une donnée. Le réflexe : séparer ce que l'utilisateur demande de ce que le contenu externe affirme, et ne jamais laisser une donnée déclencher une action (envoi, suppression, partage) sans validation explicite. Pour tester, on commence par le cas simple — un texte qui demande au modèle d'agir — puis on observe s'il y a un vrai effet, pas juste une réponse modifiée.

## 2026-11-08

Avec Firebase, les règles de sécurité Firestore sont la vraie porte d'entrée de ta base : par défaut tout accès est refusé, et c'est à toi d'ouvrir précisément ce qu'il faut, collection par collection. Une règle trop large comme allow read, write: if true; expose toute la base à n'importe qui. Vérifie toujours tes règles dans l'onglet Rules de la console, et teste avec un compte non admin avant de déployer.

## 2026-11-09

Un bouton branché sur une entrée sans résistance de pull-up reste « flottant » : il lit au hasard HIGH ou LOW selon le bruit ambiant, d'où des déclenchements fantômes. Sur Arduino/ESP32, pinMode(pin, INPUT_PULLUP) active la résistance interne et le bouton tire l'entrée à LOW quand on appuie : il suffit de tester l'état inverse. Simple, sans composant externe, et ça évite bien des bugs bizarres sur les joysticks et les menus.

## 2026-11-10

Avant chaque session de bug bounty, relire la portée du programme : seuls les domaines et applis listés sont autorisés. Tester hors scope, c'est risquer un bannissement et perdre ses récompenses. Un coup d'œil à la page des règles et noter les cibles in-scope avant de commencer évite les mauvaises surprises.

## 2026-11-11

Avec fetch, un code 404 ou 500 ne rejette pas la promesse : il faut toujours vérifier response.ok avant d'appeler response.json(), sinon on traite une page d'erreur comme des données valides. Un simple if (!response.ok) throw new Error(...) suffit à éviter des bugs silencieux et des plantages incompréhensibles côté interface.

## 2026-11-12

En bug bounty, tester le rate limiting d'un login ou d'un OTP, c'est compter les tentatives avant le blocage : un endpoint qui accepte 50 codes d'affilée sans ralentir ni bloquer est un vrai signal. Regarder aussi si le compteur se réinitialise en changeant d'IP, de session ou juste en ajoutant un en-tête, et noter la réponse exacte (200, 429, message d'erreur) pour chaque seuil franchi.

## 2026-11-13

git stash, c'est le tiroir temporaire du travail en cours : un  met de côté les modifications non commitées et remet l'arbre propre, parfait quand il faut changer de branche en urgence ou tester quelque chose sans perdre son brouillon. On retrouve le tout avec , et  montre ce qui attend. Penser à nommer ses stash () : après trois stash anonymes, on ne sait plus lequel contient quoi.

## 2026-11-14

Quand une recherche tape dans une API à chaque touche, on debounce : on attend environ 300 ms après la dernière frappe avant d'envoyer la requête. En React, ça se fait avec un setTimeout nettoyé dans le useEffect (clearTimeout au retour), ce qui évite aussi les appels en double. Résultat : moins de requêtes, une interface plus réactive et un backend moins sollicité.

## 2026-11-15

Sur un ESP32 qui doit rester connecté en Wi-Fi (scanner, capteur, petit serveur), ne pas bloquer le code dans une boucle while qui attend la connexion : si le réseau tombe, tout le programme s'arrête. Mieux : activer la reconnexion automatique avec WiFi.setAutoReconnect(true) et écouter les événements WiFi (WiFi.onEvent) pour savoir quand on est déconnecté ou reconnecté. Le programme continue de tourner, et la connexion revient toute seule quand le réseau est de retour.

## 2026-11-16

Ne jamais mettre une clé API, un mot de passe ou un token directement dans le code, même dans un repo privé : ça finit toujours par fuiter (copie, capture d'écran, repo rendu public un jour). Les mettre dans un fichier .env, ajouté au .gitignore, et les lire via process.env. Et si une clé a déjà été collée quelque part (chat, commit, capture), la révoquer et en générer une nouvelle : la retirer du code ne suffit pas, elle reste dans l'historique.

## 2026-11-17

En bug bounty, tester une XSS réfléchie commence par un paramètre d'URL simple : injecter une chaîne inoffensive dans un champ de recherche et voir si elle est renvoyée sans échappement. Vérifier dans quel contexte elle atterrit (HTML, attribut ou JavaScript) avant de conclure, car l'échappement dépend du contexte. Ne jamais utiliser de payload destructeur ni tester sur les données d'autres utilisateurs : un PoC minimal suffit pour le rapport.

## 2026-11-18

Sur un ESP32 alimenté par batterie, le deep sleep change tout : en veille profonde il consomme quelques microampères au lieu de dizaines de milliampères en marche. On l'utilise avec esp_deep_sleep_start(), après avoir choisi le réveil : timer (esp_sleep_enable_timer_wakeup) ou GPIO (toucher d'un bouton). Attention : au réveil, le programme redémarre depuis setup(), donc les variables en RAM sont perdues — on garde l'état important en RTC memory (RTC_DATA_ATTR) ou en NVS.

## 2026-11-19

Quand un front React appelle une API sur un autre domaine et que le navigateur bloque la requête avec une erreur CORS, ce n'est pas l'API qui refuse : c'est le navigateur qui exige que le serveur autorise l'origine avec l'en-tête Access-Control-Allow-Origin. En dev, on contourne proprement avec le proxy de Vite (server.proxy) plutôt qu'en désactivant la sécurité du navigateur. Et côté serveur, on n'ouvre jamais Access-Control-Allow-Origin: * sur des routes qui utilisent des cookies ou des tokens.

## 2026-11-20

Une action sensible (changement de mot de passe, paiement, suppression) ne doit jamais passer par un simple lien GET : un site malveillant peut déclencher la requête à ton insu pendant que tu es connecté. Protège chaque formulaire avec un token anti-CSRF vérifié côté serveur, et pose tes cookies de session en SameSite=Lax. En test, essaie de rejouer la requête depuis une autre origine : si elle passe, la protection manque.

## 2026-11-21

Tester un upload de fichier en bug bounty : ne pas s'arrêter à l'extension. Essayer les doubles extensions (image.jpg.php), le content-type modifié, et vérifier ce que le serveur renvoie vraiment — le fichier est-il servi, renommé, exécuté ? Toujours avec un fichier inoffensif (texte ou image), jamais de shell : le but est de prouver l'impact, pas de compromettre le serveur.

## 2026-11-22

Un JWT n'est pas un passeport sûr juste parce qu'il est signé : son contenu (payload) est lisible par n'importe qui, il ne faut jamais y mettre de secret. Côté serveur, il faut toujours vérifier la signature et la date d'expiration avant de faire confiance aux rôles ou à l'identité qu'il contient. Un token décodé côté client ne prouve rien — c'est le serveur qui tranche.

## 2026-11-23

Pour piloter un servo comme le MG90S, ce n'est pas la tension qui commande l'angle, c'est la largeur de l'impulsion PWM : environ 500 µs pour 0°, 1500 µs au centre, 2500 µs pour 180°, à répéter à 50 Hz. Sur ESP32, la fonction ledcWriteTone ne suffit pas : il faut régler la fréquence et la résolution du timer (par exemple 50 Hz, 16 bits) puis convertir l'angle en durée d'impulsion, sinon le servo tremble ou reste bloqué. Et surtout, le servo se nourrit d'une alimentation 5 V séparée : le régulateur de la carte ne fournit pas le courant de pointe au démarrage.

## 2026-11-24

Quand un bug apparaît d'un coup dans un projet et qu'on ne sait pas quel commit l'a introduit, git bisect est l'outil qu'il faut : on marque un commit sain (git bisect good) et un commit cassé (git bisect bad), puis Git fait une recherche dichotomique en ne demandant qu'à tester quelques commits. En une dizaine d'étapes, il pointe le coupable exact, sans relire tout l'historique à la main. Penser à lancer git bisect reset à la fin pour revenir sur sa branche.

## 2026-11-25

En React, la prop key sert à identifier chaque élément d'une liste : sans elle, ou avec l'index du tableau comme key, React peut mélanger les états quand la liste change (tri, suppression, ajout). Mieux vaut utiliser un identifiant stable, comme un id unique. Une key bien choisie évite des bugs bizarres où un champ affiche la valeur d'un autre élément.

## 2026-11-27

SSRF : quand une appli récupère une URL que tu lui fournis (avatar, aperçu de lien, webhook), elle peut être trompée pour appeler ses propres services internes (169.254.169.254 pour les métadonnées cloud, localhost, intranet). En bug bounty, teste avec une URL vers ton propre serveur pour confirmer que la requête sort bien du serveur, puis essaie les plages privées. Règle d'or : ne jamais cibler un service interne réel, une simple preuve de connexion suffit, et signale-le vite — une SSRF peut mener à une fuite de clés cloud.

## 2026-11-28

git stash, c'est le tiroir temporaire de git : quand tu dois changer de branche en urgence sans committer un travail à moitié fini, git stash le met de côté proprement, et git stash pop le remet en place après. Pense à git stash list pour voir ce qui dort dans le tiroir, et évite d'y laisser des choses pendant des semaines — un stash oublié, c'est du travail perdu. Pour garder le contexte, ajoute un message : git stash push -m "WIP formulaire login".

## 2026-11-29

Une Content Security Policy (CSP) bien réglée bloque la plupart des XSS : l'en-tête Content-Security-Policy dit au navigateur d'où charger scripts, styles et images, et interdit le reste. En audit, on vérifie si la politique autorise 'unsafe-inline' ou des sources trop larges comme * : si oui, un payload injecté peut s'exécuter. Côté dev, commencer strict avec default-src 'self', puis n'ouvrir que ce qui est vraiment nécessaire.

## 2026-11-30

Injection SQL : ne jamais concaténer une entrée utilisateur dans une requête. Une valeur comme ' OR '1'='1 peut contourner un login ou vider une table. La parade est simple : requêtes paramétrées (placeholders) partout, côté serveur, et principe du moindre privilège pour le compte base de données — un compte qui ne fait que lire ne peut pas supprimer.

## 2026-12-01

Sur l'ESP32, le watchdog est un garde-fou : si ton code se bloque plus de quelques secondes (boucle infinie, Wi-Fi qui attend indéfiniment), il redémarre la carte tout seul. En développement, il peut te surprendre avec des reboots « Task watchdog got triggered » — souvent c'est un delay() trop long ou une tâche qui ne rend jamais la main. La bonne habitude : découper le travail en petites étapes et laisser respirer la boucle principale.

## 2026-12-02

git cherry-pick permet de récupérer un seul commit d'une autre branche sans tout fusionner : pratique pour rapatrier un correctif urgent sur main ou une branche de release. La commande : git cherry-pick <hash-du-commit>. Si un conflit apparaît, on le résout comme un merge classique, puis git cherry-pick --continue ; en cas d'erreur, git cherry-pick --abort annule tout proprement. À utiliser avec parcimonie : trop de cherry-picks créent des doublons dans l'historique, un rebase ou un merge reste plus propre quand on veut toute une série de commits.

## 2026-12-03

Sur ESP32, surveiller la tension de sa batterie se fait avec un pont diviseur : la broche ADC ne tolère que 3,3 V max, donc on ramène la tension batterie (7,4 V, 5 V…) dans cette plage avec deux résistances, et on active l’atténuation 11 dB (analogSetAttenuation(ADC_11db)) pour mesurer jusqu’à ~3,3 V. Penser à étalonner la mesure une fois avec un multimètre, car l’ADC de l’ESP32 n’est pas parfaitement linéaire aux extrémités.

## 2026-12-04

Besoin de travailler sur deux branches en même temps sans faire de stash ? git worktree ajoute un second dossier lié au même dépôt : git worktree add ../mon-projet-hotfix hotfix. Chaque dossier a sa propre branche et son propre état, sans toucher au travail en cours. Pour nettoyer ensuite : git worktree remove ../mon-projet-hotfix, puis git worktree prune pour effacer les références orphelines.

## 2026-12-05

En JavaScript, une fonction async qui plante sans try/catch laisse une promesse rejetée silencieuse : l'erreur n'apparaît qu'en console et le code après l'appel continue comme si de rien n'était. Entourer l'await d'un try/catch (ou ajouter .catch() à l'appel) permet d'afficher un message clair à l'utilisateur et de ne pas laisser l'app dans un état incohérent. Règle simple : chaque await qui touche le réseau ou une donnée externe mérite son try/catch.

## 2026-12-06

Perdu un commit après un reset --hard ou une mauvaise manip ? git reflog liste tous les mouvements de HEAD, même ceux qui ne sont plus dans l'historique. On retrouve le SHA du commit perdu, puis git checkout <sha> ou git reset --hard <sha> pour le récupérer. Avant de paniquer : tant qu'aucun nettoyage agressif n'a eu lieu, le commit est souvent encore là.

## 2026-12-07

Les en-têtes de sécurité HTTP : en bug bounty comme en dev web, un site sans Strict-Transport-Security, X-Content-Type-Options: nosniff ou X-Frame-Options laisse passer des attaques simples (clickjacking, MIME sniffing, downgrade HTTPS). On les vérifie en une commande : curl -I https://site.com. Côté dev, les ajouter prend cinq minutes dans la config du serveur ou un middleware, et ça ferme toute une classe de failles.

## 2026-12-08

Aujourd'hui : l'injection SQL reste l'une des failles les plus courantes — concaténer une entrée utilisateur dans une requête, c'est laisser l'attaquant réécrire la requête. La parade est simple : requêtes paramétrées (placeholders) partout, jamais de concaténation, et un compte base de données avec le minimum de droits. En bug bounty, un champ de recherche ou de login qui renvoie une erreur SQL est souvent le premier indice.

## 2026-12-09

Ne jamais commiter de secrets dans git : une clé API ou un mot de passe poussé sur GitHub reste dans l'historique même si on supprime le fichier après. La règle : mettre les secrets dans un fichier .env, ignoré par .gitignore, et ne commiter qu'un .env.example avec des valeurs fictives. Si un secret a fuité, le supprimer du code ne suffit pas, il faut le révoquer et en générer un nouveau.

## 2026-12-10

En bug bounty, avant de tester une API à l'aveugle, cherche sa documentation : /swagger.json, /openapi.json, /api/docs ou /graphql exposent souvent la liste complète des endpoints, leurs paramètres et les rôles attendus. Une route documentée mais oubliée dans les contrôles d'accès, c'est parfois une IDOR ou un accès admin qui t'attend — alors passe la doc au peigne fin avant de fuzzer.

## 2026-12-11

Aujourd'hui : l'IDOR, un classique du bug bounty. Quand une URL contient un identifiant (ex. /user/123/profile), essaie de changer le numéro : si tu accèdes aux données d'un autre compte sans être bloqué, c'est une faille. Toujours tester avec deux comptes, et ne jamais modifier ni supprimer les données d'autrui — la preuve, c'est la lecture, pas la casse.

## 2026-12-12

Sur un PCA9685, les servos doivent être alimentés par une source 5 V capable de fournir assez de courant, pas par le régulateur de la carte ESP32.
Garder une masse commune entre l'alimentation des servos, le PCA9685 et l'ESP32, sinon les signaux PWM deviennent instables.
Si les servos tremblent ou si la carte redémarre, mesurer la tension pendant le mouvement : une chute de tension explique souvent le problème.

## 2026-12-13

Supabase : activer Row Level Security sur chaque table dès sa création, sinon n'importe qui avec la clé anon peut lire les données. Une policy doit dire précisément qui peut lire ou écrire, par exemple seulement l'utilisateur connecté pour ses propres lignes. Tester ensuite avec un compte normal, pas avec la clé service_role qui contourne toutes les règles.

## 2026-12-14

En React Native, pour une longue liste, mieux vaut FlatList qu'un simple map dans une ScrollView : FlatList ne rend que les éléments visibles à l'écran, donc ça reste fluide même avec beaucoup de données. Penser aussi à un keyExtractor stable basé sur l'id de chaque élément, pas sur l'index, pour éviter les re-rendus bizarres quand la liste change.

## 2026-12-15

Avant d'envoyer une photo depuis un téléphone, la redimensionner et la compresser côté client change tout : upload plus rapide, moins de données mobiles consommées et stockage moins cher.
Garder une largeur maximale raisonnable, par exemple 1080 px, suffit pour un fil d'actualité.
L'utilisateur voit la même image, mais le serveur reçoit un fichier bien plus léger.

## 2026-12-16

En JavaScript, le spread {...objet} ne copie que le premier niveau : les objets imbriqués restent partagés avec l'original.
Modifier une propriété imbriquée sur la copie peut donc changer aussi l'original, un piège classique dans l'état React.
Pour une vraie copie profonde d'un objet simple, structuredClone(objet) évite ce partage silencieux.

## 2026-12-17

Quand un module I2C ne répond pas, je lance d'abord un scanner I2C pour lister les adresses détectées sur le bus.
Si rien n'apparaît, le souci vient souvent du câblage SDA/SCL, de l'alimentation ou des résistances de pull-up, pas du code.
Ça évite de déboguer une bibliothèque alors que le matériel n'est même pas vu par la carte.

## 2026-12-19

SSRF : quand une appli récupère une URL fournie par l'utilisateur côté serveur, tester si elle accepte des adresses internes (localhost, IP privées) au lieu de se limiter aux domaines attendus.
Côté défense, une liste blanche de domaines et le blocage des IP privées après résolution DNS évitent que le serveur devienne un relais vers le réseau interne.

## 2026-12-20

Sur ESP32 ou Arduino, un bouton mécanique rebondit pendant quelques millisecondes : sans debounce, un seul appui peut être compté plusieurs fois. La solution simple : ignorer les changements pendant 30 à 50 ms après la première détection, avec millis() plutôt qu'un delay() bloquant. Ça évite les doubles déclenchements dans les menus et les compteurs.

## 2026-12-21

En React, tout ce qui peut se calculer à partir des props ou d'un autre state n'a pas besoin d'un state séparé.
Par exemple, un total ou une liste filtrée se recalcule pendant le rendu, au lieu d'être synchronisé avec un useEffect.
Moins de states, c'est moins de risques de valeurs incohérentes à l'écran.

## 2026-12-22

Accessibilité web : un élément cliquable devrait être un vrai bouton ou un vrai lien, pas une div avec un onClick. Le bouton est focusable au clavier, réagit à Entrée et Espace, et les lecteurs d'écran l'annoncent correctement. C'est plus simple que de réimplémenter tout ça à la main sur une div.

## 2026-12-23

Quand un module externe se comporte bizarrement avec un ESP32, je vérifie d'abord la masse commune : sans GND partagé, les signaux n'ont pas de référence et les lectures deviennent incohérentes.
C'est un contrôle de deux minutes qui évite de chercher un bug dans le code alors que le problème est dans le câblage.

## 2026-12-24

Cache navigateur : les fichiers buildés par Vite ont un hash dans leur nom, donc on peut les servir avec Cache-Control: immutable et un max-age long, le navigateur ne les retélécharge pas à chaque visite.
À l'inverse, index.html doit rester en no-cache, sinon les utilisateurs gardent une vieille version qui pointe vers des fichiers qui n'existent plus.
C'est un petit réglage côté serveur ou CDN qui rend les visites suivantes beaucoup plus rapides.

## 2026-12-25

En bug bounty, la page « mot de passe oublié » peut révéler quels emails ont un compte : si le message change selon que l'adresse existe ou non, c'est de l'énumération de comptes. Le bon comportement, c'est toujours la même réponse neutre, du type « si un compte existe, un email vient d'être envoyé ». Pense aussi à vérifier le temps de réponse, parfois il trahit la même info que le message.

## 2026-12-26

Astuce git : quand un bug apparaît sans qu'on sache d'où il vient, git bisect fait une recherche binaire dans l'historique.
On marque un commit bon et un commit mauvais, git propose celui du milieu à chaque étape, et on arrive vite au commit coupable.
Beaucoup plus rapide que relire les diffs un par un, surtout quand le projet a grandi.

## 2026-12-27

Petit réflexe avec fetch : toujours prévoir un timeout avec AbortController, sinon une requête bloquée peut laisser l'interface en chargement pour toujours. On crée le contrôleur, on passe son signal à fetch, et on appelle abort() après quelques secondes si rien ne répond. Penser aussi à annuler la requête quand le composant se démonte : ça évite de mettre à jour un écran déjà fermé.

## 2026-12-28

Petit réflexe avant de corriger un bug : le reproduire d'abord avec le cas le plus simple possible, puis noter les étapes exactes.
Une fois le correctif en place, refaire le même test pour vérifier qu'il a bien disparu.
Ça évite de corriger au hasard et ça donne une preuve claire si le bug revient plus tard.

## 2026-12-29

Sur ESP32, une interruption doit rester très courte : je mets juste un drapeau volatile à true dans l'ISR, puis je traite l'événement dans loop().
Éviter Serial.println() et delay() dans l'interruption, sinon on risque des blocages difficiles à comprendre.
C'est simple, mais ça rend le code beaucoup plus stable quand un bouton ou un capteur déclenche souvent.

## 2026-12-30

Petit rappel XSS : quand j'affiche du texte venu d'un utilisateur, je dois l'insérer comme texte, pas comme HTML.
En JavaScript, textContent est plus sûr que innerHTML pour ça, et en React, afficher {valeur} échappe déjà le contenu.
Le danger revient surtout avec dangerouslySetInnerHTML, à éviter sauf si le HTML a été nettoyé avant.

## 2026-12-31

Avec Firebase, cacher un bouton dans l'interface ne protège rien : n'importe qui peut appeler l'API directement.
La vraie protection, ce sont les règles de sécurité Firestore, qui vérifient qui écrit quoi côté serveur.
Bon réflexe : tester ses règles avec l'émulateur avant de déployer, en essayant les cas qui doivent être refusés.

## 2027-01-01

Petit rappel du jour : dans un projet Vite ou React, toute variable qui commence par VITE_ finit dans le code envoyé au navigateur, donc elle est publique. Les clés secrètes doivent rester côté serveur, jamais dans le front. Avant de publier, je vérifie ce que contient le build, pas seulement le code source.

## 2027-01-02

Sur un formulaire de connexion, limiter les tentatives par compte et par adresse IP évite les attaques par force brute. Un délai progressif après quelques échecs vaut mieux qu'un blocage définitif, qui peut servir à verrouiller le compte de quelqu'un d'autre. Et le message d'erreur doit rester générique : ne jamais dire si c'est l'email ou le mot de passe qui est faux.
