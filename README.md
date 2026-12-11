# Manœuvres de port 3D (SailManeuverSim3D)

Simulateur 3D de manœuvres de port en voilier : vent, courant, effet de pas d'hélice, mono ou bi-safran, propulseurs, dérive ou quille relevable, amarres (gardes, traversiers, amarres en double, équipier à terre), défenses, voiles et météo. Le bateau du joueur est Amazone, un Bavaria 35 Cruiser.

L'application Android fonctionne entièrement hors ligne : three.js et les polices sont embarqués dans `app/src/main/assets/web`.

## Installer l'APK

Sur le téléphone, ouvrir la page **Releases** du dépôt (dernière version) et télécharger **SailManeuverSim3D.apk**. Android demande d'autoriser l'installation depuis le navigateur la première fois.

## Compilation

Chaque envoi sur la branche `main` lance GitHub Actions (`.github/workflows/android.yml`), qui compile l'APK et publie une nouvelle version `v1.0.N`.

### Signature

La clé de signature est conservée d'une compilation à l'autre dans le cache de GitHub Actions : chaque nouvelle version s'installe par-dessus la précédente. Si le cache expire (7 jours sans compilation), il faudra désinstaller une fois. Pour une clé définitive, ajouter les secrets `KEYSTORE_B64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` et `KEY_PASSWORD` dans *Settings › Secrets and variables › Actions*.

## Mettre à jour le simulateur

Remplacer `app/src/main/assets/web/index.html` par la nouvelle version de la page, en gardant les chemins locaux `vendor/` (three.js r128, Water, Sky, OrbitControls) et `fonts/fonts.css` à la place des liens vers les CDN.
