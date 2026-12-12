# Serveur du moteur V2

Mis à jour le 12/12/2026 à 07:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : demandes des clients non traitées depuis plus de 15 min

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-12 06:29:05  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-11 07:45:37  OK, 777 avis collectés, 405 couples recalculés, 118 republiés en 75.6 min |
| Passe DECP hebdomadaire | 2026-12-12 04:50:29  Passe hebdomadaire DECP 2026-12-12_decp : terminée en 110.4 min, mémoire max 4846 Mo ; 405 couples recalculés, 1 bloqués par la garde (C712_59) ; 387 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-11 07:50:43  Contrôle du 11/12 : vert — 405 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 1.43 Go sur 7.6 · charge 1.48 · disque 39.5 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : +0.6 point(s) par semaine · 80 % dans **67.5 semaine(s)**

```
Mesure du 2026-12-12 05:45 :
  entrepot/sources                            3.61 Go
  entrepot/decp                               2.14 Go
  entrepot/boamp                              1.43 Go
  entrepot/passes                             1.37 Go
  entrepot/execution                          0.82 Go
  production/controles                        0.79 Go
  parallele                                   0.35 Go
  production/publies                          0.28 Go
  entrepot/marche                             0.26 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.20 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  entrepot/tmp                                   3 Mo
  production/(fichiers)                          3 Mo
  entrepot/avis                                  3 Mo
  entrepot/mesures.jsonl                         3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
Croissance par dossier (depuis 2026-12-05, 7.0 j), en Go par semaine :
  entrepot/passes                               +0.07
  entrepot/decp                                 +0.03
  entrepot/execution                            +0.02
  production/controles                          +0.02
  entrepot/boamp                                +0.01
  entrepot/sources                              +0.01
Dernière purge (2026-12-12 05:45) : faite, 0 élément(s), 0.0 Go libérés
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 11/12 07:45 | 777 | 405 | 118 | 0 | 75.6 min |
| 10/12 07:45 | 690 | 401 | 125 | 0 | 75.7 min |
| 09/12 08:01 | 253 | 397 | 119 | 0 | 75.7 min |
| 08/12 07:44 | 632 | 396 | 147 | 0 | 74.4 min |
| 07/12 07:43 | 299 | 392 | 75 | 0 | 73.7 min |
| 06/12 07:38 | 572 | 383 | 127 | 0 | 68.5 min |
| 05/12 07:37 | 433 | 381 | 59 | 0 | 67.7 min |
| 04/12 07:36 | 745 | 378 | 109 | 0 | 66.2 min |
| 03/12 07:34 | 712 | 376 | 123 | 0 | 64.2 min |
| 02/12 07:31 | 604 | 367 | 102 | 0 | 61.8 min |

### Passes DECP hebdomadaires

| Passe | Durée des couples | Mémoire max |
|---|---:|---:|
| 2026-12-12_decp | 78.0 min | 4846 Mo |
| 2026-12-05_decp | 69.7 min | 3202 Mo |
| 2026-11-28_decp | 83.1 min | 7513 Mo |
| 2026-11-21_decp | 59.9 min | 2890 Mo |
| 2026-11-14_decp | 50.5 min | 2828 Mo |
| 2026-11-07_decp | 55.7 min | 2686 Mo |

### Demandes des clients aujourd'hui

Aucune pour l'instant.

### Contrôles quotidiens (14 derniers)

```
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
2026-12-09 08:06  Contrôle du 09/12 : vert — 401 couples identiques au site ; tâches à l'heure, site à jour
2026-12-10 07:50  Contrôle du 10/12 : vert — 401 couples identiques au site ; tâches à l'heure, site à jour
2026-12-11 07:50  Contrôle du 11/12 : vert — 405 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Sun 2026-12-13 05:45:00 CET    22h Sat 2026-12-12 05:45:03 CET 1h 14min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-19 03:00:00 CET 6 days Sat 2026-12-12 03:00:03 CET 3h 59min ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Sat 2026-12-12 06:30:03 CET    29min ago tenderhit-collecte.timer tenderhit-collecte.service
-                                - Sat 2026-12-12 07:00:00 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Sat 2026-12-12 07:00:00 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-12 06:53:35    C772_73 : 2 opportunités · inchangé · 3 s · 2.0 Go
2026-12-12 06:53:39    C772_74 : 3 opportunités · inchangé · 3 s · 2.3 Go
2026-12-12 06:53:45    C772_76 : 0 opportunités · inchangé · 6 s · 2.3 Go
2026-12-12 06:53:49    C772_83 : 7 opportunités · inchangé · 4 s · 2.2 Go
2026-12-12 06:53:55    C772_89 : 0 opportunités · rapport et opportunités · 6 s · 2.2 Go
2026-12-12 06:54:03    C772_90 : 0 opportunités · rapport et opportunités · 8 s · 2.0 Go
2026-12-12 06:54:07    C772_93 : 2 opportunités · inchangé · 4 s · 2.2 Go
2026-12-12 06:56:00    C772_FR : 197 opportunités · rapport et opportunités · 113 s · 1.6 Go
2026-12-12 06:56:06    C794_40 : 0 opportunités · inchangé · 6 s · 2.0 Go
2026-12-12 06:56:21    C794_FR : 105 opportunités · rapport et opportunités · 1 identifiant DECP raccourci · 16 s · 1.9 Go
2026-12-12 06:56:26    C805_34 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-12 06:56:30    C805_94 : 1 opportunités · inchangé · 4 s · 2.3 Go
2026-12-12 06:56:36    C923_07 : 0 opportunités · inchangé · 6 s · 1.9 Go
2026-12-12 06:56:42    C923_11 : 0 opportunités · inchangé · 6 s · 2.2 Go
2026-12-12 06:56:48    C923_13 : 2 opportunités · inchangé · 6 s · 2.1 Go
2026-12-12 06:56:52    C923_30 : 1 opportunités · inchangé · 4 s · 2.2 Go
2026-12-12 06:56:56    C923_34 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-12 06:57:02    C923_75 : 4 opportunités · inchangé · 6 s · 2.2 Go
2026-12-12 06:57:05    C923_77 : 0 opportunités · inchangé · 4 s · 2.2 Go
2026-12-12 06:57:14    C923_78 : 1 opportunités · inchangé · 8 s · 2.2 Go
2026-12-12 06:57:22    C923_84 : 4 opportunités · inchangé · 9 s · 2.2 Go
2026-12-12 06:57:26    C923_91 : 0 opportunités · inchangé · 4 s · 2.2 Go
2026-12-12 06:57:31    C923_92 : 1 opportunités · inchangé · 4 s · 2.2 Go
2026-12-12 06:57:35    C923_93 : 1 opportunités · inchangé · 4 s · 2.2 Go
2026-12-12 06:57:38    C923_94 : 0 opportunités · inchangé · 4 s · 2.2 Go
2026-12-12 06:57:42    C923_95 : 0 opportunités · inchangé · 4 s · 2.0 Go
2026-12-12 06:57:46    M01_01 : 5 opportunités · inchangé · 3 s · 2.5 Go
2026-12-12 06:58:01    M01_03 : 5 opportunités · inchangé · 15 s · 3.0 Go
2026-12-12 06:58:04    M01_04 : 4 opportunités · inchangé · 3 s · 2.4 Go
2026-12-12 06:58:19    M01_07 : 3 opportunités · inchangé · 15 s · 2.9 Go
2026-12-12 06:58:26    M01_14 : 12 opportunités · inchangé · 7 s · 2.9 Go
2026-12-12 06:58:43    M01_15 : 0 opportunités · inchangé · 17 s · 2.8 Go
2026-12-12 06:59:00    M01_16 : 4 opportunités · rapport et opportunités · 17 s · 3.0 Go
2026-12-12 06:59:06    M01_17 : 11 opportunités · inchangé · 6 s · 2.9 Go
2026-12-12 06:59:12    M01_21 : 17 opportunités · inchangé · 6 s · 2.9 Go
2026-12-12 06:59:28    M01_24 : 1 opportunités · rapport et opportunités · 16 s · 3.0 Go
2026-12-12 06:59:34    M01_25 : 4 opportunités · inchangé · 6 s · 2.8 Go
2026-12-12 06:59:40    M01_26 : 8 opportunités · inchangé · 6 s · 2.9 Go
2026-12-12 06:59:46    M01_27 : 4 opportunités · inchangé · 6 s · 2.7 Go
2026-12-12 06:59:55    M01_31 : 18 opportunités · inchangé · 8 s · 3.1 Go
```
