# Serveur du moteur V2

Mis à jour le 29/11/2026 à 19:00 · publication : **EN SERVICE (publie sur le site)**

## 🟢 **Tout va bien**

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-11-29 18:59:05  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-11-29 07:52:18  OK, 570 avis collectés, 365 couples recalculés, 86 republiés en 82.3 min |
| Passe DECP hebdomadaire | 2026-11-28 05:03:36  Passe hebdomadaire DECP 2026-11-28_decp : terminée en 123.6 min, mémoire max 7513 Mo ; 365 couples recalculés, 1 bloqués par la garde (C712_59) ; 344 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-11-29 07:56:50  Contrôle du 29/11 : vert — 365 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.44 Go sur 7.6 · charge 0.00 · disque 39.3 % · échange 0.03 Go

## Disque

Rythme des 14 derniers jours : +1.1 point(s) par semaine · 80 % dans **37.0 semaine(s)**

```
Mesure du 2026-11-29 05:45 :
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
  entrepot/mesures.jsonl                         2 Mo
  entrepot/tmp                                   2 Mo
  production/rejeu                               0 Mo
Croissance par dossier (depuis 2026-11-22, 7.0 j), en Go par semaine :
  parallele                                     +0.35
  production/controles                          +0.26
  entrepot/contrats                             +0.19
  entrepot/decp                                 +0.04
  entrepot/passes                               +0.03
  entrepot/execution                            +0.02
Dernière purge (2026-11-29 05:45) : faite, 2 élément(s), 0.24 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.24 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 29/11 07:52 | 570 | 365 | 86 | 0 | 82.3 min |
| 28/11 07:52 | 449 | 365 | 50 | 0 | 82.1 min |
| 27/11 07:54 | 749 | 365 | 257 | 0 | 84.2 min |
| 26/11 07:31 | 719 | 365 | 101 | 0 | 61.2 min |
| 25/11 07:30 | 584 | 363 | 113 | 0 | 60.4 min |
| 24/11 07:30 | 586 | 363 | 114 | 0 | 60.2 min |
| 23/11 07:28 | 254 | 355 | 30 | 0 | 58.0 min |
| 22/11 07:29 | 692 | 361 | 100 | 0 | 59.3 min |
| 21/11 07:30 | 878 | 360 | 151 | 0 | 60.1 min |
| 20/11 07:27 | 337 | 343 | 91 | 0 | 57.2 min |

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

- 17:08 : (édition 2026-11, 3 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 11 s

### Contrôles quotidiens (14 derniers)

```
2026-11-17 07:26  Contrôle du 17/11 : vert — 318 couples identiques au site ; tâches à l'heure, site à jour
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
```

## Tâches planifiées
```
NEXT                          LEFT LAST                               PASSED UNIT                     ACTIVATES
Mon 2026-11-30 05:45:00 CET    10h Sun 2026-11-29 05:45:01 CET       13h ago tenderhit-purge.timer    tenderhit-purge.service
Mon 2026-11-30 06:30:00 CET    11h Sun 2026-11-29 06:30:01 CET       12h ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2026-12-05 03:00:00 CET 5 days Sat 2026-11-28 03:00:01 CET 1 day 16h ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Sun 2026-11-29 19:00:01 CET        1s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Sun 2026-11-29 19:00:01 CET        1s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-11-29 07:37:45    M29_69 : 0 opportunités · inchangé · 7 s
2026-11-29 07:38:03    M29_73 : 0 opportunités · inchangé · 18 s
2026-11-29 07:38:21    M29_74 : 0 opportunités · inchangé · 18 s
2026-11-29 07:38:39    M29_83 : 1 opportunités · rapport et opportunités · 18 s
2026-11-29 07:39:02    M29_93 : 2 opportunités · rapport et opportunités · 23 s
2026-11-29 07:39:12    M30_13 : 7 opportunités · rapport et opportunités · 10 s
2026-11-29 07:39:23    M30_69 : 9 opportunités · inchangé · 11 s
2026-11-29 07:39:28    M33_01 : 8 opportunités · inchangé · 5 s
2026-11-29 07:39:35    M33_14 : 7 opportunités · inchangé · 8 s
2026-11-29 07:39:43    M33_27 : 5 opportunités · inchangé · 7 s
2026-11-29 07:39:53    M33_38 : 8 opportunités · inchangé · 10 s
2026-11-29 07:40:01    M33_42 : 1 opportunités · inchangé · 8 s
2026-11-29 07:40:10    M33_50 : 4 opportunités · rapport et opportunités · 10 s
2026-11-29 07:40:18    M33_61 : 3 opportunités · rapport et opportunités · 8 s
2026-11-29 07:40:32    M33_69 : 10 opportunités · inchangé · 14 s
2026-11-29 07:40:40    M33_71 : 5 opportunités · inchangé · 8 s
2026-11-29 07:40:51    M33_76 : 14 opportunités · inchangé · 10 s
2026-11-29 07:40:59    M33_85 : 4 opportunités · rapport et opportunités · 8 s
2026-11-29 07:48:35    M33_FR : 508 opportunités · rapport et opportunités · 456 s
2026-11-29 07:48:47    M37_13 : 11 opportunités · rapport et opportunités · 12 s
2026-11-29 07:49:04    M39_13 : 13 opportunités · rapport et opportunités · 17 s
2026-11-29 07:49:16    M40_05 : 0 opportunités · rapport et opportunités · 12 s
2026-11-29 07:49:23    M40_76 : 1 opportunités · inchangé · 7 s
2026-11-29 07:49:34    P1005_14 : 2 opportunités · inchangé · 11 s
2026-11-29 07:49:44    P1005_22 : 6 opportunités · inchangé · 10 s
2026-11-29 07:49:53    P1005_27 : 1 opportunités · inchangé · 8 s
2026-11-29 07:50:03    P1005_29 : 7 opportunités · rapport et opportunités · 11 s
2026-11-29 07:50:19    P1005_35 : 18 opportunités · rapport et opportunités · 15 s
2026-11-29 07:50:30    P1005_56 : 10 opportunités · inchangé · 11 s
2026-11-29 07:50:50    P1005_59 : 18 opportunités · inchangé · 20 s
2026-11-29 07:50:59    P1005_60 : 2 opportunités · inchangé · 10 s
2026-11-29 07:51:36    P1005_75 : 40 opportunités · inchangé · 36 s
2026-11-29 07:51:49    P1005_76 : 6 opportunités · inchangé · 14 s
2026-11-29 07:52:00    P1005_80 : 2 opportunités · rapport et opportunités · 11 s
2026-11-29 07:52:15    P1005_93 : 12 opportunités · inchangé · 15 s
2026-11-29 07:52:18    contrats des chaînes : 27 envoyé(s), 14 retiré(s), 3134 cité(s) au total
2026-11-29 07:52:18  OK, 570 avis collectés, 365 couples recalculés, 86 republiés en 82.3 min
2026-11-29 07:56:50  Contrôle du 29/11 : vert — 365 couples identiques au site ; tâches à l'heure, site à jour
2026-11-29 17:08:04  M28_37 : demande en attente
2026-11-29 17:08:14    publié (édition 2026-11, 3 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 11 s
```
