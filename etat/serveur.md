# Serveur du moteur V2

Mis à jour le 21/12/2026 à 12:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : contrôle quotidien rouge ; pas de collecte réussie aujourd'hui

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-21 11:59:07  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-21 07:53:32  1 ÉCHEC(S), 424 avis collectés, 446 couples recalculés, 111 republiés en 83.5 min |
| Passe DECP hebdomadaire | 2026-12-19 05:05:47  Passe hebdomadaire DECP 2026-12-19_decp : terminée avec échecs en 125.7 min, mémoire max 5150 Mo ; 446 couples recalculés, 1 bloqués par la garde (M12_80), échecs : M01_15 ; 431 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-21 07:58:37  Contrôle du 21/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-21 07:53:32  1 ÉCHEC(S), 424 avis collectés, 446 couples recalculés, 111 republiés en 83.5 min |

**Machine maintenant** : mémoire 0.49 Go sur 7.6 · charge 0.01 · disque 40.4 % · échange 0.02 Go

## Disque

Rythme des 14 derniers jours : +0.4 point(s) par semaine · 80 % dans **99.0 semaine(s)**

```
Mesure du 2026-12-21 05:45 :
  entrepot/sources                            3.61 Go
  entrepot/decp                               2.15 Go
  entrepot/boamp                              1.44 Go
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
  entrepot/tmp                                   3 Mo
  entrepot/avis                                  3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
Croissance par dossier (depuis 2026-12-14, 7.0 j), en Go par semaine :
  entrepot/passes                               +0.05
  entrepot/execution                            +0.03
  entrepot/boamp                                +0.01
  entrepot/sources                              +0.01
  production/controles                          +0.01
  production/publies                            +0.01
Dernière purge (2026-12-21 05:45) : faite, 3 élément(s), 0.27 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.26 Go) · tmp 1 (0.0 Go)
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
Tue 2026-12-22 05:45:00 CET    17h Mon 2026-12-21 05:45:03 CET       6h ago tenderhit-purge.timer    tenderhit-purge.service
Tue 2026-12-22 06:30:00 CET    18h Mon 2026-12-21 06:30:03 CET 5h 30min ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2026-12-26 03:00:00 CET 4 days Sat 2026-12-19 03:00:03 CET   2 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Mon 2026-12-21 12:00:03 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Mon 2026-12-21 12:00:03 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-21 07:44:15    M37_59 : 13 opportunités · rapport et opportunités · 14 s · 2.6 Go
2026-12-21 07:44:22    M37_63 : 9 opportunités · inchangé · 7 s · 2.4 Go
2026-12-21 07:44:34    M37_75 : 25 opportunités · rapport et opportunités · 12 s · 2.5 Go
2026-12-21 07:44:42    M37_77 : 9 opportunités · inchangé · 8 s · 2.3 Go
2026-12-21 07:44:51    M37_94 : 4 opportunités · rapport et opportunités · 9 s · 2.4 Go
2026-12-21 07:45:03    M39_13 : 12 opportunités · inchangé · 12 s · 2.7 Go
2026-12-21 07:45:15    M40_05 : 0 opportunités · rapport et opportunités · 12 s · 2.3 Go
2026-12-21 07:45:21    M40_76 : 2 opportunités · inchangé · 6 s · 2.3 Go
2026-12-21 07:45:36    M44_01 : 0 opportunités · rapport et opportunités · 15 s · 2.4 Go
2026-12-21 07:45:43    M44_69 : 0 opportunités · inchangé · 7 s · 2.2 Go
2026-12-21 07:45:52    P1005_14 : 2 opportunités · inchangé · 9 s · 2.4 Go
2026-12-21 07:46:01    P1005_22 : 11 opportunités · inchangé · 9 s · 2.4 Go
2026-12-21 07:46:09    P1005_27 : 1 opportunités · inchangé · 8 s · 2.5 Go
2026-12-21 07:46:18    P1005_29 : 10 opportunités · inchangé · 9 s · 2.6 Go
2026-12-21 07:46:30    P1005_35 : 17 opportunités · rapport et opportunités · 12 s · 2.5 Go
2026-12-21 07:46:39    P1005_56 : 5 opportunités · inchangé · 9 s · 2.4 Go
2026-12-21 07:46:55    P1005_59 : 16 opportunités · inchangé · 15 s · 2.3 Go
2026-12-21 07:47:04    P1005_60 : 4 opportunités · inchangé · 10 s · 2.5 Go
2026-12-21 07:47:28    P1005_75 : 42 opportunités · inchangé · 24 s · 2.3 Go
2026-12-21 07:47:39    P1005_76 : 5 opportunités · inchangé · 11 s · 2.5 Go
2026-12-21 07:47:48    P1005_80 : 2 opportunités · inchangé · 9 s · 2.6 Go
2026-12-21 07:48:01    P1005_93 : 12 opportunités · inchangé · 13 s · 2.3 Go
2026-12-21 07:49:06    P1006_01 : 0 opportunités · inchangé · 66 s · 5.0 Go
2026-12-21 07:50:19    P1006_69 : 0 opportunités · inchangé · 73 s · 5.4 Go
2026-12-21 07:51:33    P1007_38 : 14 opportunités · inchangé · 73 s · 5.3 Go
2026-12-21 07:51:41    P1008_27 : 5 opportunités · inchangé · 8 s · 2.5 Go
2026-12-21 07:51:48    P1008_28 : 3 opportunités · inchangé · 7 s · 2.6 Go
2026-12-21 07:52:08    P1008_75 : 26 opportunités · inchangé · 20 s · 2.3 Go
2026-12-21 07:52:21    P1008_77 : 21 opportunités · rapport et opportunités · 13 s · 2.3 Go
2026-12-21 07:52:31    P1008_78 : 10 opportunités · inchangé · 11 s · 2.3 Go
2026-12-21 07:52:42    P1008_91 : 21 opportunités · inchangé · 11 s · 2.3 Go
2026-12-21 07:52:56    P1008_92 : 11 opportunités · rapport et opportunités · 13 s · 2.2 Go
2026-12-21 07:53:07    P1008_93 : 12 opportunités · inchangé · 12 s · 2.3 Go
2026-12-21 07:53:18    P1008_94 : 9 opportunités · inchangé · 11 s · 2.4 Go
2026-12-21 07:53:29    P1008_95 : 10 opportunités · inchangé · 10 s · 2.6 Go
2026-12-21 07:53:29    mémoire par couple : pic 5.4 Go sur P1006_69 · puis P1007_38 5.3 Go, P1006_01 5.0 Go, M01_17 3.3 Go, M01_93 3.2 Go
2026-12-21 07:53:29    marché précédent : 118 appel(s) d'offres calculé(s) aujourd'hui, 6046 déjà en mémoire
2026-12-21 07:53:32    contrats des chaînes : 62 envoyé(s), 1 retiré(s), 3898 cité(s) au total
2026-12-21 07:53:32  1 ÉCHEC(S), 424 avis collectés, 446 couples recalculés, 111 republiés en 83.5 min
2026-12-21 07:58:37  Contrôle du 21/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-21 07:53:32  1 ÉCHEC(S), 424 avis collectés, 446 couples recalculés, 111 republiés en 83.5 min
```
