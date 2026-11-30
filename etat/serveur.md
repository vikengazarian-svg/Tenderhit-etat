# Serveur du moteur V2

Mis à jour le 30/11/2026 à 12:00 · publication : **EN SERVICE (publie sur le site)**

## 🟢 **Tout va bien**

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-11-30 11:59:03  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-11-30 07:51:50  OK, 284 avis collectés, 366 couples recalculés, 68 republiés en 81.8 min |
| Passe DECP hebdomadaire | 2026-11-28 05:03:36  Passe hebdomadaire DECP 2026-11-28_decp : terminée en 123.6 min, mémoire max 7513 Mo ; 365 couples recalculés, 1 bloqués par la garde (C712_59) ; 344 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-11-30 07:56:28  Contrôle du 30/11 : vert — 366 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.45 Go sur 7.6 · charge 0.20 · disque 39.3 % · échange 0.03 Go

## Disque

Rythme des 14 derniers jours : +1.1 point(s) par semaine · 80 % dans **38.8 semaine(s)**

```
Mesure du 2026-11-30 05:45 :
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
  entrepot/tmp                                   2 Mo
  entrepot/mesures.jsonl                         2 Mo
  production/rejeu                               0 Mo
Croissance par dossier (depuis 2026-11-23, 7.0 j), en Go par semaine :
  parallele                                     +0.35
  production/controles                          +0.27
  entrepot/contrats                             +0.19
  entrepot/decp                                 +0.04
  entrepot/passes                               +0.03
  entrepot/execution                            +0.02
Dernière purge (2026-11-30 05:45) : faite, 3 élément(s), 0.24 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.24 Go) · tmp 1 (0.0 Go)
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

- 11:58 : (édition 2026-11, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 9 s
- 11:58 : (édition 2026-11, 5 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 16 s
- 11:58 : (édition 2026-11, 5 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 9 s
- 11:58 : (édition 2026-11, 8 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 7 s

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
Tue 2026-12-01 05:45:00 CET    17h Mon 2026-11-30 05:45:01 CET       6h ago tenderhit-purge.timer    tenderhit-purge.service
Tue 2026-12-01 06:30:00 CET    18h Mon 2026-11-30 06:30:01 CET 5h 30min ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2026-12-05 03:00:00 CET 4 days Sat 2026-11-28 03:00:01 CET   2 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Mon 2026-11-30 12:00:01 CET       1s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Mon 2026-11-30 12:00:01 CET       1s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-11-30 07:39:00    M33_01 : 8 opportunités · inchangé · 5 s
2026-11-30 07:39:08    M33_14 : 7 opportunités · inchangé · 8 s
2026-11-30 07:39:15    M33_27 : 5 opportunités · inchangé · 7 s
2026-11-30 07:39:25    M33_38 : 8 opportunités · inchangé · 10 s
2026-11-30 07:39:34    M33_42 : 1 opportunités · rapport et opportunités · 9 s
2026-11-30 07:39:42    M33_50 : 4 opportunités · inchangé · 8 s
2026-11-30 07:39:48    M33_61 : 3 opportunités · inchangé · 7 s
2026-11-30 07:40:02    M33_69 : 10 opportunités · inchangé · 14 s
2026-11-30 07:40:11    M33_71 : 5 opportunités · rapport et opportunités · 9 s
2026-11-30 07:40:22    M33_76 : 14 opportunités · inchangé · 10 s
2026-11-30 07:40:29    M33_85 : 4 opportunités · inchangé · 7 s
2026-11-30 07:48:09    M33_FR : 514 opportunités · rapport et opportunités · 460 s
2026-11-30 07:48:21    M37_13 : 11 opportunités · rapport et opportunités · 11 s
2026-11-30 07:48:38    M39_13 : 13 opportunités · rapport et opportunités · 17 s
2026-11-30 07:48:49    M40_05 : 0 opportunités · rapport et opportunités · 12 s
2026-11-30 07:48:56    M40_76 : 1 opportunités · inchangé · 7 s
2026-11-30 07:49:07    P1005_14 : 2 opportunités · inchangé · 11 s
2026-11-30 07:49:18    P1005_22 : 6 opportunités · inchangé · 10 s
2026-11-30 07:49:26    P1005_27 : 1 opportunités · inchangé · 8 s
2026-11-30 07:49:36    P1005_29 : 6 opportunités · rapport et opportunités · 11 s
2026-11-30 07:49:52    P1005_35 : 17 opportunités · rapport et opportunités · 15 s
2026-11-30 07:50:03    P1005_56 : 10 opportunités · inchangé · 11 s
2026-11-30 07:50:22    P1005_59 : 18 opportunités · inchangé · 20 s
2026-11-30 07:50:32    P1005_60 : 2 opportunités · opportunités · 10 s
2026-11-30 07:51:08    P1005_75 : 40 opportunités · inchangé · 36 s
2026-11-30 07:51:22    P1005_76 : 6 opportunités · inchangé · 14 s
2026-11-30 07:51:32    P1005_80 : 2 opportunités · inchangé · 10 s
2026-11-30 07:51:46    P1005_93 : 12 opportunités · inchangé · 15 s
2026-11-30 07:51:49    contrats des chaînes : 15 envoyé(s), 8 retiré(s), 3141 cité(s) au total
2026-11-30 07:51:50  OK, 284 avis collectés, 366 couples recalculés, 68 republiés en 81.8 min
2026-11-30 07:56:28  Contrôle du 30/11 : vert — 366 couples identiques au site ; tâches à l'heure, site à jour
2026-11-30 11:58:04  C184_69 : demande en attente
2026-11-30 11:58:13    publié (édition 2026-11, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 9 s
2026-11-30 11:58:13  C184_85 : demande en attente
2026-11-30 11:58:28    publié (édition 2026-11, 5 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 16 s
2026-11-30 11:58:29  M21_69 : demande en attente
2026-11-30 11:58:38    publié (édition 2026-11, 5 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 9 s
2026-11-30 11:58:38  M21_85 : demande en attente
2026-11-30 11:58:45    publié (édition 2026-11, 8 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 7 s
2026-11-30 11:58:56  tables du marché : 2 activité(s) envoyée(s), 0 inchangée(s), 18529 lignes en 13 paquets
```
