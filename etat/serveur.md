# Serveur du moteur V2

Mis à jour le 07/12/2026 à 11:00 · publication : **EN SERVICE (publie sur le site)**

## 🟢 **Tout va bien**

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-07 10:59:03  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-07 07:43:42  OK, 299 avis collectés, 392 couples recalculés, 75 republiés en 73.7 min |
| Passe DECP hebdomadaire | 2026-12-05 04:48:09  Passe hebdomadaire DECP 2026-12-05_decp : terminée en 108.1 min, mémoire max 5871 Mo ; 381 couples recalculés, 0 bloqués par la garde ; 361 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-07 07:48:43  Contrôle du 07/12 : vert — 392 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.49 Go sur 7.6 · charge 0.00 · disque 39.6 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : +1.1 point(s) par semaine · 80 % dans **35.1 semaine(s)**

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
| 07/12 07:43 | 299 | 392 | 75 | 0 | 73.7 min |
| 06/12 07:38 | 572 | 383 | 127 | 0 | 68.5 min |
| 05/12 07:37 | 433 | 381 | 59 | 0 | 67.7 min |
| 04/12 07:36 | 745 | 378 | 109 | 0 | 66.2 min |
| 03/12 07:34 | 712 | 376 | 123 | 0 | 64.2 min |
| 02/12 07:31 | 604 | 367 | 102 | 0 | 61.8 min |
| 01/12 07:56 | 336 | 370 | 370 | 0 | 86.5 min |
| 30/11 07:51 | 284 | 366 | 68 | 0 | 81.8 min |
| 29/11 07:52 | 570 | 365 | 86 | 0 | 82.3 min |
| 28/11 07:52 | 449 | 365 | 50 | 0 | 82.1 min |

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

- 08:53 : (édition 2026-12, 11 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 12 s
- 08:53 : (édition 2026-12, 29 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 13 s
- 08:53 : (édition 2026-12, 15 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 12 s
- 08:53 : (édition 2026-12, 24 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 15 s

### Contrôles quotidiens (14 derniers)

```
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
2026-12-07 07:48  Contrôle du 07/12 : vert — 392 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Tue 2026-12-08 05:45:00 CET    18h Mon 2026-12-07 05:45:01 CET 5h 15min ago tenderhit-purge.timer    tenderhit-purge.service
Tue 2026-12-08 06:30:00 CET    19h Mon 2026-12-07 06:30:01 CET 4h 30min ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2026-12-12 03:00:00 CET 4 days Sat 2026-12-05 03:00:01 CET   2 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Mon 2026-12-07 11:00:01 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Mon 2026-12-07 11:00:01 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-07 07:32:09    M33_71 : 6 opportunités · inchangé · 7 s · 2.2 Go
2026-12-07 07:32:17    M33_76 : 11 opportunités · inchangé · 8 s · 2.3 Go
2026-12-07 07:32:24    M33_85 : 4 opportunités · inchangé · 7 s · 2.3 Go
2026-12-07 07:36:41    M33_FR : 486 opportunités · rapport et opportunités · 256 s · 2.4 Go
2026-12-07 07:36:50    M34_33 : 17 opportunités · inchangé · 10 s · 2.2 Go
2026-12-07 07:37:00    M37_13 : 9 opportunités · inchangé · 10 s · 2.3 Go
2026-12-07 07:37:07    M37_17 : 9 opportunités · inchangé · 7 s · 2.3 Go
2026-12-07 07:37:19    M39_13 : 10 opportunités · inchangé · 12 s · 2.4 Go
2026-12-07 07:37:29    M40_05 : 0 opportunités · inchangé · 11 s · 2.1 Go
2026-12-07 07:37:36    M40_76 : 1 opportunités · inchangé · 6 s · 2.2 Go
2026-12-07 07:37:50    M44_01 : 0 opportunités · rapport et opportunités · 14 s · 2.3 Go
2026-12-07 07:37:57    M44_69 : 0 opportunités · inchangé · 7 s · 2.1 Go
2026-12-07 07:38:06    P1005_14 : 2 opportunités · inchangé · 9 s · 2.4 Go
2026-12-07 07:38:15    P1005_22 : 6 opportunités · inchangé · 9 s · 2.3 Go
2026-12-07 07:38:23    P1005_27 : 1 opportunités · inchangé · 8 s · 2.3 Go
2026-12-07 07:38:32    P1005_29 : 7 opportunités · inchangé · 9 s · 2.5 Go
2026-12-07 07:38:43    P1005_35 : 15 opportunités · inchangé · 11 s · 2.3 Go
2026-12-07 07:38:52    P1005_56 : 8 opportunités · inchangé · 9 s · 2.5 Go
2026-12-07 07:39:07    P1005_59 : 16 opportunités · inchangé · 15 s · 2.2 Go
2026-12-07 07:39:17    P1005_60 : 3 opportunités · inchangé · 9 s · 2.3 Go
2026-12-07 07:39:42    P1005_75 : 42 opportunités · rapport et opportunités · 25 s · 2.1 Go
2026-12-07 07:39:53    P1005_76 : 5 opportunités · inchangé · 11 s · 2.4 Go
2026-12-07 07:40:02    P1005_80 : 3 opportunités · inchangé · 9 s · 2.4 Go
2026-12-07 07:40:16    P1005_93 : 15 opportunités · rapport et opportunités · 15 s · 2.2 Go
2026-12-07 07:41:18    P1006_01 : 0 opportunités · inchangé · 62 s · 4.9 Go
2026-12-07 07:42:28    P1006_69 : 0 opportunités · inchangé · 69 s · 5.0 Go
2026-12-07 07:43:38    P1007_38 : 15 opportunités · inchangé · 71 s · 4.9 Go
2026-12-07 07:43:38    mémoire par couple : pic 5.0 Go sur P1006_69 · puis P1007_38 4.9 Go, P1006_01 4.9 Go, M01_69 3.2 Go, M01_93 3.1 Go
2026-12-07 07:43:38    marché précédent : 65 appel(s) d'offres calculé(s) aujourd'hui, 4819 déjà en mémoire
2026-12-07 07:43:42    contrats des chaînes : 57 envoyé(s), 1 retiré(s), 3450 cité(s) au total
2026-12-07 07:43:42  OK, 299 avis collectés, 392 couples recalculés, 75 republiés en 73.7 min
2026-12-07 07:48:43  Contrôle du 07/12 : vert — 392 couples identiques au site ; tâches à l'heure, site à jour
2026-12-07 08:53:04  M30_33 : demande en attente
2026-12-07 08:53:15    publié (édition 2026-12, 11 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 12 s
2026-12-07 08:53:15  M30_75 : demande en attente
2026-12-07 08:53:28    publié (édition 2026-12, 29 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 13 s
2026-12-07 08:53:28  M37_33 : demande en attente
2026-12-07 08:53:41    publié (édition 2026-12, 15 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 12 s
2026-12-07 08:53:41  M37_75 : demande en attente
2026-12-07 08:53:56    publié (édition 2026-12, 24 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 15 s
```
