# Blue Trace : politique de confidentialité

Dernière mise à jour : 6 décembre 2026.

Blue Trace est une application Windows qui analyse les écrans bleus sur votre PC. Elle est éditée par VDI.

## Données collectées

Aucune. Blue Trace ne crée pas de compte, n'affiche pas de publicité, ne mesure pas l'utilisation et n'envoie aucune donnée à l'éditeur ni à un tiers.

## Données lues sur votre PC

Pour établir un diagnostic, Blue Trace lit, uniquement sur votre PC :

- les rapports de crash de Windows (fichiers `.dmp` des dossiers `Minidump` et `LiveKernelReports`, et `MEMORY.DMP`) ou les fichiers `.dmp` que vous ouvrez vous-même ;
- des journaux et réglages de Windows : installations de pilotes, mises à jour, erreurs disque et matérielles, arrêts inattendus, réglage d'enregistrement des dumps, date du BIOS, fabricant et modèle du PC ;
- les informations de version des pilotes installés.

Ces informations restent sur votre PC. Elles ne sont ni envoyées ni conservées par Blue Trace après la fermeture de l'application. Quand Windows protège les rapports de crash, Blue Trace vous demande l'autorisation administrateur pour en faire une copie dans un dossier temporaire ; ces copies sont supprimées à la fermeture.

## Connexions réseau

Blue Trace n'envoie aucune requête de lui-même. Si vous avez installé WinDbg de Microsoft, ce débogueur télécharge des fichiers de symboles publics depuis le serveur de Microsoft (`msdl.microsoft.com`) pour analyser le crash ; aucun contenu de vos rapports n'est envoyé. Ces symboles sont gardés en cache dans le dossier de données local de l'application. Les liens affichés dans un rapport (documentation, site d'un fabricant, recherche d'un pilote) ne s'ouvrent dans votre navigateur que si vous cliquez dessus.

## Driver Verifier

Si vous le demandez, Blue Trace active l'outil Driver Verifier de Windows sur les pilotes que vous choisissez, puis le désactive à votre demande. Ce réglage reste sur votre PC.

## Contact

Pour toute question sur cette politique : valentin@dauz.work
