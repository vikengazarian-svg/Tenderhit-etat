# Serveur du moteur V2

Mis à jour le 30/11/2026 à 07:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : demandes des clients non traitées depuis plus de 15 min

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-11-30 06:29:03  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-11-29 07:52:18  OK, 570 avis collectés, 365 couples recalculés, 86 republiés en 82.3 min |
| Passe DECP hebdomadaire | 2026-11-28 05:03:36  Passe hebdomadaire DECP 2026-11-28_decp : terminée en 123.6 min, mémoire max 7513 Mo ; 365 couples recalculés, 1 bloqués par la garde (C712_59) ; 344 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-11-29 07:56:50  Contrôle du 29/11 : vert — 365 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 1.35 Go sur 7.6 · charge 1.53 · disque 38.8 % · échange 0.19 Go

## Disque

Rythme des 14 derniers jours : +1.1 point(s) par semaine · 80 % dans **37.5 semaine(s)**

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

Aucune pour l'instant.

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
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Tue 2026-12-01 05:45:00 CET    22h Mon 2026-11-30 05:45:01 CET 1h 15min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-05 03:00:00 CET 4 days Sat 2026-11-28 03:00:01 CET   2 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Mon 2026-11-30 06:30:01 CET    30min ago tenderhit-collecte.timer tenderhit-collecte.service
-                                - Mon 2026-11-30 07:00:00 CET       1s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Mon 2026-11-30 07:00:00 CET       1s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-11-30 06:55:48    C741_60 : 0 opportunités · inchangé · 6 s
2026-11-30 06:55:54    C741_75 : 0 opportunités · inchangé · 7 s
2026-11-30 06:56:01    C741_76 : 0 opportunités · inchangé · 6 s
2026-11-30 06:56:07    C741_80 : 0 opportunités · inchangé · 6 s
2026-11-30 06:56:13    C741_93 : 0 opportunités · inchangé · 6 s
2026-11-30 06:56:18    C742_14 : 0 opportunités · inchangé · 4 s
2026-11-30 06:56:22    C742_22 : 0 opportunités · inchangé · 4 s
2026-11-30 06:56:26    C742_27 : 0 opportunités · inchangé · 4 s
2026-11-30 06:56:31    C742_29 : 0 opportunités · inchangé · 5 s
2026-11-30 06:56:36    C742_35 : 0 opportunités · inchangé · 5 s
2026-11-30 06:56:40    C742_56 : 0 opportunités · inchangé · 4 s
2026-11-30 06:56:49    C742_59 : 0 opportunités · inchangé · 9 s
2026-11-30 06:56:57    C742_60 : 0 opportunités · inchangé · 8 s
2026-11-30 06:57:03    C742_75 : 0 opportunités · inchangé · 6 s
2026-11-30 06:57:08    C742_76 : 0 opportunités · inchangé · 5 s
2026-11-30 06:57:16    C742_80 : 0 opportunités · inchangé · 8 s
2026-11-30 06:57:21    C742_93 : 0 opportunités · inchangé · 5 s
2026-11-30 06:57:28    C747_02 : 22 opportunités · inchangé · 7 s
2026-11-30 06:57:36    C747_59 : 22 opportunités · inchangé · 8 s
2026-11-30 06:57:43    C747_60 : 22 opportunités · inchangé · 8 s
2026-11-30 06:57:51    C747_62 : 22 opportunités · inchangé · 8 s
2026-11-30 06:57:58    C747_80 : 22 opportunités · inchangé · 7 s
2026-11-30 06:58:05    C772_01 : 2 opportunités · inchangé · 6 s
2026-11-30 06:58:11    C772_03 : 0 opportunités · inchangé · 6 s
2026-11-30 06:58:17    C772_07 : 2 opportunités · inchangé · 6 s
2026-11-30 06:58:22    C772_14 : 1 opportunités · inchangé · 6 s
2026-11-30 06:58:29    C772_15 : 0 opportunités · inchangé · 6 s
2026-11-30 06:58:37    C772_21 : 1 opportunités · inchangé · 9 s
2026-11-30 06:58:46    C772_25 : 2 opportunités · inchangé · 9 s
2026-11-30 06:58:52    C772_26 : 2 opportunités · inchangé · 7 s
2026-11-30 06:59:00    C772_38 : 5 opportunités · inchangé · 8 s
2026-11-30 06:59:08    C772_39 : 3 opportunités · inchangé · 8 s
2026-11-30 06:59:15    C772_42 : 4 opportunités · inchangé · 7 s
2026-11-30 06:59:22    C772_43 : 0 opportunités · inchangé · 6 s
2026-11-30 06:59:30    C772_58 : 1 opportunités · inchangé · 8 s
2026-11-30 06:59:37    C772_63 : 3 opportunités · inchangé · 7 s
2026-11-30 06:59:41    C772_69 : 2 opportunités · inchangé · 4 s
2026-11-30 06:59:49    C772_70 : 1 opportunités · inchangé · 8 s
2026-11-30 06:59:57    C772_71 : 0 opportunités · inchangé · 9 s
2026-11-30 07:00:01    C772_73 : 2 opportunités · inchangé · 3 s
```
