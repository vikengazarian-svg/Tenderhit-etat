# Serveur du moteur V2

Mis à jour le 06/12/2026 à 07:40 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : demandes des clients non traitées depuis plus de 15 min

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-06 06:29:03  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-06 07:38:30  OK, 572 avis collectés, 383 couples recalculés, 127 republiés en 68.5 min |
| Passe DECP hebdomadaire | 2026-12-05 04:48:09  Passe hebdomadaire DECP 2026-12-05_decp : terminée en 108.1 min, mémoire max 5871 Mo ; 381 couples recalculés, 0 bloqués par la garde ; 361 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-05 07:42:35  Contrôle du 05/12 : vert — 381 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.81 Go sur 7.6 · charge 0.51 · disque 39.3 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : +1.0 point(s) par semaine · 80 % dans **40.7 semaine(s)**

```
Mesure du 2026-12-06 05:45 :
  entrepot/sources                            3.60 Go
  entrepot/decp                               2.12 Go
  entrepot/boamp                              1.42 Go
  entrepot/passes                             1.30 Go
  entrepot/execution                          0.80 Go
  production/controles                        0.78 Go
  parallele                                   0.35 Go
  production/publies                          0.28 Go
  entrepot/marche                             0.26 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.20 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  entrepot/avis                                  3 Mo
  production/(fichiers)                          3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/mesures.jsonl                         2 Mo
  entrepot/tmp                                   2 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
Croissance par dossier (depuis 2026-11-29, 7.0 j), en Go par semaine :
  entrepot/execution                            +0.07
  entrepot/passes                               +0.05
  entrepot/decp                                 +0.03
  production/publies                            +0.03
  entrepot/sources                              +0.02
  entrepot/boamp                                +0.01
Dernière purge (2026-12-06 05:45) : faite, 2 élément(s), 0.26 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.25 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 06/12 07:38 | 572 | 383 | 127 | 0 | 68.5 min |
| 05/12 07:37 | 433 | 381 | 59 | 0 | 67.7 min |
| 04/12 07:36 | 745 | 378 | 109 | 0 | 66.2 min |
| 03/12 07:34 | 712 | 376 | 123 | 0 | 64.2 min |
| 02/12 07:31 | 604 | 367 | 102 | 0 | 61.8 min |
| 01/12 07:56 | 336 | 370 | 370 | 0 | 86.5 min |
| 30/11 07:51 | 284 | 366 | 68 | 0 | 81.8 min |
| 29/11 07:52 | 570 | 365 | 86 | 0 | 82.3 min |
| 28/11 07:52 | 449 | 365 | 50 | 0 | 82.1 min |
| 27/11 07:54 | 749 | 365 | 257 | 0 | 84.2 min |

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

- 00:10 : (édition 2026-12, 8 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 9 s

### Contrôles quotidiens (14 derniers)

```
2026-11-23 07:32  Contrôle du 23/11 : vert — 361 couples identiques au site ; tâches à l'heure, site à jour
2026-11-24 07:34  Contrôle du 24/11 : vert — 363 couples identiques au site ; tâches à l'heure, site à jour
2026-11-25 07:34  Contrôle du 25/11 : vert — 363 couples identiques au site ; tâches à l'heure, site à jour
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
```

## Tâches planifiées
```
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Mon 2026-12-07 05:45:00 CET    22h Sun 2026-12-06 05:45:01 CET 1h 55min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-12 03:00:00 CET 5 days Sat 2026-12-05 03:00:01 CET 1 day 4h ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Sun 2026-12-06 06:30:00 CET 1h 10min ago tenderhit-collecte.timer tenderhit-collecte.service
-                                - Sun 2026-12-06 07:40:00 CET       1s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Sun 2026-12-06 07:40:00 CET       1s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-06 07:28:42    M29_74 : 0 opportunités · rapport et opportunités · 17 s · 2.2 Go
2026-12-06 07:28:55    M29_83 : 1 opportunités · inchangé · 13 s · 2.1 Go
2026-12-06 07:29:16    M29_93 : 2 opportunités · rapport et opportunités · 20 s · 2.2 Go
2026-12-06 07:29:24    M30_13 : 5 opportunités · inchangé · 8 s · 2.3 Go
2026-12-06 07:29:32    M30_44 : 7 opportunités · inchangé · 8 s · 2.2 Go
2026-12-06 07:29:42    M30_69 : 9 opportunités · rapport et opportunités · 10 s · 2.3 Go
2026-12-06 07:29:49    M30_85 : 8 opportunités · inchangé · 7 s · 2.2 Go
2026-12-06 07:29:52    M33_01 : 7 opportunités · inchangé · 3 s · 1.6 Go
2026-12-06 07:30:03    M33_14 : 6 opportunités · rapport et opportunités · 10 s · 2.2 Go
2026-12-06 07:30:09    M33_27 : 4 opportunités · inchangé · 6 s · 2.3 Go
2026-12-06 07:30:16    M33_38 : 10 opportunités · inchangé · 7 s · 2.3 Go
2026-12-06 07:30:23    M33_42 : 3 opportunités · inchangé · 6 s · 2.4 Go
2026-12-06 07:30:29    M33_50 : 6 opportunités · inchangé · 6 s · 2.3 Go
2026-12-06 07:30:35    M33_61 : 2 opportunités · inchangé · 6 s · 2.2 Go
2026-12-06 07:30:45    M33_69 : 12 opportunités · rapport et opportunités · 11 s · 2.4 Go
2026-12-06 07:30:52    M33_71 : 6 opportunités · inchangé · 6 s · 2.4 Go
2026-12-06 07:31:01    M33_76 : 11 opportunités · rapport et opportunités · 10 s · 2.3 Go
2026-12-06 07:31:09    M33_85 : 4 opportunités · inchangé · 7 s · 2.1 Go
2026-12-06 07:35:18    M33_FR : 485 opportunités · rapport et opportunités · 250 s · 2.4 Go
2026-12-06 07:35:29    M37_13 : 9 opportunités · rapport et opportunités · 11 s · 2.2 Go
2026-12-06 07:35:35    M37_17 : 9 opportunités · inchangé · 6 s · 2.2 Go
2026-12-06 07:35:49    M39_13 : 10 opportunités · rapport et opportunités · 13 s · 2.7 Go
2026-12-06 07:35:59    M40_05 : 0 opportunités · inchangé · 10 s · 2.1 Go
2026-12-06 07:36:05    M40_76 : 1 opportunités · inchangé · 6 s · 2.2 Go
2026-12-06 07:36:14    P1005_14 : 2 opportunités · inchangé · 9 s · 2.4 Go
2026-12-06 07:36:24    P1005_22 : 6 opportunités · rapport et opportunités · 9 s · 2.5 Go
2026-12-06 07:36:32    P1005_27 : 1 opportunités · inchangé · 8 s · 2.3 Go
2026-12-06 07:36:41    P1005_29 : 7 opportunités · inchangé · 9 s · 2.3 Go
2026-12-06 07:36:53    P1005_35 : 15 opportunités · rapport et opportunités · 12 s · 2.3 Go
2026-12-06 07:37:02    P1005_56 : 8 opportunités · inchangé · 9 s · 2.4 Go
2026-12-06 07:37:19    P1005_59 : 16 opportunités · rapport et opportunités · 16 s · 2.1 Go
2026-12-06 07:37:28    P1005_60 : 3 opportunités · inchangé · 9 s · 2.3 Go
2026-12-06 07:37:53    P1005_75 : 43 opportunités · rapport et opportunités · 25 s · 2.1 Go
2026-12-06 07:38:04    P1005_76 : 5 opportunités · inchangé · 11 s · 2.3 Go
2026-12-06 07:38:13    P1005_80 : 3 opportunités · inchangé · 9 s · 2.6 Go
2026-12-06 07:38:27    P1005_93 : 15 opportunités · rapport et opportunités · 14 s · 2.0 Go
2026-12-06 07:38:27    mémoire par couple : pic 3.1 Go sur M01_83 · puis M01_14 3.0 Go, M01_93 3.0 Go, M01_94 3.0 Go, M01_69 3.0 Go
2026-12-06 07:38:27    marché précédent : 96 appel(s) d'offres calculé(s) aujourd'hui, 4690 déjà en mémoire
2026-12-06 07:38:30    contrats des chaînes : 52 envoyé(s), 64 retiré(s), 3394 cité(s) au total
2026-12-06 07:38:30  OK, 572 avis collectés, 383 couples recalculés, 127 republiés en 68.5 min
```
