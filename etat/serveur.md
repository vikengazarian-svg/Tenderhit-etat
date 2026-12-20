# Serveur du moteur V2

Mis à jour le 20/12/2026 à 07:56 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : demandes des clients non traitées depuis plus de 15 min

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-20 06:29:07  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-20 07:55:03  OK, 814 avis collectés, 446 couples recalculés, 183 republiés en 85.0 min |
| Passe DECP hebdomadaire | 2026-12-19 05:05:47  Passe hebdomadaire DECP 2026-12-19_decp : terminée avec échecs en 125.7 min, mémoire max 5150 Mo ; 446 couples recalculés, 1 bloqués par la garde (M12_80), échecs : M01_15 ; 431 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-19 08:00:51  Contrôle du 19/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-19 07:55:28  1 ÉCHEC(S), 1425 avis collectés, 446 couples recalculés, 175 republiés en 85.4 min |

**Machine maintenant** : mémoire 0.78 Go sur 7.6 · charge 0.65 · disque 40.0 % · échange 0.02 Go

## Disque

Rythme des 14 derniers jours : +0.2 point(s) par semaine · 80 % dans **160.0 semaine(s)**

```
Mesure du 2026-12-20 05:45 :
  entrepot/sources                            3.61 Go
  entrepot/decp                               2.15 Go
  entrepot/boamp                              1.44 Go
  entrepot/passes                             1.42 Go
  entrepot/execution                          0.85 Go
  production/controles                        0.80 Go
  parallele                                   0.35 Go
  production/publies                          0.30 Go
  entrepot/marche                             0.26 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.20 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  entrepot/tmp                                   6 Mo
  production/(fichiers)                          3 Mo
  entrepot/mesures.jsonl                         3 Mo
  entrepot/avis                                  3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
Croissance par dossier (depuis 2026-12-13, 7.0 j), en Go par semaine :
  entrepot/passes                               +0.05
  entrepot/execution                            +0.03
  entrepot/boamp                                +0.01
  entrepot/sources                              +0.01
  entrepot/tmp                                  +0.01
  production/controles                          +0.01
Dernière purge (2026-12-20 05:45) : faite, 2 élément(s), 0.26 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.26 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 20/12 07:55 | 814 | 446 | 183 | 0 | 85.1 min |
| 19/12 07:55 | 1425 | 446 | 175 | 1 | 85.4 min |
| 17/12 07:55 | 841 | 445 | 167 | 2 | 85.1 min |
| 16/12 07:49 | 388 | 423 | 114 | 0 | 79.2 min |
| 15/12 07:47 | 482 | 410 | 122 | 0 | 77.8 min |
| 14/12 07:46 | 309 | 405 | 45 | 0 | 76.1 min |
| 13/12 07:45 | 589 | 405 | 114 | 0 | 75.2 min |
| 12/12 07:44 | 469 | 405 | 77 | 0 | 74.8 min |
| 11/12 07:45 | 777 | 405 | 118 | 0 | 75.6 min |
| 10/12 07:45 | 690 | 401 | 125 | 0 | 75.7 min |

### Passes DECP hebdomadaires

| Passe | Durée des couples | Mémoire max |
|---|---:|---:|
| 2026-12-19_decp | 86.7 min | 5150 Mo |
| 2026-12-12_decp | 78.0 min | 4846 Mo |
| 2026-12-05_decp | 69.7 min | 3202 Mo |
| 2026-11-28_decp | 83.1 min | 7513 Mo |
| 2026-11-21_decp | 59.9 min | 2890 Mo |
| 2026-11-14_decp | 50.5 min | 2828 Mo |

### Demandes des clients aujourd'hui

Aucune pour l'instant.

### Contrôles quotidiens (14 derniers)

```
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
2026-12-15 07:53  Contrôle du 15/12 : vert — 410 couples identiques au site ; tâches à l'heure, site à jour
2026-12-16 07:54  Contrôle du 16/12 : vert — 423 couples identiques au site ; tâches à l'heure, site à jour
2026-12-17 08:00  Contrôle du 17/12 : rouge — 445 couples identiques au site ; collecte du matin : 2026-12-17 07:55:10  2 ÉCHEC(S), 841 avis collectés, 445 couples recalculés, 167 republiés en 85.1 min
2026-12-19 08:00  Contrôle du 19/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-19 07:55:28  1 ÉCHEC(S), 1425 avis collectés, 446 couples recalculés, 175 republiés en 85.4 min
```

## Tâches planifiées
```
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Mon 2026-12-21 05:45:00 CET    21h Sun 2026-12-20 05:45:03 CET 2h 10min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-26 03:00:00 CET 5 days Sat 2026-12-19 03:00:03 CET 1 day 4h ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Sun 2026-12-20 06:30:01 CET 1h 26min ago tenderhit-collecte.timer tenderhit-collecte.service
-                                - Sun 2026-12-20 07:56:00 CET       1s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Sun 2026-12-20 07:56:00 CET       1s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-20 07:45:36    M37_33 : 17 opportunités · rapport et opportunités · 10 s · 2.4 Go
2026-12-20 07:45:48    M37_59 : 12 opportunités · inchangé · 12 s · 2.3 Go
2026-12-20 07:45:55    M37_63 : 9 opportunités · inchangé · 7 s · 2.4 Go
2026-12-20 07:46:08    M37_75 : 26 opportunités · rapport et opportunités · 13 s · 2.5 Go
2026-12-20 07:46:17    M37_77 : 9 opportunités · rapport et opportunités · 8 s · 2.4 Go
2026-12-20 07:46:25    M37_94 : 4 opportunités · rapport et opportunités · 8 s · 2.5 Go
2026-12-20 07:46:38    M39_13 : 12 opportunités · rapport et opportunités · 13 s · 2.7 Go
2026-12-20 07:46:48    M40_05 : 0 opportunités · inchangé · 11 s · 2.3 Go
2026-12-20 07:46:56    M40_76 : 2 opportunités · rapport et opportunités · 7 s · 2.3 Go
2026-12-20 07:47:10    M44_01 : 0 opportunités · rapport et opportunités · 15 s · 2.4 Go
2026-12-20 07:47:18    M44_69 : 0 opportunités · rapport et opportunités · 8 s · 2.2 Go
2026-12-20 07:47:29    P1005_14 : 2 opportunités · rapport et opportunités · 10 s · 2.5 Go
2026-12-20 07:47:37    P1005_22 : 11 opportunités · inchangé · 9 s · 2.4 Go
2026-12-20 07:47:45    P1005_27 : 1 opportunités · inchangé · 8 s · 2.5 Go
2026-12-20 07:47:54    P1005_29 : 10 opportunités · inchangé · 9 s · 2.5 Go
2026-12-20 07:48:07    P1005_35 : 17 opportunités · rapport et opportunités · 12 s · 2.5 Go
2026-12-20 07:48:16    P1005_56 : 5 opportunités · inchangé · 9 s · 2.4 Go
2026-12-20 07:48:32    P1005_59 : 16 opportunités · rapport et opportunités · 16 s · 2.2 Go
2026-12-20 07:48:41    P1005_60 : 4 opportunités · inchangé · 9 s · 2.5 Go
2026-12-20 07:49:06    P1005_75 : 42 opportunités · rapport et opportunités · 25 s · 2.1 Go
2026-12-20 07:49:18    P1005_76 : 5 opportunités · rapport et opportunités · 3 identifiants DECP raccourcis · 12 s · 2.5 Go
2026-12-20 07:49:28    P1005_80 : 2 opportunités · rapport et opportunités · 9 s · 2.6 Go
2026-12-20 07:49:41    P1005_93 : 12 opportunités · rapport et opportunités · 13 s · 2.2 Go
2026-12-20 07:50:44    P1006_01 : 0 opportunités · inchangé · 63 s · 4.9 Go
2026-12-20 07:51:55    P1006_69 : 0 opportunités · inchangé · 70 s · 5.1 Go
2026-12-20 07:53:05    P1007_38 : 14 opportunités · inchangé · 71 s · 5.1 Go
2026-12-20 07:53:13    P1008_27 : 5 opportunités · inchangé · 8 s · 2.5 Go
2026-12-20 07:53:20    P1008_28 : 3 opportunités · inchangé · 7 s · 2.3 Go
2026-12-20 07:53:40    P1008_75 : 26 opportunités · inchangé · 20 s · 2.2 Go
2026-12-20 07:53:51    P1008_77 : 20 opportunités · inchangé · 11 s · 2.3 Go
2026-12-20 07:54:02    P1008_78 : 10 opportunités · inchangé · 10 s · 2.2 Go
2026-12-20 07:54:14    P1008_91 : 21 opportunités · rapport et opportunités · 12 s · 2.3 Go
2026-12-20 07:54:26    P1008_92 : 10 opportunités · inchangé · 12 s · 2.2 Go
2026-12-20 07:54:38    P1008_93 : 12 opportunités · inchangé · 11 s · 2.3 Go
2026-12-20 07:54:49    P1008_94 : 9 opportunités · inchangé · 11 s · 2.4 Go
2026-12-20 07:55:00    P1008_95 : 10 opportunités · rapport et opportunités · 11 s · 2.4 Go
2026-12-20 07:55:00    mémoire par couple : pic 5.1 Go sur P1006_69 · puis P1007_38 5.1 Go, P1006_01 4.9 Go, M01_90 3.2 Go, M01_59 3.2 Go
2026-12-20 07:55:00    marché précédent : 86 appel(s) d'offres calculé(s) aujourd'hui, 5960 déjà en mémoire
2026-12-20 07:55:03    contrats des chaînes : 60 envoyé(s), 41 retiré(s), 3837 cité(s) au total
2026-12-20 07:55:03  OK, 814 avis collectés, 446 couples recalculés, 183 republiés en 85.0 min
```
