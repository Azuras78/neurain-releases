<div align="center">

# Neurain

**Penser, planifier, lier — trois espaces dans une seule app de bureau.**

Tout reste sur votre machine, dans une base chiffrée.

macOS · Windows · Linux — français, anglais, allemand, espagnol.

### [⬇︎ Télécharger la dernière version](https://github.com/Azuras78/neurain-releases/releases/latest)

</div>

---

## Télécharger

Ces liens pointent toujours vers la **dernière version** : ils ne changent pas
d'une sortie à l'autre.

| Système | |
|---|---|
| **macOS** — Intel et Apple Silicon | [Neurain.dmg](https://github.com/Azuras78/neurain-releases/releases/latest/download/Neurain-macOS.dmg) |
| **Windows** — 64 bits | [Neurain-setup.exe](https://github.com/Azuras78/neurain-releases/releases/latest/download/Neurain-Windows-x64-setup.exe) |
| **Linux** — universel | [Neurain.AppImage](https://github.com/Azuras78/neurain-releases/releases/latest/download/Neurain-Linux-x86_64.AppImage) |
| **Linux** — Debian, Ubuntu | [Neurain.deb](https://github.com/Azuras78/neurain-releases/releases/latest/download/Neurain-Linux-amd64.deb) |
| **Linux** — Fedora, RHEL | [Neurain.rpm](https://github.com/Azuras78/neurain-releases/releases/latest/download/Neurain-Linux-x86_64.rpm) |

Toutes les versions, avec leurs notes : [page des releases](https://github.com/Azuras78/neurain-releases/releases).

## Premier lancement

Neurain est une application indépendante : elle n'est ni notariée par Apple, ni
signée par un certificat Windows. Ces deux signatures sont payantes et annuelles.
Votre système affiche donc un avertissement la première fois — une fois pour
toutes, jamais ensuite.

**macOS** — Ouvrez le `.dmg`, glissez Neurain dans Applications. Au premier
lancement, **clic droit sur l'app → « Ouvrir »**, puis « Ouvrir » dans la
fenêtre qui s'affiche. Un double-clic direct serait refusé ; le clic droit est
la façon dont macOS vous laisse décider.

**Windows** — Lancez le `.exe`. Si SmartScreen s'interpose :
**« Informations complémentaires » → « Exécuter quand même »**.

**Linux** — Rendez l'AppImage exécutable puis lancez-la :

```bash
chmod +x Neurain_*.AppImage
./Neurain_*.AppImage
```

Ou installez le paquet de votre distribution :

```bash
sudo dpkg -i Neurain_*.deb      # Debian, Ubuntu
sudo rpm -i Neurain-*.rpm       # Fedora, RHEL
```

## Les trois espaces

**Penser** — écrire. Notes en markdown, étiquettes, épingles, corbeille,
recherche dans le texte. Tapez `# ` pour un titre, `- ` pour une liste,
`[] ` pour une case à cocher : la mise en forme se fait sous vos doigts.
Vous avez déjà des notes ailleurs ? Déposez vos fichiers `.md` sur la fenêtre.

**Planifier** — organiser. Semaine, jour, liste, terminées ; priorités,
échéances, récurrence, sous-tâches, minuteur Pomodoro. Et un ajout rapide qui
comprend ce que vous écrivez : `appeler Léa demain !p1`.

**Lier** — relier. Canvas de nœuds et cartes mentales : `Tab` crée un enfant,
`Entrée` un frère. Neuf mises en page automatiques, treize modèles, et des liens
vivants vers vos notes et vos tâches.

## Vos données

Elles ne quittent pas votre ordinateur. Pas de compte, pas de serveur, pas de
télémétrie, **aucune requête réseau** — l'application ne contient aucun client
HTTP, et sa politique de sécurité interdit toute sortie même par accident.

Le stockage est une base **SQLCipher** dans `~/.neurain/`. La clé de chiffrement
est tirée au hasard sur votre machine au premier lancement, puis rangée dans le
trousseau du système : elle n'existe ni dans le code, ni dans le binaire, ni
dans le fichier que vous venez de télécharger. Lire le code source ne donnerait
donc accès à rien.

Si le trousseau n'est pas disponible (Linux sans agent, session de service), la
clé retombe dans `~/.neurain/neurain.key`, lisible par votre seul compte.
L'application **dit laquelle des deux** dans Paramètres → Base de données : elle
ne prétend pas être mieux protégée qu'elle ne l'est.

Ce que cela protège : une base copiée sur une clé USB, lue depuis une autre
session de l'ordinateur, ou récupérée dans une sauvegarde.
Ce que cela ne protège pas — et qu'aucune application locale ne peut protéger :
la session déverrouillée de la personne qui utilise l'app.

Une sauvegarde automatique est faite à chaque démarrage dans
`~/.neurain/NeurainBackups/`, seulement si quelque chose a changé depuis la
précédente. Les quinze dernières sont conservées.

## Combien ça coûte

Rien, aujourd'hui. Aucune date de fin n'est annoncée.

Si les versions futures deviennent un jour payantes, ce sera en **achat unique**,
jamais en abonnement — et cela ne retirera rien à ce que vous avez déjà :
une version obtenue gratuitement continue de fonctionner indéfiniment, sans clé
et sans connexion. Rien dans le logiciel ne surveille de date.

## Signaler un problème

[Ouvrir un ticket](https://github.com/Azuras78/neurain-releases/issues) — en
précisant votre système et ce que vous faisiez.

---

Ce dépôt ne contient que les paquets téléchargeables et leur mode d'emploi.
Le code source de Neurain n'est pas public. Voir [LICENSE](LICENSE).
