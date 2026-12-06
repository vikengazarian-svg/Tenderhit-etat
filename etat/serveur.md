# Serveur du moteur V2

Mis à jour le 06/12/2026 à 20:00 · publication : **EN SERVICE (publie sur le site)**

## 🟢 **Tout va bien**

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-06 19:59:04  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-06 07:38:30  OK, 572 avis collectés, 383 couples recalculés, 127 republiés en 68.5 min |
| Passe DECP hebdomadaire | 2026-12-05 04:48:09  Passe hebdomadaire DECP 2026-12-05_decp : terminée en 108.1 min, mémoire max 5871 Mo ; 381 couples recalculés, 0 bloqués par la garde ; 361 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-06 07:43:24  Contrôle du 06/12 : vert — 383 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.54 Go sur 7.6 · charge 0.00 · disque 39.5 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : +1.1 point(s) par semaine · 80 % dans **36.8 semaine(s)**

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
- 10:17 : (édition 2026-12, 6 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 5 s
- 10:17 : (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 17 s
- 10:17 : (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 9 s
- 10:27 : (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 5 s
- 10:27 : (édition 2026-12, 2 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 8 s
- 10:30 : (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 65 s
- 10:31 : (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 71 s
- 19:09 : (édition 2026-12, 15 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 78 s
- 19:20 : (édition 2026-12, 17 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 18 s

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
NEXT                          LEFT LAST                               PASSED UNIT                     ACTIVATES
Mon 2026-12-07 05:45:00 CET     9h Sun 2026-12-06 05:45:01 CET       14h ago tenderhit-purge.timer    tenderhit-purge.service
Mon 2026-12-07 06:30:00 CET    10h Sun 2026-12-06 06:30:00 CET       13h ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2026-12-12 03:00:00 CET 5 days Sat 2026-12-05 03:00:01 CET 1 day 17h ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Sun 2026-12-06 20:00:00 CET        2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Sun 2026-12-06 20:00:00 CET        2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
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
2026-12-06 07:43:24  Contrôle du 06/12 : vert — 383 couples identiques au site ; tâches à l'heure, site à jour
2026-12-06 10:17:04  M24_01 : demande en attente
2026-12-06 10:17:08    publié (édition 2026-12, 6 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 5 s
2026-12-06 10:17:09  M44_01 : demande en attente
2026-12-06 10:17:26    publié (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 17 s
2026-12-06 10:17:26  M44_69 : demande en attente
2026-12-06 10:17:35    publié (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 9 s
2026-12-06 10:17:40  tables du marché : 1 activité(s) envoyée(s), 0 inchangée(s), 6987 lignes en 6 paquets
2026-12-06 10:27:04  C392_01 : demande en attente
2026-12-06 10:27:09    publié (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 5 s
2026-12-06 10:27:09  C392_69 : demande en attente
2026-12-06 10:27:17    publié (édition 2026-12, 2 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 8 s
2026-12-06 10:27:36  tables du marché : 1 activité(s) envoyée(s), 0 inchangée(s), 25832 lignes en 9 paquets
2026-12-06 10:29:04  P1006_01 : demande en attente
2026-12-06 10:30:08    publié (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 65 s
2026-12-06 10:30:09  P1006_69 : demande en attente
2026-12-06 10:31:20    publié (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 71 s
2026-12-06 10:31:20  tables du marché : 0 activité(s) envoyée(s), 0 inchangée(s), 0 lignes en 0 paquets
2026-12-06 19:08:05  P1007_38 : demande en attente
2026-12-06 19:09:22    publié (édition 2026-12, 15 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 78 s
2026-12-06 19:09:23  tables du marché : 0 activité(s) envoyée(s), 0 inchangée(s), 0 lignes en 0 paquets
2026-12-06 19:20:03  M34_33 : demande en attente
2026-12-06 19:20:21    publié (édition 2026-12, 17 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 18 s
2026-12-06 19:21:59  tables du marché : 1 activité(s) envoyée(s), 0 inchangée(s), 120637 lignes en 28 paquets
```
