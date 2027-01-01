# Blue Trace : politique de confidentialité

Dernière mise à jour : 1er janvier 2027 (version 2.1).

Blue Trace est une application Windows qui analyse les écrans bleus sur votre PC. Elle est éditée par VDI.

## Données collectées

Aucune. Blue Trace ne crée pas de compte, n'affiche pas de publicité, ne mesure pas l'utilisation et n'envoie aucune donnée à l'éditeur ni à un tiers.

## Données lues sur votre PC

Pour établir un diagnostic, Blue Trace lit, uniquement sur votre PC :

- les rapports de crash de Windows (fichiers `.dmp` des dossiers `Minidump` et `LiveKernelReports`, et `MEMORY.DMP`) ou les fichiers `.dmp` que vous ouvrez vous-même ;
- des journaux et réglages de Windows : installations de pilotes, mises à jour, erreurs disque et matérielles, arrêts inattendus, réglage d'enregistrement des dumps, date du BIOS, fabricant et modèle du PC ;
- la liste des pilotes actifs et les informations de version des pilotes installés ;
- la taille du disque système encore libre et la présence d'un fichier d'échange.

Ces informations restent sur votre PC et ne sont jamais envoyées. Blue Trace ne demande jamais les droits d'administrateur. Quand Windows protège un rapport de crash, c'est vous qui en faites une copie si vous le souhaitez ; Blue Trace lit cette copie sans la modifier ni la supprimer.

## Données conservées sur votre PC

Pour comparer vos écrans bleus dans le temps, Blue Trace garde le résultat de ses analyses (100 au maximum) dans le dossier de données local de l'application, ainsi que les actions que vous avez cochées. Il ne garde pas de copie des rapports de crash. Vous pouvez effacer les analyses à tout moment dans « État du PC » ; la désinstallation de l'application supprime le reste.

Un rapport n'est enregistré ou copié ailleurs que si vous le demandez. Il ne contient ni le nom du PC ni celui de votre session.

## Connexions réseau

Blue Trace n'envoie aucune requête de lui-même. Si vous avez installé WinDbg de Microsoft, ce débogueur télécharge des fichiers de symboles publics depuis le serveur de Microsoft (`msdl.microsoft.com`) pour analyser le crash ; aucun contenu de vos rapports n'est envoyé. Ces symboles sont gardés en cache dans le dossier de données local de l'application. Les liens affichés dans un rapport (documentation, site d'un fabricant, recherche d'un pilote) ne s'ouvrent dans votre navigateur que si vous cliquez dessus.

## Driver Verifier

Blue Trace lit dans les réglages de Windows si l'outil Driver Verifier est actif, pour vous le signaler. Il ne l'active pas et ne le désactive pas.

## Contact

Pour toute question sur cette politique : valentin@dauz.work
