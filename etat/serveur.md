# Serveur du moteur V2

Mis à jour le 22/12/2026 à 07:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : demandes des clients non traitées depuis plus de 15 min

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-22 06:29:05  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-21 07:53:32  1 ÉCHEC(S), 424 avis collectés, 446 couples recalculés, 111 republiés en 83.5 min |
| Passe DECP hebdomadaire | 2026-12-19 05:05:47  Passe hebdomadaire DECP 2026-12-19_decp : terminée avec échecs en 125.7 min, mémoire max 5150 Mo ; 446 couples recalculés, 1 bloqués par la garde (M12_80), échecs : M01_15 ; 431 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-21 07:58:37  Contrôle du 21/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-21 07:53:32  1 ÉCHEC(S), 424 avis collectés, 446 couples recalculés, 111 republiés en 83.5 min |

**Machine maintenant** : mémoire 1.39 Go sur 7.6 · charge 1.44 · disque 39.9 % · échange 0.02 Go

## Disque

Rythme des 14 derniers jours : +0.3 point(s) par semaine · 80 % dans **133.7 semaine(s)**

```
Mesure du 2026-12-22 05:45 :
  entrepot/sources                            3.61 Go
  entrepot/decp                               2.15 Go
  entrepot/boamp                              1.45 Go
  entrepot/passes                             1.42 Go
  entrepot/execution                          0.85 Go
  production/controles                        0.81 Go
  parallele                                   0.35 Go
  production/publies                          0.30 Go
  entrepot/marche                             0.26 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.20 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  production/(fichiers)                          4 Mo
  entrepot/mesures.jsonl                         3 Mo
  entrepot/avis                                  3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
  production/rejeu                               0 Mo
Croissance par dossier (depuis 2026-12-15, 7.0 j), en Go par semaine :
  entrepot/passes                               +0.05
  entrepot/execution                            +0.03
  production/controles                          +0.02
  entrepot/boamp                                +0.01
  entrepot/sources                              +0.01
  production/publies                            +0.01
Dernière purge (2026-12-22 05:45) : faite, 3 élément(s), 0.27 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.27 Go) · tmp 1 (0.0 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 21/12 07:53 | 424 | 446 | 111 | 1 | 83.5 min |
| 20/12 07:55 | 814 | 446 | 183 | 0 | 85.1 min |
| 19/12 07:55 | 1425 | 446 | 175 | 1 | 85.4 min |
| 17/12 07:55 | 841 | 445 | 167 | 2 | 85.1 min |
| 16/12 07:49 | 388 | 423 | 114 | 0 | 79.2 min |
| 15/12 07:47 | 482 | 410 | 122 | 0 | 77.8 min |
| 14/12 07:46 | 309 | 405 | 45 | 0 | 76.1 min |
| 13/12 07:45 | 589 | 405 | 114 | 0 | 75.2 min |
| 12/12 07:44 | 469 | 405 | 77 | 0 | 74.8 min |
| 11/12 07:45 | 777 | 405 | 118 | 0 | 75.6 min |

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
2026-12-20 08:00  Contrôle du 20/12 : vert — 446 couples identiques au site ; tâches à l'heure, site à jour
2026-12-21 07:58  Contrôle du 21/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-21 07:53:32  1 ÉCHEC(S), 424 avis collectés, 446 couples recalculés, 111 republiés en 83.5 min
```

## Tâches planifiées
```
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Wed 2026-12-23 05:45:00 CET    22h Tue 2026-12-22 05:45:03 CET 1h 14min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-26 03:00:00 CET 3 days Sat 2026-12-19 03:00:03 CET   3 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Tue 2026-12-22 06:30:03 CET    29min ago tenderhit-collecte.timer tenderhit-collecte.service
-                                - Tue 2026-12-22 07:00:00 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Tue 2026-12-22 07:00:00 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-22 06:54:13    C772_21 : 1 opportunités · rapport et opportunités · 7 s · 2.5 Go
2026-12-22 06:54:20    C772_25 : 1 opportunités · rapport et opportunités · 7 s · 2.2 Go
2026-12-22 06:54:25    C772_26 : 2 opportunités · inchangé · 6 s · 2.0 Go
2026-12-22 06:54:32    C772_38 : 4 opportunités · inchangé · 6 s · 2.3 Go
2026-12-22 06:54:38    C772_39 : 3 opportunités · rapport et opportunités · 6 s · 2.2 Go
2026-12-22 06:54:44    C772_42 : 2 opportunités · inchangé · 6 s · 2.2 Go
2026-12-22 06:54:50    C772_43 : 0 opportunités · inchangé · 5 s · 2.2 Go
2026-12-22 06:54:56    C772_58 : 1 opportunités · rapport et opportunités · 7 s · 2.3 Go
2026-12-22 06:55:02    C772_63 : 3 opportunités · inchangé · 6 s · 2.1 Go
2026-12-22 06:55:06    C772_69 : 2 opportunités · inchangé · 4 s · 2.3 Go
2026-12-22 06:55:12    C772_70 : 0 opportunités · rapport et opportunités · 6 s · 2.2 Go
2026-12-22 06:55:19    C772_71 : 0 opportunités · rapport et opportunités · 7 s · 2.2 Go
2026-12-22 06:55:22    C772_73 : 2 opportunités · inchangé · 3 s · 2.0 Go
2026-12-22 06:55:26    C772_74 : 4 opportunités · inchangé · 4 s · 2.3 Go
2026-12-22 06:55:32    C772_76 : 1 opportunités · inchangé · 6 s · 2.3 Go
2026-12-22 06:55:36    C772_83 : 7 opportunités · inchangé · 4 s · 2.2 Go
2026-12-22 06:55:42    C772_89 : 0 opportunités · rapport et opportunités · 6 s · 2.2 Go
2026-12-22 06:55:48    C772_90 : 0 opportunités · rapport et opportunités · 6 s · 2.1 Go
2026-12-22 06:55:52    C772_93 : 2 opportunités · inchangé · 4 s · 2.3 Go
2026-12-22 06:57:46    C772_FR : 205 opportunités · rapport et opportunités · 114 s · 1.8 Go
2026-12-22 06:57:51    C794_40 : 0 opportunités · inchangé · 6 s · 2.3 Go
2026-12-22 06:58:07    C794_FR : 121 opportunités · rapport et opportunités · 1 identifiant DECP raccourci · 16 s · 1.8 Go
2026-12-22 06:58:12    C805_34 : 7 opportunités · inchangé · 4 s · 2.3 Go
2026-12-22 06:58:16    C805_94 : 2 opportunités · inchangé · 4 s · 2.4 Go
2026-12-22 06:58:22    C923_07 : 0 opportunités · inchangé · 6 s · 2.0 Go
2026-12-22 06:58:29    C923_11 : 0 opportunités · rapport et opportunités · 7 s · 2.4 Go
2026-12-22 06:58:36    C923_13 : 1 opportunités · rapport et opportunités · 7 s · 2.4 Go
2026-12-22 06:58:41    C923_30 : 0 opportunités · rapport et opportunités · 4 s · 2.3 Go
2026-12-22 06:58:45    C923_34 : 1 opportunités · inchangé · 4 s · 2.4 Go
2026-12-22 06:58:51    C923_75 : 4 opportunités · rapport et opportunités · 6 s · 2.3 Go
2026-12-22 06:58:55    C923_77 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-22 06:59:05    C923_78 : 1 opportunités · rapport et opportunités · 9 s · 2.2 Go
2026-12-22 06:59:14    C923_84 : 4 opportunités · rapport et opportunités · 10 s · 2.3 Go
2026-12-22 06:59:18    C923_91 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-22 06:59:22    C923_92 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-22 06:59:26    C923_93 : 0 opportunités · inchangé · 4 s · 2.4 Go
2026-12-22 06:59:30    C923_94 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-22 06:59:34    C923_95 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-22 06:59:39    M01_01 : 7 opportunités · rapport et opportunités · 5 s · 2.6 Go
2026-12-22 06:59:58    M01_03 : 5 opportunités · rapport et opportunités · 19 s · 2.9 Go
```
