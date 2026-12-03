# Serveur du moteur V2

Mis à jour le 03/12/2026 à 07:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : demandes des clients non traitées depuis plus de 15 min

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-03 06:29:03  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-02 07:31:48  OK, 604 avis collectés, 367 couples recalculés, 102 republiés en 61.8 min |
| Passe DECP hebdomadaire | 2026-11-28 05:03:36  Passe hebdomadaire DECP 2026-11-28_decp : terminée en 123.6 min, mémoire max 7513 Mo ; 365 couples recalculés, 1 bloqués par la garde (C712_59) ; 344 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-02 07:36:35  Contrôle du 02/12 : vert — 370 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 1.53 Go sur 7.6 · charge 1.46 · disque 38.6 % · échange 0.02 Go

## Disque

Rythme des 14 derniers jours : +1.1 point(s) par semaine · 80 % dans **39.4 semaine(s)**

```
Mesure du 2026-12-03 05:45 :
  entrepot/sources                            3.58 Go
  entrepot/decp                               2.09 Go
  entrepot/boamp                              1.41 Go
  entrepot/passes                             1.25 Go
  entrepot/execution                          0.77 Go
  production/controles                        0.76 Go
  parallele                                   0.35 Go
  production/publies                          0.26 Go
  entrepot/marche                             0.26 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.20 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  entrepot/avis                                  3 Mo
  production/(fichiers)                          3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/tmp                                   2 Mo
  entrepot/mesures.jsonl                         2 Mo
  production/rejeu                               0 Mo
Croissance par dossier (depuis 2026-11-26, 7.0 j), en Go par semaine :
  parallele                                     +0.35
  entrepot/contrats                             +0.20
  entrepot/execution                            +0.05
  entrepot/decp                                 +0.04
  production/controles                          +0.04
  entrepot/passes                               +0.03
Dernière purge (2026-12-03 05:45) : faite, 2 élément(s), 0.25 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.25 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 02/12 07:31 | 604 | 367 | 102 | 0 | 61.8 min |
| 01/12 07:56 | 336 | 370 | 370 | 0 | 86.5 min |
| 30/11 07:51 | 284 | 366 | 68 | 0 | 81.8 min |
| 29/11 07:52 | 570 | 365 | 86 | 0 | 82.3 min |
| 28/11 07:52 | 449 | 365 | 50 | 0 | 82.1 min |
| 27/11 07:54 | 749 | 365 | 257 | 0 | 84.2 min |
| 26/11 07:31 | 719 | 365 | 101 | 0 | 61.2 min |
| 25/11 07:30 | 584 | 363 | 113 | 0 | 60.4 min |
| 24/11 07:30 | 586 | 363 | 114 | 0 | 60.2 min |
| 23/11 07:28 | 254 | 355 | 30 | 0 | 58.0 min |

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
2026-12-02 07:36  Contrôle du 02/12 : vert — 370 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                             LEFT LAST                              PASSED UNIT                     ACTIVATES
Thu 2026-12-03 07:01:00 CET       57s Thu 2026-12-03 07:00:00 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
Fri 2026-12-04 05:45:00 CET       22h Thu 2026-12-03 05:45:01 CET 1h 15min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-05 03:00:00 CET 1 day 19h Sat 2026-11-28 03:00:01 CET   5 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                   - Thu 2026-12-03 06:30:01 CET    30min ago tenderhit-collecte.timer tenderhit-collecte.service
-                                   - Thu 2026-12-03 07:00:00 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-03 06:53:18    C772_83 : 7 opportunités · inchangé · 4 s · 2.1 Go
2026-12-03 06:53:23    C772_89 : 0 opportunités · inchangé · 5 s · 2.1 Go
2026-12-03 06:53:28    C772_90 : 0 opportunités · inchangé · 5 s · 2.1 Go
2026-12-03 06:53:31    C772_93 : 3 opportunités · inchangé · 4 s · 2.1 Go
2026-12-03 06:55:27    C772_FR : 193 opportunités · rapport et opportunités · 115 s · 1.6 Go
2026-12-03 06:55:42    C794_FR : 95 opportunités · rapport et opportunités · 1 identifiant DECP raccourci · 15 s · 1.7 Go
2026-12-03 06:55:46    C805_34 : 0 opportunités · inchangé · 4 s · 2.1 Go
2026-12-03 06:55:52    C805_94 : 7 opportunités · rapport et opportunités · 6 s · 2.2 Go
2026-12-03 06:55:57    C923_07 : 0 opportunités · inchangé · 5 s · 1.6 Go
2026-12-03 06:56:03    C923_11 : 0 opportunités · inchangé · 6 s · 2.1 Go
2026-12-03 06:56:09    C923_13 : 2 opportunités · inchangé · 6 s · 2.0 Go
2026-12-03 06:56:13    C923_30 : 1 opportunités · inchangé · 4 s · 2.0 Go
2026-12-03 06:56:17    C923_34 : 0 opportunités · inchangé · 4 s · 2.0 Go
2026-12-03 06:56:22    C923_75 : 4 opportunités · inchangé · 5 s · 2.1 Go
2026-12-03 06:56:26    C923_77 : 0 opportunités · inchangé · 4 s · 2.2 Go
2026-12-03 06:56:34    C923_78 : 1 opportunités · inchangé · 8 s · 2.1 Go
2026-12-03 06:56:45    C923_84 : 4 opportunités · rapport et opportunités · 10 s · 2.1 Go
2026-12-03 06:56:48    C923_91 : 0 opportunités · inchangé · 4 s · 2.1 Go
2026-12-03 06:56:52    C923_92 : 1 opportunités · inchangé · 4 s · 2.0 Go
2026-12-03 06:56:56    C923_93 : 1 opportunités · inchangé · 4 s · 2.1 Go
2026-12-03 06:57:00    C923_94 : 0 opportunités · inchangé · 4 s · 2.2 Go
2026-12-03 06:57:04    C923_95 : 0 opportunités · inchangé · 4 s · 2.1 Go
2026-12-03 06:57:07    M01_01 : 5 opportunités · inchangé · 3 s · 2.4 Go
2026-12-03 06:57:22    M01_03 : 6 opportunités · rapport et opportunités · 15 s · 2.7 Go
2026-12-03 06:57:25    M01_04 : 4 opportunités · opportunités · 3 s · 2.5 Go
2026-12-03 06:57:40    M01_07 : 3 opportunités · rapport et opportunités · 15 s · 2.6 Go
2026-12-03 06:57:46    M01_14 : 12 opportunités · inchangé · 6 s · 2.8 Go
2026-12-03 06:58:03    M01_15 : 0 opportunités · rapport et opportunités · 17 s · 2.7 Go
2026-12-03 06:58:19    M01_16 : 6 opportunités · rapport et opportunités · 15 s · 2.9 Go
2026-12-03 06:58:25    M01_17 : 11 opportunités · inchangé · 6 s · 2.9 Go
2026-12-03 06:58:31    M01_21 : 17 opportunités · inchangé · 6 s · 2.7 Go
2026-12-03 06:58:46    M01_24 : 1 opportunités · rapport et opportunités · 15 s · 2.7 Go
2026-12-03 06:58:52    M01_25 : 3 opportunités · inchangé · 6 s · 2.8 Go
2026-12-03 06:58:58    M01_26 : 8 opportunités · inchangé · 6 s · 2.6 Go
2026-12-03 06:59:04    M01_27 : 4 opportunités · inchangé · 6 s · 2.9 Go
2026-12-03 06:59:12    M01_35 : 28 opportunités · rapport et opportunités · 8 s · 2.7 Go
2026-12-03 06:59:20    M01_38 : 16 opportunités · inchangé · 8 s · 2.8 Go
2026-12-03 06:59:32    M01_39 : 6 opportunités · inchangé · 13 s · 2.8 Go
2026-12-03 06:59:40    M01_42 : 9 opportunités · rapport et opportunités · 7 s · 2.9 Go
2026-12-03 06:59:57    M01_43 : 1 opportunités · rapport et opportunités · 17 s · 2.8 Go
```
