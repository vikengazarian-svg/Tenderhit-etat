# Serveur du moteur V2

Mis à jour le 03/12/2026 à 07:36 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : demandes des clients non traitées depuis plus de 15 min

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-03 06:29:03  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-03 07:34:12  OK, 712 avis collectés, 376 couples recalculés, 123 republiés en 64.2 min |
| Passe DECP hebdomadaire | 2026-11-28 05:03:36  Passe hebdomadaire DECP 2026-11-28_decp : terminée en 123.6 min, mémoire max 7513 Mo ; 365 couples recalculés, 1 bloqués par la garde (C712_59) ; 344 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-02 07:36:35  Contrôle du 02/12 : vert — 370 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.75 Go sur 7.6 · charge 0.37 · disque 38.9 % · échange 0.02 Go

## Disque

Rythme des 14 derniers jours : +0.9 point(s) par semaine · 80 % dans **43.3 semaine(s)**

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
| 03/12 07:34 | 712 | 376 | 123 | 0 | 64.2 min |
| 02/12 07:31 | 604 | 367 | 102 | 0 | 61.8 min |
| 01/12 07:56 | 336 | 370 | 370 | 0 | 86.5 min |
| 30/11 07:51 | 284 | 366 | 68 | 0 | 81.8 min |
| 29/11 07:52 | 570 | 365 | 86 | 0 | 82.3 min |
| 28/11 07:52 | 449 | 365 | 50 | 0 | 82.1 min |
| 27/11 07:54 | 749 | 365 | 257 | 0 | 84.2 min |
| 26/11 07:31 | 719 | 365 | 101 | 0 | 61.2 min |
| 25/11 07:30 | 584 | 363 | 113 | 0 | 60.4 min |
| 24/11 07:30 | 586 | 363 | 114 | 0 | 60.2 min |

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
Fri 2026-12-04 05:45:00 CET       22h Thu 2026-12-03 05:45:01 CET 1h 51min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-05 03:00:00 CET 1 day 19h Sat 2026-11-28 03:00:01 CET   5 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                   - Thu 2026-12-03 06:30:01 CET  1h 6min ago tenderhit-collecte.timer tenderhit-collecte.service
-                                   - Thu 2026-12-03 07:36:00 CET       1s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                   - Thu 2026-12-03 07:36:00 CET       1s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-03 07:24:08    M29_73 : 0 opportunités · rapport et opportunités · 16 s · 2.0 Go
2026-12-03 07:24:25    M29_74 : 0 opportunités · rapport et opportunités · 17 s · 2.1 Go
2026-12-03 07:24:39    M29_83 : 1 opportunités · rapport et opportunités · 14 s · 2.1 Go
2026-12-03 07:25:02    M29_93 : 2 opportunités · rapport et opportunités · 22 s · 2.2 Go
2026-12-03 07:25:11    M30_13 : 5 opportunités · rapport et opportunités · 9 s · 2.2 Go
2026-12-03 07:25:19    M30_44 : 6 opportunités · inchangé · 8 s · 2.2 Go
2026-12-03 07:25:28    M30_69 : 10 opportunités · inchangé · 9 s · 2.2 Go
2026-12-03 07:25:36    M30_85 : 8 opportunités · rapport et opportunités · 8 s · 2.1 Go
2026-12-03 07:25:41    M33_01 : 8 opportunités · rapport et opportunités · 4 s · 1.5 Go
2026-12-03 07:25:48    M33_14 : 8 opportunités · inchangé · 7 s · 2.2 Go
2026-12-03 07:25:54    M33_27 : 4 opportunités · inchangé · 6 s · 2.2 Go
2026-12-03 07:26:01    M33_38 : 8 opportunités · inchangé · 7 s · 2.2 Go
2026-12-03 07:26:07    M33_42 : 2 opportunités · inchangé · 6 s · 2.2 Go
2026-12-03 07:26:14    M33_50 : 5 opportunités · inchangé · 6 s · 2.2 Go
2026-12-03 07:26:19    M33_61 : 2 opportunités · inchangé · 6 s · 2.1 Go
2026-12-03 07:26:29    M33_69 : 12 opportunités · inchangé · 10 s · 2.4 Go
2026-12-03 07:26:37    M33_71 : 6 opportunités · rapport et opportunités · 8 s · 2.2 Go
2026-12-03 07:26:45    M33_76 : 11 opportunités · rapport et opportunités · 9 s · 2.2 Go
2026-12-03 07:26:54    M33_85 : 4 opportunités · rapport et opportunités · 8 s · 2.2 Go
2026-12-03 07:31:06    M33_FR : 498 opportunités · rapport et opportunités · 253 s · 2.5 Go
2026-12-03 07:31:17    M37_13 : 11 opportunités · rapport et opportunités · 10 s · 2.2 Go
2026-12-03 07:31:30    M39_13 : 13 opportunités · rapport et opportunités · 13 s · 2.6 Go
2026-12-03 07:31:41    M40_05 : 0 opportunités · rapport et opportunités · 11 s · 2.2 Go
2026-12-03 07:31:47    M40_76 : 1 opportunités · inchangé · 6 s · 2.2 Go
2026-12-03 07:31:56    P1005_14 : 2 opportunités · inchangé · 9 s · 2.3 Go
2026-12-03 07:32:05    P1005_22 : 6 opportunités · inchangé · 9 s · 2.2 Go
2026-12-03 07:32:13    P1005_27 : 1 opportunités · inchangé · 8 s · 2.3 Go
2026-12-03 07:32:23    P1005_29 : 7 opportunités · rapport et opportunités · 10 s · 2.4 Go
2026-12-03 07:32:35    P1005_35 : 15 opportunités · rapport et opportunités · 12 s · 2.3 Go
2026-12-03 07:32:45    P1005_56 : 8 opportunités · rapport et opportunités · 10 s · 2.3 Go
2026-12-03 07:33:01    P1005_59 : 18 opportunités · rapport et opportunités · 17 s · 2.1 Go
2026-12-03 07:33:10    P1005_60 : 2 opportunités · inchangé · 9 s · 2.4 Go
2026-12-03 07:33:37    P1005_75 : 39 opportunités · rapport et opportunités · 26 s · 2.0 Go
2026-12-03 07:33:48    P1005_76 : 5 opportunités · inchangé · 11 s · 2.3 Go
2026-12-03 07:33:57    P1005_80 : 2 opportunités · inchangé · 9 s · 2.3 Go
2026-12-03 07:34:09    P1005_93 : 13 opportunités · inchangé · 13 s · 2.0 Go
2026-12-03 07:34:09    mémoire par couple : pic 3.2 Go sur M01_69 · puis M01_76 3.1 Go, M01_93 3.0 Go, M01_77 3.0 Go, M01_FR 3.0 Go
2026-12-03 07:34:09    marché précédent : 112 appel(s) d'offres calculé(s) aujourd'hui, 4190 déjà en mémoire
2026-12-03 07:34:12    contrats des chaînes : 243 envoyé(s), 15 retiré(s), 3361 cité(s) au total
2026-12-03 07:34:12  OK, 712 avis collectés, 376 couples recalculés, 123 republiés en 64.2 min
```
