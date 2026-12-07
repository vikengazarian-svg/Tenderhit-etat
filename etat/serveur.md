# Serveur du moteur V2

Mis à jour le 07/12/2026 à 07:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : demandes des clients non traitées depuis plus de 15 min

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-07 06:29:03  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-06 07:38:30  OK, 572 avis collectés, 383 couples recalculés, 127 republiés en 68.5 min |
| Passe DECP hebdomadaire | 2026-12-05 04:48:09  Passe hebdomadaire DECP 2026-12-05_decp : terminée en 108.1 min, mémoire max 5871 Mo ; 381 couples recalculés, 0 bloqués par la garde ; 361 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-06 07:43:24  Contrôle du 06/12 : vert — 383 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 1.2 Go sur 7.6 · charge 1.68 · disque 39.0 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : +1.1 point(s) par semaine · 80 % dans **37.3 semaine(s)**

```
Mesure du 2026-12-07 05:45 :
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
  entrepot/mesures.jsonl                         2 Mo
  entrepot/sirene                                2 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
  production/rejeu                               0 Mo
Croissance par dossier (depuis 2026-11-30, 7.0 j), en Go par semaine :
  entrepot/execution                            +0.07
  entrepot/passes                               +0.05
  entrepot/decp                                 +0.03
  production/publies                            +0.03
  entrepot/sources                              +0.02
  entrepot/boamp                                +0.01
Dernière purge (2026-12-07 05:45) : faite, 4 élément(s), 0.26 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.26 Go) · tmp 2 (0.0 Go)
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

Aucune pour l'instant.

### Contrôles quotidiens (14 derniers)

```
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
2026-12-06 07:43  Contrôle du 06/12 : vert — 383 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Tue 2026-12-08 05:45:00 CET    22h Mon 2026-12-07 05:45:01 CET 1h 15min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-12 03:00:00 CET 4 days Sat 2026-12-05 03:00:01 CET   2 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Mon 2026-12-07 06:30:01 CET    30min ago tenderhit-collecte.timer tenderhit-collecte.service
-                                - Mon 2026-12-07 07:00:00 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Mon 2026-12-07 07:00:00 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-07 06:53:37    C772_69 : 2 opportunités · inchangé · 4 s · 2.2 Go
2026-12-07 06:53:44    C772_70 : 1 opportunités · rapport et opportunités · 6 s · 2.1 Go
2026-12-07 06:53:51    C772_71 : 0 opportunités · rapport et opportunités · 7 s · 2.1 Go
2026-12-07 06:53:54    C772_73 : 2 opportunités · inchangé · 3 s · 2.0 Go
2026-12-07 06:53:57    C772_74 : 3 opportunités · inchangé · 4 s · 2.1 Go
2026-12-07 06:54:04    C772_76 : 0 opportunités · inchangé · 6 s · 2.1 Go
2026-12-07 06:54:07    C772_83 : 7 opportunités · inchangé · 4 s · 2.1 Go
2026-12-07 06:54:14    C772_89 : 0 opportunités · rapport et opportunités · 7 s · 2.0 Go
2026-12-07 06:54:20    C772_90 : 0 opportunités · rapport et opportunités · 6 s · 2.0 Go
2026-12-07 06:54:24    C772_93 : 3 opportunités · inchangé · 4 s · 2.2 Go
2026-12-07 06:56:19    C772_FR : 195 opportunités · rapport et opportunités · 115 s · 1.7 Go
2026-12-07 06:56:35    C794_FR : 94 opportunités · rapport et opportunités · 1 identifiant DECP raccourci · 16 s · 1.7 Go
2026-12-07 06:56:40    C805_34 : 0 opportunités · inchangé · 4 s · 2.2 Go
2026-12-07 06:56:44    C805_94 : 1 opportunités · inchangé · 4 s · 2.3 Go
2026-12-07 06:56:50    C923_07 : 0 opportunités · inchangé · 6 s · 1.9 Go
2026-12-07 06:56:56    C923_11 : 0 opportunités · inchangé · 6 s · 2.2 Go
2026-12-07 06:57:03    C923_13 : 2 opportunités · inchangé · 6 s · 2.1 Go
2026-12-07 06:57:06    C923_30 : 1 opportunités · inchangé · 4 s · 2.1 Go
2026-12-07 06:57:10    C923_34 : 0 opportunités · inchangé · 4 s · 2.1 Go
2026-12-07 06:57:16    C923_75 : 3 opportunités · inchangé · 6 s · 2.0 Go
2026-12-07 06:57:20    C923_77 : 0 opportunités · inchangé · 4 s · 2.2 Go
2026-12-07 06:57:28    C923_78 : 1 opportunités · inchangé · 8 s · 2.2 Go
2026-12-07 06:57:37    C923_84 : 4 opportunités · inchangé · 9 s · 2.0 Go
2026-12-07 06:57:41    C923_91 : 0 opportunités · inchangé · 4 s · 2.2 Go
2026-12-07 06:57:45    C923_92 : 1 opportunités · inchangé · 4 s · 2.1 Go
2026-12-07 06:57:49    C923_93 : 1 opportunités · inchangé · 4 s · 2.1 Go
2026-12-07 06:57:53    C923_94 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-07 06:57:57    C923_95 : 0 opportunités · inchangé · 4 s · 2.2 Go
2026-12-07 06:58:00    M01_01 : 5 opportunités · inchangé · 3 s · 2.4 Go
2026-12-07 06:58:16    M01_03 : 6 opportunités · rapport et opportunités · 16 s · 2.7 Go
2026-12-07 06:58:19    M01_04 : 4 opportunités · inchangé · 3 s · 2.4 Go
2026-12-07 06:58:35    M01_07 : 3 opportunités · rapport et opportunités · 16 s · 2.9 Go
2026-12-07 06:58:42    M01_14 : 12 opportunités · inchangé · 7 s · 2.9 Go
2026-12-07 06:59:00    M01_15 : 0 opportunités · rapport et opportunités · 18 s · 2.8 Go
2026-12-07 06:59:16    M01_16 : 6 opportunités · rapport et opportunités · 16 s · 2.8 Go
2026-12-07 06:59:22    M01_17 : 11 opportunités · inchangé · 6 s · 3.0 Go
2026-12-07 06:59:28    M01_21 : 18 opportunités · inchangé · 6 s · 2.8 Go
2026-12-07 06:59:44    M01_24 : 1 opportunités · rapport et opportunités · 16 s · 2.8 Go
2026-12-07 06:59:50    M01_25 : 4 opportunités · inchangé · 6 s · 2.9 Go
2026-12-07 06:59:56    M01_26 : 8 opportunités · inchangé · 6 s · 3.0 Go
```
