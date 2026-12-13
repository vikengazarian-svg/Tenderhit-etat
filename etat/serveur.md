# Serveur du moteur V2

Mis à jour le 13/12/2026 à 06:00 · publication : **EN SERVICE (publie sur le site)**

## 🟢 **Tout va bien**

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-13 05:59:06  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-12 07:44:50  OK, 469 avis collectés, 405 couples recalculés, 77 republiés en 74.8 min |
| Passe DECP hebdomadaire | 2026-12-12 04:50:29  Passe hebdomadaire DECP 2026-12-12_decp : terminée en 110.4 min, mémoire max 4846 Mo ; 405 couples recalculés, 1 bloqués par la garde (C712_59) ; 387 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-12 07:49:54  Contrôle du 12/12 : vert — 405 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.49 Go sur 7.6 · charge 0.00 · disque 39.5 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : +0.4 point(s) par semaine · 80 % dans **101.2 semaine(s)**

```
Mesure du 2026-12-13 05:45 :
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
  production/(fichiers)                          3 Mo
  entrepot/avis                                  3 Mo
  entrepot/mesures.jsonl                         3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
  production/rejeu                               0 Mo
Croissance par dossier (depuis 2026-12-06, 7.0 j), en Go par semaine :
  entrepot/passes                               +0.07
  entrepot/decp                                 +0.03
  entrepot/execution                            +0.02
  entrepot/boamp                                +0.01
  entrepot/sources                              +0.01
  production/controles                          +0.01
Dernière purge (2026-12-13 05:45) : faite, 3 élément(s), 0.27 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.26 Go) · tmp 1 (0.0 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 12/12 07:44 | 469 | 405 | 77 | 0 | 74.8 min |
| 11/12 07:45 | 777 | 405 | 118 | 0 | 75.6 min |
| 10/12 07:45 | 690 | 401 | 125 | 0 | 75.7 min |
| 09/12 08:01 | 253 | 397 | 119 | 0 | 75.7 min |
| 08/12 07:44 | 632 | 396 | 147 | 0 | 74.4 min |
| 07/12 07:43 | 299 | 392 | 75 | 0 | 73.7 min |
| 06/12 07:38 | 572 | 383 | 127 | 0 | 68.5 min |
| 05/12 07:37 | 433 | 381 | 59 | 0 | 67.7 min |
| 04/12 07:36 | 745 | 378 | 109 | 0 | 66.2 min |
| 03/12 07:34 | 712 | 376 | 123 | 0 | 64.2 min |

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
2026-12-12 07:49  Contrôle du 12/12 : vert — 405 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Sun 2026-12-13 06:30:00 CET  29min Sat 2026-12-12 06:30:03 CET      23h ago tenderhit-collecte.timer tenderhit-collecte.service
Mon 2026-12-14 05:45:00 CET    23h Sun 2026-12-13 05:45:03 CET    15min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-19 03:00:00 CET 5 days Sat 2026-12-12 03:00:03 CET 1 day 3h ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Sun 2026-12-13 06:00:03 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Sun 2026-12-13 06:00:03 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-12 07:32:10    M33_42 : 4 opportunités · inchangé · 7 s · 2.3 Go
2026-12-12 07:32:17    M33_50 : 5 opportunités · inchangé · 7 s · 2.3 Go
2026-12-12 07:32:22    M33_61 : 1 opportunités · inchangé · 6 s · 2.4 Go
2026-12-12 07:32:32    M33_69 : 13 opportunités · inchangé · 10 s · 2.3 Go
2026-12-12 07:32:40    M33_71 : 6 opportunités · rapport et opportunités · 8 s · 2.4 Go
2026-12-12 07:32:48    M33_76 : 10 opportunités · inchangé · 8 s · 2.4 Go
2026-12-12 07:32:56    M33_85 : 5 opportunités · inchangé · 7 s · 2.3 Go
2026-12-12 07:37:08    M33_FR : 484 opportunités · rapport et opportunités · 252 s · 2.5 Go
2026-12-12 07:37:19    M34_33 : 24 opportunités · rapport et opportunités · 11 s · 2.4 Go
2026-12-12 07:37:31    M37_13 : 10 opportunités · rapport et opportunités · 11 s · 2.4 Go
2026-12-12 07:37:37    M37_17 : 16 opportunités · inchangé · 7 s · 2.4 Go
2026-12-12 07:37:48    M37_33 : 17 opportunités · rapport et opportunités · 11 s · 2.3 Go
2026-12-12 07:37:54    M37_63 : 8 opportunités · inchangé · 6 s · 2.3 Go
2026-12-12 07:38:07    M37_75 : 24 opportunités · rapport et opportunités · 13 s · 2.3 Go
2026-12-12 07:38:22    M39_13 : 11 opportunités · rapport et opportunités · 15 s · 2.8 Go
2026-12-12 07:38:32    M40_05 : 0 opportunités · inchangé · 11 s · 2.3 Go
2026-12-12 07:38:39    M40_76 : 2 opportunités · inchangé · 7 s · 2.2 Go
2026-12-12 07:38:52    M44_01 : 0 opportunités · inchangé · 14 s · 2.3 Go
2026-12-12 07:39:00    M44_69 : 0 opportunités · inchangé · 7 s · 2.3 Go
2026-12-12 07:39:10    P1005_14 : 1 opportunités · rapport et opportunités · 10 s · 2.5 Go
2026-12-12 07:39:20    P1005_22 : 11 opportunités · rapport et opportunités · 10 s · 2.2 Go
2026-12-12 07:39:28    P1005_27 : 1 opportunités · inchangé · 8 s · 2.6 Go
2026-12-12 07:39:38    P1005_29 : 10 opportunités · rapport et opportunités · 10 s · 2.5 Go
2026-12-12 07:39:49    P1005_35 : 16 opportunités · inchangé · 11 s · 2.3 Go
2026-12-12 07:39:58    P1005_56 : 7 opportunités · inchangé · 9 s · 2.5 Go
2026-12-12 07:40:14    P1005_59 : 17 opportunités · inchangé · 16 s · 2.1 Go
2026-12-12 07:40:23    P1005_60 : 3 opportunités · inchangé · 9 s · 2.5 Go
2026-12-12 07:40:47    P1005_75 : 41 opportunités · inchangé · 24 s · 2.1 Go
2026-12-12 07:40:58    P1005_76 : 6 opportunités · inchangé · 11 s · 2.4 Go
2026-12-12 07:41:07    P1005_80 : 3 opportunités · inchangé · 9 s · 2.5 Go
2026-12-12 07:41:20    P1005_93 : 15 opportunités · inchangé · 13 s · 2.1 Go
2026-12-12 07:42:23    P1006_01 : 0 opportunités · inchangé · 64 s · 4.8 Go
2026-12-12 07:43:33    P1006_69 : 0 opportunités · inchangé · 69 s · 5.1 Go
2026-12-12 07:44:46    P1007_38 : 16 opportunités · inchangé · 73 s · 5.4 Go
2026-12-12 07:44:46    mémoire par couple : pic 5.4 Go sur P1007_38 · puis P1006_69 5.1 Go, P1006_01 4.8 Go, M01_77 3.1 Go, M01_31 3.1 Go
2026-12-12 07:44:46    marché précédent : 1310 appel(s) d'offres calculé(s) aujourd'hui, 3814 déjà en mémoire
2026-12-12 07:44:50    contrats des chaînes : 210 envoyé(s), 20 retiré(s), 3390 cité(s) au total
2026-12-12 07:44:50  OK, 469 avis collectés, 405 couples recalculés, 77 republiés en 74.8 min
2026-12-12 07:49:54  Contrôle du 12/12 : vert — 405 couples identiques au site ; tâches à l'heure, site à jour
2026-12-13 05:45:03  purge du disque faite : 3 élément(s), 0.27 Go libérés — fusions 1 (0.0 Go), photographies_controle 1 (0.26 Go), tmp 1 (0.0 Go)
```
