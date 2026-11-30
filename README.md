# test-tauargus-engine

Recopie des objectifs du [document Codim sur la sortie de Tau-argus](https://codimd.dev.kube.insee.fr/PP4Z-lbPRaarHYYzQpKT-w?view#).

Nous voulons tester tauargus-engine pour vérifier s’il peut remplacer tau-Argus.
Tester le maximum de cas d’usages d’ici fin décembre via rtauargus.native. À tester (en cas d’erreur, relancer l’exemple en ligne de commande pour s’assurer que l’erreur vient de tauargus-engine et non de rtauargus.native) :

- intervalles de protection
- les valeurs à 0 (fréquences non nulles) → ne fonctionne pas
- hiérarchies → ne fonctionne pas
- les différentes méthodes (surtout Modular)
- la concordance des masques
- tab_multi_manager()
- formation de bout en bout
- etc.