# Installation de Thim Garage Public

## Prérequis

- Un serveur Nova-Life fonctionnel.
- Un accès au dossier `Plugins` du serveur.
- Le fichier `ThimouteGaragePublic.dll` téléchargé depuis la dernière Release.

## Installation

1. Arrêtez le serveur.
2. Placez `ThimouteGaragePublic.dll` dans le dossier `Plugins`.
3. Redémarrez le serveur.

Au premier démarrage, le plugin crée le dossier suivant :

```text
Plugins/ThimouteGaragePublic/
```

Le fichier de configuration principal est créé automatiquement :

```text
Plugins/ThimouteGaragePublic/GaragePublic.json
```

Un fichier d'exemple est également disponible :

```text
Plugins/ThimouteGaragePublic/GaragePublic.json.example
```

Les garages configurés et les véhicules stockés sont enregistrés dans le dossier du plugin.

## Première configuration

1. Connectez-vous avec un compte administrateur.
2. Exécutez `/garageadmin`.
3. Sélectionnez la création d'un garage.
4. Définissez son emplacement et son type.
5. Configurez sa capacité, ses tarifs et son mode de paiement.
6. Enregistrez le garage.

Placez-vous ensuite sur le point avec un véhicule pour vérifier le rangement et la sortie.

## Mise à jour

1. Arrêtez le serveur.
2. Sauvegardez le dossier `Plugins/ThimouteGaragePublic/`.
3. Remplacez uniquement `ThimouteGaragePublic.dll` par la nouvelle version.
4. Redémarrez le serveur.
5. Vérifiez les changements indiqués dans les notes de version.

Ne supprimez pas les fichiers de données pendant une mise à jour.

## Désinstallation

1. Arrêtez le serveur.
2. Retirez `ThimouteGaragePublic.dll` du dossier `Plugins`.
3. Conservez ou supprimez `Plugins/ThimouteGaragePublic/` selon que vous souhaitez garder les données.
4. Redémarrez le serveur.

## Problèmes courants

### Le plugin ne se charge pas

- Vérifiez que la DLL se trouve directement dans `Plugins`.
- Vérifiez que le fichier téléchargé provient d'une Release officielle.
- Consultez les journaux de démarrage du serveur.

### Le panneau ne s'ouvre pas

- Vérifiez les permissions du compte utilisé.
- Confirmez que la commande `/garageadmin` est enregistrée.
- Consultez les erreurs affichées dans la console du serveur.

### Les données ne sont pas sauvegardées

- Vérifiez les droits d'écriture sur `Plugins/ThimouteGaragePublic/`.
- Vérifiez que les fichiers JSON ne sont pas verrouillés par un autre programme.
