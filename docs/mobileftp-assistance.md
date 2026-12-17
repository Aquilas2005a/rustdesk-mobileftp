# MobileFTP Assistance : intégration RustDesk

## État de cette branche

Cette branche est un prototype de personnalisation de RustDesk 1.5.5. Elle prépare une application Android autonome « MobileFTP Assistance » avec identifiant Android séparé (`com.adiha.mobileftp.assistance`), interface française par défaut et attribution « Développé par ADIHA Aquilas Angelo ».

Elle ne fusionne pas encore RustDesk avec le compagnon FTP MobileFTP. Elle ne met pas en place un appairage commun, une connexion RustDesk déclenchée par le QR MobileFTP, ni l’échange de fichiers entre les deux applications. Le contrôle à distance reste une session RustDesk distincte tant que ces interfaces n’ont pas été développées.

## Modifications du prototype

- Nom, libellés Android de service et descriptions d’accessibilité en français.
- Paquet Android distinct, sans changer le paquet JNI `ffi`.
- Schéma `mobileftp://` accepté en plus du schéma RustDesk existant.
- Mode de compilation `mobileftp-assistance` pour l’attribution native et la langue française.
- Écrans « À propos » MobileFTP et attribution développeur.

Le code d’interface RustDesk n’est pas entièrement traduit par ces changements : la langue française existe déjà dans RustDesk, mais les chaînes sans traduction française peuvent rester dans leur langue source. La localisation complète nécessite un travail distinct sur les ressources `src/lang/fr.rs` et sur les textes Flutter non traduits.

## Compilation Android (à terminer sur une machine configurée)

Le prototype a été modifié dans le clone RustDesk, séparément du dépôt MobileFTP. Pour obtenir l’APK, il faut compiler la bibliothèque Rust Android puis l’application Flutter :

1. Installer les dépendances décrites par la documentation de compilation Android de RustDesk, dont Flutter, Rust, Android SDK/NDK, `cargo-ndk`, vcpkg et les outils natifs.
2. Récupérer les sous-modules Git.
3. Dans le clone, lancer le script NDK correspondant à l’architecture. Pour un téléphone Android 64 bits : `flutter/ndk_arm64.sh`.
4. Placer `liblibrustdesk.so` et `libc++_shared.so` dans `flutter/android/app/src/main/jniLibs/arm64-v8a/` comme dans le workflow Android du projet.
5. Dans `flutter/`, exécuter `flutter pub get --enforce-lockfile` puis `flutter build apk --release --target-platform android-arm64 --dart-define=MOBILEFTP_ASSISTANCE=true`.

Le poste de travail actuel a Flutter/Dart, Rust et Android SDK/NDK. La compilation finale n’est pas validée ici : l’installation de dépendances Flutter demande le support des liens symboliques Windows, et la configuration vcpkg requise par le script Rust Android n’est pas présente dans l’environnement. Aucun APK MobileFTP Assistance n’est donc produit par cette branche pour le moment.

## Permissions et fonctionnement

Le partage d’écran Android nécessite l’autorisation MediaProjection à chaque session. Le contrôle tactile distant exige que l’utilisateur active le service d’accessibilité dans les paramètres Android. Les permissions restent sous le contrôle de l’utilisateur et doivent être expliquées dans l’application. Ce prototype n’ajoute aucun contournement de ces confirmations.

## Licence et attribution

RustDesk est distribué sous GNU AGPL version 3. Toute distribution de cette version modifiée doit respecter l’AGPL, notamment fournir le code source correspondant et conserver les avis de droits d’auteur et de licence requis. L’attribution MobileFTP ajoutée dans l’interface ne remplace pas les mentions RustDesk et des contributeurs. Voir `LICENCE` à la racine du dépôt.
