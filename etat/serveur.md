# Serveur du moteur V2

Mis à jour le 02/12/2026 à 07:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : demandes des clients non traitées depuis plus de 15 min

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-02 06:29:03  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-01 07:56:30  OK, 336 avis collectés, 370 couples recalculés, 370 republiés en 86.5 min |
| Passe DECP hebdomadaire | 2026-11-28 05:03:36  Passe hebdomadaire DECP 2026-11-28_decp : terminée en 123.6 min, mémoire max 7513 Mo ; 365 couples recalculés, 1 bloqués par la garde (C712_59) ; 344 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-01 08:01:11  Contrôle du 01/12 : vert — 370 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 2.98 Go sur 7.6 · charge 1.64 · disque 38.7 % · échange 0.02 Go

## Disque

Rythme des 14 derniers jours : +1.1 point(s) par semaine · 80 % dans **35.9 semaine(s)**

```
Mesure du 2026-12-02 05:45 :
  entrepot/sources                            3.58 Go
  entrepot/decp                               2.09 Go
  entrepot/boamp                              1.41 Go
  entrepot/passes                             1.25 Go
  production/controles                        0.75 Go
  entrepot/execution                          0.73 Go
  parallele                                   0.35 Go
  entrepot/marche                             0.26 Go
  production/publies                          0.25 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.20 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  entrepot/avis                                  3 Mo
  production/(fichiers)                          3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/mesures.jsonl                         2 Mo
  entrepot/tmp                                   1 Mo
  production/rejeu                               0 Mo
Croissance par dossier (depuis 2026-11-25, 7.0 j), en Go par semaine :
  parallele                                     +0.35
  entrepot/contrats                             +0.20
  entrepot/decp                                 +0.04
  entrepot/passes                               +0.03
  production/controles                          +0.03
  entrepot/execution                            +0.02
Dernière purge (2026-12-02 05:45) : faite, 3 élément(s), 0.49 Go libérés · fusions 1 (0.0 Go) · photographies_controle 2 (0.49 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 01/12 07:56 | 336 | 370 | 370 | 0 | 86.5 min |
| 30/11 07:51 | 284 | 366 | 68 | 0 | 81.8 min |
| 29/11 07:52 | 570 | 365 | 86 | 0 | 82.3 min |
| 28/11 07:52 | 449 | 365 | 50 | 0 | 82.1 min |
| 27/11 07:54 | 749 | 365 | 257 | 0 | 84.2 min |
| 26/11 07:31 | 719 | 365 | 101 | 0 | 61.2 min |
| 25/11 07:30 | 584 | 363 | 113 | 0 | 60.4 min |
| 24/11 07:30 | 586 | 363 | 114 | 0 | 60.2 min |
| 23/11 07:28 | 254 | 355 | 30 | 0 | 58.0 min |
| 22/11 07:29 | 692 | 361 | 100 | 0 | 59.3 min |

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
2026-12-01 08:01  Contrôle du 01/12 : vert — 370 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Thu 2026-12-03 05:45:00 CET    22h Wed 2026-12-02 05:45:01 CET 1h 15min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-05 03:00:00 CET 2 days Sat 2026-11-28 03:00:01 CET   4 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Wed 2026-12-02 06:30:01 CET    30min ago tenderhit-collecte.timer tenderhit-collecte.service
-                                - Wed 2026-12-02 07:00:00 CET       1s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Wed 2026-12-02 07:00:00 CET       1s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-02 06:54:44    C923_11 : 0 opportunités · inchangé · 6 s · 2.1 Go
2026-12-02 06:54:50    C923_13 : 2 opportunités · inchangé · 6 s · 2.0 Go
2026-12-02 06:54:53    C923_30 : 1 opportunités · inchangé · 3 s · 2.1 Go
2026-12-02 06:54:57    C923_34 : 0 opportunités · inchangé · 4 s · 2.0 Go
2026-12-02 06:55:04    C923_75 : 4 opportunités · rapport et opportunités · 7 s · 1.9 Go
2026-12-02 06:55:08    C923_77 : 0 opportunités · inchangé · 4 s · 2.1 Go
2026-12-02 06:55:17    C923_78 : 1 opportunités · rapport et opportunités · 9 s · 2.1 Go
2026-12-02 06:55:25    C923_84 : 0 opportunités · inchangé · 8 s · 2.2 Go
2026-12-02 06:55:29    C923_91 : 0 opportunités · inchangé · 4 s · 2.0 Go
2026-12-02 06:55:33    C923_92 : 1 opportunités · inchangé · 4 s · 2.1 Go
2026-12-02 06:55:37    C923_93 : 1 opportunités · inchangé · 4 s · 2.1 Go
2026-12-02 06:55:40    C923_94 : 0 opportunités · inchangé · 4 s · 2.1 Go
2026-12-02 06:55:44    C923_95 : 0 opportunités · inchangé · 4 s · 1.9 Go
2026-12-02 06:55:47    M01_01 : 5 opportunités · inchangé · 3 s · 2.3 Go
2026-12-02 06:56:03    M01_03 : 6 opportunités · rapport et opportunités · 16 s · 2.7 Go
2026-12-02 06:56:06    M01_04 : 4 opportunités · inchangé · 3 s · 2.3 Go
2026-12-02 06:56:21    M01_07 : 3 opportunités · rapport et opportunités · 15 s · 2.8 Go
2026-12-02 06:56:27    M01_14 : 12 opportunités · inchangé · 6 s · 2.8 Go
2026-12-02 06:56:44    M01_15 : 0 opportunités · rapport et opportunités · 17 s · 2.8 Go
2026-12-02 06:56:59    M01_16 : 6 opportunités · inchangé · 15 s · 2.8 Go
2026-12-02 06:57:05    M01_17 : 11 opportunités · inchangé · 6 s · 2.8 Go
2026-12-02 06:57:11    M01_21 : 17 opportunités · inchangé · 6 s · 2.7 Go
2026-12-02 06:57:24    M01_24 : 1 opportunités · inchangé · 14 s · 2.7 Go
2026-12-02 06:57:30    M01_25 : 3 opportunités · inchangé · 6 s · 2.8 Go
2026-12-02 06:57:36    M01_26 : 8 opportunités · inchangé · 6 s · 2.8 Go
2026-12-02 06:57:42    M01_27 : 4 opportunités · inchangé · 6 s · 2.9 Go
2026-12-02 06:57:49    M01_35 : 27 opportunités · inchangé · 7 s · 2.8 Go
2026-12-02 06:57:57    M01_38 : 16 opportunités · inchangé · 8 s · 2.9 Go
2026-12-02 06:58:10    M01_39 : 6 opportunités · inchangé · 13 s · 2.9 Go
2026-12-02 06:58:16    M01_42 : 10 opportunités · inchangé · 6 s · 2.8 Go
2026-12-02 06:58:33    M01_43 : 1 opportunités · rapport et opportunités · 17 s · 2.7 Go
2026-12-02 06:58:38    M01_58 : 6 opportunités · inchangé · 5 s · 2.8 Go
2026-12-02 06:58:49    M01_59 : 59 opportunités · rapport et opportunités · 12 s · 2.8 Go
2026-12-02 06:58:55    M01_63 : 6 opportunités · inchangé · 6 s · 2.7 Go
2026-12-02 06:59:06    M01_69 : 43 opportunités · opportunités · 11 s · 3.0 Go
2026-12-02 06:59:18    M01_70 : 2 opportunités · inchangé · 12 s · 2.9 Go
2026-12-02 06:59:24    M01_71 : 6 opportunités · inchangé · 6 s · 2.8 Go
2026-12-02 06:59:31    M01_73 : 30 opportunités · inchangé · 7 s · 3.0 Go
2026-12-02 06:59:39    M01_74 : 17 opportunités · rapport et opportunités · 8 s · 2.8 Go
2026-12-02 06:59:55    M01_75 : 65 opportunités · rapport et opportunités · 17 s · 2.6 Go
```
