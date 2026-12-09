# Serveur du moteur V2

Mis à jour le 09/12/2026 à 07:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : demandes des clients non traitées depuis plus de 15 min

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-09 06:29:04  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-08 07:44:27  OK, 632 avis collectés, 396 couples recalculés, 147 republiés en 74.4 min |
| Passe DECP hebdomadaire | 2026-12-05 04:48:09  Passe hebdomadaire DECP 2026-12-05_decp : terminée en 108.1 min, mémoire max 5871 Mo ; 381 couples recalculés, 0 bloqués par la garde ; 361 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-08 07:49:29  Contrôle du 08/12 : vert — 396 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 1.54 Go sur 7.6 · charge 1.06 · disque 40.1 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : +1.6 point(s) par semaine · 80 % dans **24.9 semaine(s)**

```
Mesure du 2026-12-09 05:45 :
  entrepot/sources                            3.60 Go
  entrepot/decp                               2.12 Go
  entrepot/boamp                              1.42 Go
  entrepot/passes                             1.30 Go
  entrepot/execution                          0.81 Go
  production/controles                        0.79 Go
  parallele                                   0.35 Go
  production/publies                          0.28 Go
  entrepot/marche                             0.26 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.20 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  entrepot/avis                                  3 Mo
  production/(fichiers)                          3 Mo
  entrepot/mesures.jsonl                         3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/tmp                                   2 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
Croissance par dossier (depuis 2026-12-02, 7.0 j), en Go par semaine :
  entrepot/execution                            +0.08
  entrepot/passes                               +0.05
  production/controles                          +0.04
  production/publies                            +0.04
  entrepot/decp                                 +0.03
  entrepot/sources                              +0.02
Dernière purge (2026-12-09 05:45) : faite, 2 élément(s), 0.26 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.26 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 08/12 07:44 | 632 | 396 | 147 | 0 | 74.4 min |
| 07/12 07:43 | 299 | 392 | 75 | 0 | 73.7 min |
| 06/12 07:38 | 572 | 383 | 127 | 0 | 68.5 min |
| 05/12 07:37 | 433 | 381 | 59 | 0 | 67.7 min |
| 04/12 07:36 | 745 | 378 | 109 | 0 | 66.2 min |
| 03/12 07:34 | 712 | 376 | 123 | 0 | 64.2 min |
| 02/12 07:31 | 604 | 367 | 102 | 0 | 61.8 min |
| 01/12 07:56 | 336 | 370 | 370 | 0 | 86.5 min |
| 30/11 07:51 | 284 | 366 | 68 | 0 | 81.8 min |
| 29/11 07:52 | 570 | 365 | 86 | 0 | 82.3 min |

### Passes DECP hebdomadaires

| Passe | Durée des couples | Mémoire max |
|---|---:|---:|
| 2026-12-05_decp | 69.7 min | 3202 Mo |
| 2026-11-28_decp | 83.1 min | 7513 Mo |
| 2026-11-21_decp | 59.9 min | 2890 Mo |
| 2026-11-14_decp | 50.5 min | 2828 Mo |
| 2026-11-07_decp | 55.7 min | 2686 Mo |
| 2026-10-31_decp | 53.2 min | 2538 Mo |

### Demandes des clients aujourd'hui

Aucune pour l'instant.

### Contrôles quotidiens (14 derniers)

```
2026-11-26 07:35  Contrôle du 26/11 : vert — 365 couples identiques au site ; tâches à l'heure, site à jour
2026-11-27 07:58  Contrôle du 27/11 : vert — 365 couples identiques au site ; tâches à l'heure, site à jour
2026-11-28 07:56  Contrôle du 28/11 : vert — 365 couples identiques au site ; tâches à l'heure, site à jour
2026-11-28 14:55  Contrôle du 28/11 : vert — 365 couples identiques au site ; tâches à l'heure, site à jour
2026-11-29 07:56  Contrôle du 29/11 : vert — 365 couples identiques au site ; tâches à l'heure, site à jour
2026-11-30 07:56  Contrôle du 30/11 : vert — 366 couples identiques au site ; tâches à l'heure, site à jour
2026-12-01 08:01  Contrôle du 01/12 : vert — 370 couples identiques au site ; tâches à l'heure, site à jour
2026-12-02 07:36  Contrôle du 02/12 : vert — 370 couples identiques au site ; tâches à l'heure, site à jour
2026-12-03 07:39  Contrôle du 03/12 : vert — 376 couples identiques au site ; tâches à l'heure, site à jour
2026-12-04 07:41  Contrôle du 04/12 : vert — 378 couples identiques au site ; tâches à l'heure, site à jour
2026-12-05 07:42  Contrôle du 05/12 : vert — 381 couples identiques au site ; tâches à l'heure, site à jour
2026-12-06 07:43  Contrôle du 06/12 : vert — 383 couples identiques au site ; tâches à l'heure, site à jour
2026-12-07 07:48  Contrôle du 07/12 : vert — 392 couples identiques au site ; tâches à l'heure, site à jour
2026-12-08 07:49  Contrôle du 08/12 : vert — 396 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Thu 2026-12-10 05:45:00 CET    22h Wed 2026-12-09 05:45:01 CET 1h 15min ago tenderhit-purge.timer    tenderhit-purge.service
Thu 2026-12-10 06:30:00 CET    23h Wed 2026-12-09 06:30:01 CET    30min ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2026-12-12 03:00:00 CET 2 days Sat 2026-12-05 03:00:01 CET   4 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Wed 2026-12-09 07:00:00 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Wed 2026-12-09 07:00:00 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-09 06:54:35    C710_27 : 0 opportunités · inchangé · 7 s · 2.1 Go
2026-12-09 06:54:40    C710_29 : 3 opportunités · inchangé · 5 s · 2.0 Go
2026-12-09 06:54:45    C710_35 : 3 opportunités · inchangé · 5 s · 2.0 Go
2026-12-09 06:54:49    C710_56 : 7 opportunités · inchangé · 4 s · 2.1 Go
2026-12-09 06:54:55    C710_59 : 5 opportunités · inchangé · 5 s · 2.0 Go
2026-12-09 06:54:59    C710_60 : 0 opportunités · inchangé · 4 s · 2.1 Go
2026-12-09 06:55:05    C710_75 : 7 opportunités · inchangé · 6 s · 2.1 Go
2026-12-09 06:55:09    C710_76 : 0 opportunités · inchangé · 4 s · 2.0 Go
2026-12-09 06:55:13    C710_80 : 1 opportunités · inchangé · 4 s · 2.1 Go
2026-12-09 06:55:17    C710_93 : 2 opportunités · inchangé · 4 s · 2.1 Go
2026-12-09 06:55:20    C712_04 : 0 opportunités · inchangé · 2 s · 1.4 Go
2026-12-09 06:55:22    C712_05 : 0 opportunités · inchangé · 3 s · 1.4 Go
2026-12-09 06:55:25    C712_06 : 0 opportunités · inchangé · 3 s · 1.4 Go
2026-12-09 06:55:32    C712_13 : 5 opportunités · inchangé · 7 s · 2.1 Go
2026-12-09 06:55:37    C712_14 : 0 opportunités · inchangé · 5 s · 2.2 Go
2026-12-09 06:55:44    C712_22 : 3 opportunités · rapport et opportunités · 7 s · 2.1 Go
2026-12-09 06:55:49    C712_27 : 2 opportunités · rapport et opportunités · 6 s · 1.9 Go
2026-12-09 06:55:57    C712_29 : 4 opportunités · rapport et opportunités · 7 s · 2.1 Go
2026-12-09 06:56:02    C712_35 : 3 opportunités · inchangé · 6 s · 2.0 Go
2026-12-09 06:56:09    C712_56 : 3 opportunités · rapport et opportunités · 6 s · 2.1 Go
2026-12-09 06:56:16    C712_59 : 12 opportunités · inchangé · 7 s · 2.0 Go
2026-12-09 06:56:20    C712_60 : 1 opportunités · inchangé · 5 s · 2.2 Go
2026-12-09 06:56:27    C712_69 : 6 opportunités · inchangé · 7 s · 2.1 Go
2026-12-09 06:56:33    C712_74 : 5 opportunités · inchangé · 6 s · 2.1 Go
2026-12-09 06:56:42    C712_75 : 15 opportunités · inchangé · 9 s · 2.1 Go
2026-12-09 06:56:47    C712_76 : 1 opportunités · inchangé · 5 s · 2.1 Go
2026-12-09 06:56:52    C712_80 : 4 opportunités · inchangé · 4 s · 2.1 Go
2026-12-09 06:56:57    C712_83 : 3 opportunités · inchangé · 6 s · 2.1 Go
2026-12-09 06:57:02    C712_84 : 0 opportunités · inchangé · 5 s · 2.0 Go
2026-12-09 06:57:08    C712_93 : 3 opportunités · inchangé · 6 s · 2.0 Go
2026-12-09 06:57:10    C713_04 : 0 opportunités · inchangé · 2 s · 1.4 Go
2026-12-09 06:57:13    C713_05 : 0 opportunités · inchangé · 3 s · 1.4 Go
2026-12-09 06:57:17    C713_06 : 0 opportunités · inchangé · 4 s · 1.4 Go
2026-12-09 06:57:28    C713_13 : 18 opportunités · inchangé · 10 s · 2.1 Go
2026-12-09 06:57:33    C713_30 : 8 opportunités · inchangé · 6 s · 2.3 Go
2026-12-09 06:57:42    C713_69 : 16 opportunités · inchangé · 9 s · 2.1 Go
2026-12-09 06:57:49    C713_74 : 14 opportunités · inchangé · 7 s · 2.1 Go
2026-12-09 06:58:05    C713_75 : 31 opportunités · rapport et opportunités · 16 s · 2.1 Go
2026-12-09 06:58:12    C713_83 : 14 opportunités · inchangé · 7 s · 2.2 Go
2026-12-09 06:58:17    C713_84 : 1 opportunités · inchangé · 5 s · 2.1 Go
```
