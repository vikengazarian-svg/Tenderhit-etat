# Serveur du moteur V2

Mis à jour le 10/12/2026 à 06:00 · publication : **EN SERVICE (publie sur le site)**

## 🟢 **Tout va bien**

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-10 05:59:05  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-09 08:01:09  OK, 253 avis collectés, 397 couples recalculés, 119 republiés en 75.7 min |
| Passe DECP hebdomadaire | 2026-12-05 04:48:09  Passe hebdomadaire DECP 2026-12-05_decp : terminée en 108.1 min, mémoire max 5871 Mo ; 381 couples recalculés, 0 bloqués par la garde ; 361 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-09 08:06:32  Contrôle du 09/12 : vert — 401 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.45 Go sur 7.6 · charge 0.03 · disque 39.2 % · échange 0.0 Go

## Disque

Rythme des 14 derniers jours : +1.1 point(s) par semaine · 80 % dans **37.1 semaine(s)**

```
Mesure du 2026-12-10 05:45 :
  entrepot/sources                            3.60 Go
  entrepot/decp                               2.12 Go
  entrepot/boamp                              1.43 Go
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
  entrepot/sources_temoin.jsonl                  0 Mo
  production/rejeu                               0 Mo
Croissance par dossier (depuis 2026-12-03, 7.0 j), en Go par semaine :
  entrepot/execution                            +0.05
  entrepot/passes                               +0.05
  entrepot/decp                                 +0.03
  production/controles                          +0.03
  entrepot/sources                              +0.02
  production/publies                            +0.02
Dernière purge (2026-12-10 05:45) : faite, 3 élément(s), 0.26 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.26 Go) · tmp 1 (0.0 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 09/12 08:01 | 253 | 397 | 119 | 0 | 75.7 min |
| 08/12 07:44 | 632 | 396 | 147 | 0 | 74.4 min |
| 07/12 07:43 | 299 | 392 | 75 | 0 | 73.7 min |
| 06/12 07:38 | 572 | 383 | 127 | 0 | 68.5 min |
| 05/12 07:37 | 433 | 381 | 59 | 0 | 67.7 min |
| 04/12 07:36 | 745 | 378 | 109 | 0 | 66.2 min |
| 03/12 07:34 | 712 | 376 | 123 | 0 | 64.2 min |
| 02/12 07:31 | 604 | 367 | 102 | 0 | 61.8 min |
| 01/12 07:56 | 336 | 370 | 370 | 0 | 86.5 min |
| 30/11 07:51 | 284 | 366 | 68 | 0 | 81.8 min |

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
2026-12-09 08:06  Contrôle du 09/12 : vert — 401 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                             LEFT LAST                           PASSED UNIT                     ACTIVATES
Thu 2026-12-10 06:30:00 CET     29min Wed 2026-12-09 06:30:01 CET         - tenderhit-collecte.timer tenderhit-collecte.service
Fri 2026-12-11 05:45:00 CET       23h Thu 2026-12-10 05:45:03 CET 15min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-12 03:00:00 CET 1 day 20h Sat 2026-12-05 03:00:01 CET         - tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                   - Thu 2026-12-10 06:00:01 CET    1s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                   - Thu 2026-12-10 06:00:01 CET    1s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-09 07:48:15    M33_42 : 4 opportunités · rapport et opportunités · 7 s · 2.4 Go
2026-12-09 07:48:22    M33_50 : 6 opportunités · inchangé · 7 s · 2.4 Go
2026-12-09 07:48:29    M33_61 : 1 opportunités · rapport et opportunités · 7 s · 2.3 Go
2026-12-09 07:48:40    M33_69 : 12 opportunités · rapport et opportunités · 11 s · 2.3 Go
2026-12-09 07:48:46    M33_71 : 6 opportunités · inchangé · 7 s · 2.4 Go
2026-12-09 07:48:55    M33_76 : 12 opportunités · rapport et opportunités · 9 s · 2.3 Go
2026-12-09 07:49:03    M33_85 : 5 opportunités · inchangé · 7 s · 2.5 Go
2026-12-09 07:53:19    M33_FR : 476 opportunités · rapport et opportunités · 256 s · 2.5 Go
2026-12-09 07:53:31    M34_33 : 21 opportunités · rapport et opportunités · 12 s · 2.3 Go
2026-12-09 07:53:41    M37_13 : 9 opportunités · rapport et opportunités · 11 s · 2.3 Go
2026-12-09 07:53:48    M37_17 : 8 opportunités · inchangé · 7 s · 2.3 Go
2026-12-09 07:53:59    M37_33 : 16 opportunités · rapport et opportunités · 11 s · 2.3 Go
2026-12-09 07:54:06    M37_63 : 8 opportunités · inchangé · 7 s · 2.4 Go
2026-12-09 07:54:19    M37_75 : 21 opportunités · rapport et opportunités · 13 s · 2.2 Go
2026-12-09 07:54:32    M39_13 : 8 opportunités · rapport et opportunités · 13 s · 2.5 Go
2026-12-09 07:54:43    M40_05 : 0 opportunités · rapport et opportunités · 11 s · 2.3 Go
2026-12-09 07:54:51    M40_76 : 2 opportunités · rapport et opportunités · 8 s · 2.2 Go
2026-12-09 07:55:06    M44_01 : 0 opportunités · rapport et opportunités · 14 s · 2.3 Go
2026-12-09 07:55:14    M44_69 : 0 opportunités · rapport et opportunités · 8 s · 2.2 Go
2026-12-09 07:55:23    P1005_14 : 2 opportunités · inchangé · 9 s · 2.5 Go
2026-12-09 07:55:34    P1005_22 : 9 opportunités · rapport et opportunités · 10 s · 2.2 Go
2026-12-09 07:55:43    P1005_27 : 2 opportunités · rapport et opportunités · 9 s · 2.3 Go
2026-12-09 07:55:53    P1005_29 : 8 opportunités · rapport et opportunités · 10 s · 2.4 Go
2026-12-09 07:56:06    P1005_35 : 15 opportunités · rapport et opportunités · 13 s · 2.3 Go
2026-12-09 07:56:17    P1005_56 : 8 opportunités · rapport et opportunités · 11 s · 2.4 Go
2026-12-09 07:56:33    P1005_59 : 17 opportunités · inchangé · 16 s · 2.0 Go
2026-12-09 07:56:42    P1005_60 : 3 opportunités · inchangé · 9 s · 2.4 Go
2026-12-09 07:57:07    P1005_75 : 42 opportunités · rapport et opportunités · 25 s · 2.1 Go
2026-12-09 07:57:18    P1005_76 : 5 opportunités · inchangé · 11 s · 2.4 Go
2026-12-09 07:57:27    P1005_80 : 3 opportunités · inchangé · 9 s · 2.3 Go
2026-12-09 07:57:40    P1005_93 : 15 opportunités · inchangé · 13 s · 2.1 Go
2026-12-09 07:58:44    P1006_01 : 0 opportunités · inchangé · 63 s · 5.2 Go
2026-12-09 07:59:55    P1006_69 : 0 opportunités · inchangé · 71 s · 5.4 Go
2026-12-09 08:01:06    P1007_38 : 16 opportunités · inchangé · 71 s · 4.8 Go
2026-12-09 08:01:06    mémoire par couple : pic 5.4 Go sur P1006_69 · puis P1006_01 5.2 Go, P1007_38 4.8 Go, M01_83 3.1 Go, M01_38 3.1 Go
2026-12-09 08:01:06    marché précédent : 140 appel(s) d'offres calculé(s) aujourd'hui, 5034 déjà en mémoire
2026-12-09 08:01:09    contrats des chaînes : 58 envoyé(s), 96 retiré(s), 3383 cité(s) au total
2026-12-09 08:01:09  OK, 253 avis collectés, 397 couples recalculés, 119 republiés en 75.7 min
2026-12-09 08:06:32  Contrôle du 09/12 : vert — 401 couples identiques au site ; tâches à l'heure, site à jour
2026-12-10 05:45:03  purge du disque faite : 3 élément(s), 0.26 Go libérés — fusions 1 (0.0 Go), photographies_controle 1 (0.26 Go), tmp 1 (0.0 Go)
```
