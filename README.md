# test-tauargus-engine


## Objectifs

Tester :

- intervalles de protection
- les valeurs à 0 (fréquences non nulles)
- hiérarchies
- les différentes méthodes (surtout Modular)
- la concordance des masques
- tab_multi_manager()
- formation de bout en bout
- etc.

## Installation de rtauargus.native sur LS3

- Ouvrir un service Rstudio dans LS3 via Florp.
- [Télécharger l'archive de la dernière version de tauargus-engine-linux](https://github.com/trygu/rtauargus.native/releases/download/r-v0.8.7/rtauargus.native_1.3.6-0.8.7_r4.5.3_linux-x86_64.tar.gz), puis l'uploader dans la work de Rstudio (en cas de lancement de LS3 via AUS, il faut copier cette archive sur votre serveur Z:).
- Installer le package via Packages > Install > Install From Package Archive File (tar.gz).

## Installation de rtauargus.native sur AUS

- Ouvrir un service Rstudio dans LS3 via Florp.
- [Télécharger l'archive de la dernière version de tauargus-engine-linux](https://github.com/trygu/rtauargus.native/releases/download/r-v0.8.7/rtauargus.native_1.3.6-0.8.7.zip), puis l'uploader dans la work de Rstudio (en cas de lancement de LS3 via AUS, il faut copier cette archive sur votre serveur Z:).
- Installer le package via Packages > Install > Install From Package Archive File (tar.gz).

## Fichiers de pose du secret

Les dossiers préfixés par `tauargus_engine_files` contiennent les fichiers créés avec `rtauargus.native` et `tauargus-engine`.
Le dossier `tauargus_files` contient les fichiers créés avec `rtauargus` et `Tau-argus.exe`.
