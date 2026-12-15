# Serveur du moteur V2

Mis à jour le 15/12/2026 à 07:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : demandes des clients non traitées depuis plus de 15 min

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-15 06:29:06  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-14 07:46:07  OK, 309 avis collectés, 405 couples recalculés, 45 republiés en 76.1 min |
| Passe DECP hebdomadaire | 2026-12-12 04:50:29  Passe hebdomadaire DECP 2026-12-12_decp : terminée en 110.4 min, mémoire max 4846 Mo ; 405 couples recalculés, 1 bloqués par la garde (C712_59) ; 387 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-14 07:51:18  Contrôle du 14/12 : vert — 405 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 2.78 Go sur 7.6 · charge 1.58 · disque 39.9 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : +0.6 point(s) par semaine · 80 % dans **72.9 semaine(s)**

```
Mesure du 2026-12-15 05:45 :
  entrepot/sources                            3.61 Go
  entrepot/decp                               2.14 Go
  entrepot/boamp                              1.43 Go
  entrepot/passes                             1.37 Go
  entrepot/execution                          0.82 Go
  production/controles                        0.79 Go
  parallele                                   0.35 Go
  production/publies                          0.29 Go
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
  entrepot/tmp                                   2 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
Croissance par dossier (depuis 2026-12-08, 7.0 j), en Go par semaine :
  entrepot/passes                               +0.07
  entrepot/decp                                 +0.03
  entrepot/boamp                                +0.01
  entrepot/execution                            +0.01
  entrepot/sources                              +0.01
  production/controles                          +0.01
Dernière purge (2026-12-15 05:45) : faite, 2 élément(s), 0.26 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.26 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 14/12 07:46 | 309 | 405 | 45 | 0 | 76.1 min |
| 13/12 07:45 | 589 | 405 | 114 | 0 | 75.2 min |
| 12/12 07:44 | 469 | 405 | 77 | 0 | 74.8 min |
| 11/12 07:45 | 777 | 405 | 118 | 0 | 75.6 min |
| 10/12 07:45 | 690 | 401 | 125 | 0 | 75.7 min |
| 09/12 08:01 | 253 | 397 | 119 | 0 | 75.7 min |
| 08/12 07:44 | 632 | 396 | 147 | 0 | 74.4 min |
| 07/12 07:43 | 299 | 392 | 75 | 0 | 73.7 min |
| 06/12 07:38 | 572 | 383 | 127 | 0 | 68.5 min |
| 05/12 07:37 | 433 | 381 | 59 | 0 | 67.7 min |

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
2026-12-13 07:50  Contrôle du 13/12 : vert — 405 couples identiques au site ; tâches à l'heure, site à jour
2026-12-14 07:51  Contrôle du 14/12 : vert — 405 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Wed 2026-12-16 05:45:00 CET    22h Tue 2026-12-15 05:45:03 CET 1h 14min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-19 03:00:00 CET 3 days Sat 2026-12-12 03:00:03 CET   3 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Tue 2026-12-15 06:30:03 CET    29min ago tenderhit-collecte.timer tenderhit-collecte.service
-                                - Tue 2026-12-15 07:00:00 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Tue 2026-12-15 07:00:00 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-15 06:53:41    C772_58 : 1 opportunités · inchangé · 6 s · 2.2 Go
2026-12-15 06:53:47    C772_63 : 3 opportunités · inchangé · 6 s · 2.0 Go
2026-12-15 06:53:51    C772_69 : 2 opportunités · inchangé · 4 s · 2.2 Go
2026-12-15 06:53:56    C772_70 : 1 opportunités · inchangé · 5 s · 2.2 Go
2026-12-15 06:54:02    C772_71 : 0 opportunités · inchangé · 6 s · 2.4 Go
2026-12-15 06:54:05    C772_73 : 2 opportunités · inchangé · 3 s · 2.0 Go
2026-12-15 06:54:09    C772_74 : 3 opportunités · inchangé · 4 s · 2.0 Go
2026-12-15 06:54:15    C772_76 : 0 opportunités · inchangé · 6 s · 2.2 Go
2026-12-15 06:54:19    C772_83 : 7 opportunités · inchangé · 4 s · 2.2 Go
2026-12-15 06:54:25    C772_89 : 0 opportunités · inchangé · 6 s · 2.2 Go
2026-12-15 06:54:30    C772_90 : 0 opportunités · inchangé · 5 s · 2.0 Go
2026-12-15 06:54:34    C772_93 : 2 opportunités · inchangé · 4 s · 2.3 Go
2026-12-15 06:56:30    C772_FR : 199 opportunités · rapport et opportunités · 116 s · 1.8 Go
2026-12-15 06:56:35    C794_40 : 0 opportunités · inchangé · 6 s · 2.1 Go
2026-12-15 06:56:51    C794_FR : 96 opportunités · rapport et opportunités · 1 identifiant DECP raccourci · 16 s · 1.8 Go
2026-12-15 06:56:55    C805_34 : 7 opportunités · inchangé · 4 s · 2.2 Go
2026-12-15 06:57:00    C805_94 : 1 opportunités · inchangé · 5 s · 2.3 Go
2026-12-15 06:57:05    C923_07 : 0 opportunités · inchangé · 6 s · 1.9 Go
2026-12-15 06:57:12    C923_11 : 0 opportunités · inchangé · 6 s · 2.3 Go
2026-12-15 06:57:18    C923_13 : 2 opportunités · inchangé · 7 s · 2.3 Go
2026-12-15 06:57:22    C923_30 : 1 opportunités · inchangé · 4 s · 2.3 Go
2026-12-15 06:57:26    C923_34 : 0 opportunités · inchangé · 4 s · 2.1 Go
2026-12-15 06:57:32    C923_75 : 4 opportunités · inchangé · 6 s · 2.2 Go
2026-12-15 06:57:36    C923_77 : 0 opportunités · inchangé · 4 s · 2.2 Go
2026-12-15 06:57:44    C923_78 : 1 opportunités · inchangé · 9 s · 2.2 Go
2026-12-15 06:57:53    C923_84 : 4 opportunités · inchangé · 9 s · 2.2 Go
2026-12-15 06:57:57    C923_91 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-15 06:58:01    C923_92 : 1 opportunités · inchangé · 4 s · 2.1 Go
2026-12-15 06:58:06    C923_93 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-15 06:58:10    C923_94 : 0 opportunités · inchangé · 4 s · 2.1 Go
2026-12-15 06:58:14    C923_95 : 0 opportunités · inchangé · 4 s · 2.2 Go
2026-12-15 06:58:19    M01_01 : 6 opportunités · rapport et opportunités · 5 s · 2.5 Go
2026-12-15 06:58:36    M01_03 : 5 opportunités · rapport et opportunités · 18 s · 2.8 Go
2026-12-15 06:58:40    M01_04 : 4 opportunités · inchangé · 3 s · 2.5 Go
2026-12-15 06:58:57    M01_07 : 3 opportunités · rapport et opportunités · 17 s · 3.0 Go
2026-12-15 06:59:04    M01_14 : 11 opportunités · inchangé · 7 s · 3.2 Go
2026-12-15 06:59:23    M01_15 : 0 opportunités · rapport et opportunités · 19 s · 2.9 Go
2026-12-15 06:59:40    M01_16 : 4 opportunités · rapport et opportunités · 17 s · 3.0 Go
2026-12-15 06:59:47    M01_17 : 11 opportunités · inchangé · 6 s · 2.9 Go
2026-12-15 06:59:54    M01_21 : 17 opportunités · opportunités · 7 s · 3.0 Go
```
