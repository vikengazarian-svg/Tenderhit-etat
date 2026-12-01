# Serveur du moteur V2

Mis à jour le 01/12/2026 à 07:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : demandes des clients non traitées depuis plus de 15 min

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-01 06:29:03  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-11-30 07:51:50  OK, 284 avis collectés, 366 couples recalculés, 68 republiés en 81.8 min |
| Passe DECP hebdomadaire | 2026-11-28 05:03:36  Passe hebdomadaire DECP 2026-11-28_decp : terminée en 123.6 min, mémoire max 7513 Mo ; 365 couples recalculés, 1 bloqués par la garde (C712_59) ; 344 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-11-30 07:56:28  Contrôle du 30/11 : vert — 366 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 1.25 Go sur 7.6 · charge 1.54 · disque 38.8 % · échange 0.1 Go

## Disque

Rythme des 14 derniers jours : +1.1 point(s) par semaine · 80 % dans **39.2 semaine(s)**

```
Mesure du 2026-12-01 05:45 :
  entrepot/sources                            3.57 Go
  entrepot/decp                               2.09 Go
  entrepot/boamp                              1.41 Go
  entrepot/passes                             1.25 Go
  production/controles                        0.98 Go
  entrepot/execution                          0.73 Go
  parallele                                   0.35 Go
  entrepot/marche                             0.26 Go
  production/publies                          0.25 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.19 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  entrepot/avis                                  3 Mo
  production/(fichiers)                          3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/mesures.jsonl                         2 Mo
  production/rejeu                               0 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
Croissance par dossier (depuis 2026-11-24, 7.0 j), en Go par semaine :
  parallele                                     +0.35
  production/controles                          +0.26
  entrepot/contrats                             +0.19
  entrepot/decp                                 +0.04
  entrepot/passes                               +0.03
  entrepot/execution                            +0.02
Dernière purge (2026-12-01 05:45) : faite, 3 élément(s), 0.25 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.25 Go) · tmp 1 (0.0 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 30/11 07:51 | 284 | 366 | 68 | 0 | 81.8 min |
| 29/11 07:52 | 570 | 365 | 86 | 0 | 82.3 min |
| 28/11 07:52 | 449 | 365 | 50 | 0 | 82.1 min |
| 27/11 07:54 | 749 | 365 | 257 | 0 | 84.2 min |
| 26/11 07:31 | 719 | 365 | 101 | 0 | 61.2 min |
| 25/11 07:30 | 584 | 363 | 113 | 0 | 60.4 min |
| 24/11 07:30 | 586 | 363 | 114 | 0 | 60.2 min |
| 23/11 07:28 | 254 | 355 | 30 | 0 | 58.0 min |
| 22/11 07:29 | 692 | 361 | 100 | 0 | 59.3 min |
| 21/11 07:30 | 878 | 360 | 151 | 0 | 60.1 min |

### Passes DECP hebdomadaires

| Passe | Durée des couples | Mémoire max |
|---|---:|---:|
| 2026-11-28_decp | 83.1 min | 7513 Mo |
| 2026-11-21_decp | 59.9 min | 2890 Mo |
| 2026-11-14_decp | 50.5 min | 2828 Mo |
| 2026-11-07_decp | 55.7 min | 2686 Mo |
| 2026-10-31_decp | 53.2 min | 2538 Mo |
| 2026-10-24_decp | 33.0 min | 2373 Mo |

### Demandes des clients aujourd'hui

Aucune pour l'instant.

### Contrôles quotidiens (14 derniers)

```
2026-11-18 07:27  Contrôle du 18/11 : vert — 319 couples identiques au site ; tâches à l'heure, site à jour
2026-11-19 07:33  Contrôle du 19/11 : vert — 347 couples identiques au site ; tâches à l'heure, site à jour
2026-11-20 07:31  Contrôle du 20/11 : rouge — 347 couples identiques au site ; tâches à l'heure, site à jour ; CHUTES : C713_75 : opportunites 34 → 16
2026-11-21 07:34  Contrôle du 21/11 : vert — 360 couples identiques au site ; tâches à l'heure, site à jour
2026-11-22 07:33  Contrôle du 22/11 : vert — 361 couples identiques au site ; tâches à l'heure, site à jour
2026-11-23 07:32  Contrôle du 23/11 : vert — 361 couples identiques au site ; tâches à l'heure, site à jour
2026-11-24 07:34  Contrôle du 24/11 : vert — 363 couples identiques au site ; tâches à l'heure, site à jour
2026-11-25 07:34  Contrôle du 25/11 : vert — 363 couples identiques au site ; tâches à l'heure, site à jour
2026-11-26 07:35  Contrôle du 26/11 : vert — 365 couples identiques au site ; tâches à l'heure, site à jour
2026-11-27 07:58  Contrôle du 27/11 : vert — 365 couples identiques au site ; tâches à l'heure, site à jour
2026-11-28 07:56  Contrôle du 28/11 : vert — 365 couples identiques au site ; tâches à l'heure, site à jour
2026-11-28 14:55  Contrôle du 28/11 : vert — 365 couples identiques au site ; tâches à l'heure, site à jour
2026-11-29 07:56  Contrôle du 29/11 : vert — 365 couples identiques au site ; tâches à l'heure, site à jour
2026-11-30 07:56  Contrôle du 30/11 : vert — 366 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Tue 2026-12-01 07:01:00 CET    57s Tue 2026-12-01 07:00:00 CET       1s ago tenderhit-demandes.timer tenderhit-demandes.service
Wed 2026-12-02 05:45:00 CET    22h Tue 2026-12-01 05:45:01 CET 1h 15min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-05 03:00:00 CET 3 days Sat 2026-11-28 03:00:01 CET   3 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Tue 2026-12-01 06:30:01 CET    30min ago tenderhit-collecte.timer tenderhit-collecte.service
-                                - Tue 2026-12-01 07:00:00 CET       1s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-01 06:55:31    C740_27 : 0 opportunités · rapport et opportunités · 6 s · 1.9 Go
2026-12-01 06:55:37    C740_29 : 0 opportunités · rapport et opportunités · 7 s · 1.6 Go
2026-12-01 06:55:44    C740_35 : 0 opportunités · rapport et opportunités · 6 s · 1.7 Go
2026-12-01 06:55:50    C740_56 : 0 opportunités · rapport et opportunités · 6 s · 1.8 Go
2026-12-01 06:55:57    C740_59 : 0 opportunités · rapport et opportunités · 7 s · 1.9 Go
2026-12-01 06:56:03    C740_60 : 0 opportunités · rapport et opportunités · 6 s · 1.6 Go
2026-12-01 06:56:10    C740_75 : 0 opportunités · rapport et opportunités · 7 s · 1.8 Go
2026-12-01 06:56:16    C740_76 : 0 opportunités · rapport et opportunités · 6 s · 2.0 Go
2026-12-01 06:56:22    C740_80 : 0 opportunités · rapport et opportunités · 6 s · 1.6 Go
2026-12-01 06:56:29    C740_83 : 0 opportunités · rapport et opportunités · 7 s · 2.0 Go
2026-12-01 06:56:35    C740_84 : 0 opportunités · rapport et opportunités · 6 s · 1.8 Go
2026-12-01 06:56:41    C740_93 : 0 opportunités · rapport et opportunités · 6 s · 1.9 Go
2026-12-01 06:56:49    C741_14 : 0 opportunités · rapport et opportunités · 7 s · 1.5 Go
2026-12-01 06:56:56    C741_22 : 0 opportunités · rapport et opportunités · 7 s · 1.5 Go
2026-12-01 06:57:03    C741_27 : 0 opportunités · rapport et opportunités · 7 s · 1.5 Go
2026-12-01 06:57:10    C741_29 : 0 opportunités · rapport et opportunités · 7 s · 1.5 Go
2026-12-01 06:57:17    C741_35 : 0 opportunités · rapport et opportunités · 7 s · 1.6 Go
2026-12-01 06:57:24    C741_56 : 0 opportunités · rapport et opportunités · 7 s · 1.6 Go
2026-12-01 06:57:32    C741_59 : 0 opportunités · rapport et opportunités · 8 s · 2.0 Go
2026-12-01 06:57:39    C741_60 : 0 opportunités · rapport et opportunités · 7 s · 1.7 Go
2026-12-01 06:57:46    C741_75 : 0 opportunités · rapport et opportunités · 7 s · 2.1 Go
2026-12-01 06:57:54    C741_76 : 0 opportunités · rapport et opportunités · 7 s · 1.9 Go
2026-12-01 06:58:01    C741_80 : 0 opportunités · rapport et opportunités · 7 s · 1.7 Go
2026-12-01 06:58:08    C741_93 : 0 opportunités · rapport et opportunités · 7 s · 1.7 Go
2026-12-01 06:58:13    C742_14 : 0 opportunités · rapport et opportunités · 5 s · 2.1 Go
2026-12-01 06:58:18    C742_22 : 0 opportunités · rapport et opportunités · 5 s · 1.7 Go
2026-12-01 06:58:24    C742_27 : 0 opportunités · rapport et opportunités · 5 s · 1.8 Go
2026-12-01 06:58:29    C742_29 : 0 opportunités · rapport et opportunités · 5 s · 1.7 Go
2026-12-01 06:58:34    C742_35 : 0 opportunités · rapport et opportunités · 5 s · 1.9 Go
2026-12-01 06:58:40    C742_56 : 0 opportunités · rapport et opportunités · 5 s · 1.6 Go
2026-12-01 06:58:50    C742_59 : 0 opportunités · rapport et opportunités · 10 s · 2.0 Go
2026-12-01 06:58:59    C742_60 : 0 opportunités · rapport et opportunités · 9 s · 2.0 Go
2026-12-01 06:59:05    C742_75 : 0 opportunités · rapport et opportunités · 6 s · 2.0 Go
2026-12-01 06:59:11    C742_76 : 0 opportunités · rapport et opportunités · 6 s · 2.0 Go
2026-12-01 06:59:20    C742_80 : 0 opportunités · rapport et opportunités · 9 s · 2.0 Go
2026-12-01 06:59:26    C742_93 : 0 opportunités · rapport et opportunités · 6 s · 2.0 Go
2026-12-01 06:59:34    C747_02 : 22 opportunités · rapport et opportunités · 8 s · 1.6 Go
2026-12-01 06:59:43    C747_59 : 22 opportunités · rapport et opportunités · 9 s · 2.1 Go
2026-12-01 06:59:52    C747_60 : 22 opportunités · rapport et opportunités · 9 s · 1.9 Go
2026-12-01 07:00:01    C747_62 : 22 opportunités · rapport et opportunités · 10 s · 2.0 Go
```
