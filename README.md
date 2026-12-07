# Plateau — version de test

Plateau (nom provisoire) est un logiciel de **production audiovisuelle** pour Windows et Mac : écriture, dépouillement,
découpage, storyboard, plans de feu (2D et 3D), plan de travail, feuilles de service, tournage et post-production.

**Tout reste sur ton ordinateur, chiffré.** Aucun compte n'est nécessaire et rien n'est envoyé sur internet, sauf si tu
choisis de partager un projet avec un autre appareil.

## Télécharger

Va dans **[Releases](../../releases/latest)** et télécharge :

- **Windows** : `Plateau_0.6.18_x64-setup.exe` (environ 6 Mo) ;
- **Mac** : `Plateau_0.6.14_universal.dmg`, sur la page de la **[version 0.6.14](../../releases/tag/v0.6.14)** (Mac Apple
  Silicon et Intel, macOS 11 ou plus récent). Les versions 0.6.15 à 0.6.18 pour Mac arrivent plus tard.

## Installer sur Windows

1. Ouvre le fichier téléchargé.
2. Windows affiche sans doute **« Windows a protégé votre ordinateur »** : le logiciel n'a pas encore de certificat de
   signature payant. Clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. Suis l'installation (pas besoin d'être administrateur). Plateau s'ouvre ensuite depuis le menu Démarrer.

Configuration : Windows 10 ou 11, 64 bits. Si Microsoft Edge WebView2 manque (rare), l'installateur le télécharge.

**Vérifier le fichier (facultatif)** : dans PowerShell, `Get-FileHash .\Plateau_0.6.18_x64-setup.exe` doit afficher
`2513B1AE3D954D1C0C937DD1630E85DDE60DBC0651B57E67C9B46D775FA709CF`.

### Installer sur Mac

1. Ouvre le fichier `.dmg`, puis glisse **Plateau** dans le dossier **Applications**.
2. **Première ouverture** : cette version de test n'est pas encore signée par Apple, le Mac affiche « Plateau ne peut
   pas être ouvert car le développeur ne peut pas être vérifié ». Deux façons de l'ouvrir quand même :
   - dans **Applications**, fais un **clic droit** (ou Ctrl + clic) sur Plateau › **Ouvrir**, puis **Ouvrir** dans la
     fenêtre qui s'affiche ;
   - ou ouvre Plateau une fois, ferme le message, puis va dans **Réglages Système › Confidentialité et sécurité** : en
     bas, à côté de « Plateau a été bloqué », clique **Ouvrir quand même** et confirme avec ton mot de passe.

   Ensuite, Plateau s'ouvre normalement par un double clic.
3. Au premier lancement, le Mac peut demander l'accès au **Trousseau** : Plateau y range la clé qui chiffre tes projets
   sur cet ordinateur. Saisis le mot de passe de ta session et choisis **Toujours autoriser**.

Les mises à jour s'installent ensuite depuis Plateau, comme sous Windows. La version Mac est toute neuve : tes retours
sont encore plus précieux.

**Vérifier le fichier (facultatif)** : dans le Terminal, `shasum -a 256 Plateau_0.6.14_universal.dmg` doit afficher
`db9ae461b81453d7d922738aa595d0103c51d46b3334e1b2a1da96f2cefd044c`.

## Pour commencer

Au premier lancement, ouvre le **projet d'exemple** (« Les Heures Bleues ») : il montre tous les modules déjà remplis.

## C'est une version de test

- Il peut rester des bugs : pour un vrai projet, fais régulièrement **Fichier › Exporter ou sauvegarder le projet**.
- Tes retours sont précieux : ce qui est pratique, ce qui ne l'est pas, ce qui manque, ce qui plante (avec une
  capture si possible). Envoie-les à la personne qui t'a donné ce lien, ou ouvre une **Issue** sur cette page (compte
  GitHub nécessaire).

## Licence

Plateau est en version de test. Tu peux l'utiliser gratuitement pour l'essayer, sur tes propres appareils et avec tes
propres projets, et nous dire ce qui marche ou non : les retours sont les bienvenus. Il est interdit de le revendre ou
de le redistribuer. Le logiciel est fourni tel quel, sans garantie ; tes projets restent à toi, tu peux les exporter à
tout moment. Conditions complètes : [LICENSE-TEST.md](LICENSE-TEST.md).

## Désinstaller

Windows : Paramètres Windows › Applications › Plateau › Désinstaller. Tes projets restent dans
`%APPDATA%\fr.plateau.studio` tant que tu ne supprimes pas ce dossier.
Mac : glisse Plateau de Applications vers la Corbeille ; tes projets restent dans
`~/Library/Application Support/fr.plateau.studio`.
