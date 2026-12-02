# Serveur du moteur V2

Mis à jour le 02/12/2026 à 06:00 · publication : **EN SERVICE (publie sur le site)**

## 🟢 **Tout va bien**

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-02 05:59:03  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-01 07:56:30  OK, 336 avis collectés, 370 couples recalculés, 370 republiés en 86.5 min |
| Passe DECP hebdomadaire | 2026-11-28 05:03:36  Passe hebdomadaire DECP 2026-11-28_decp : terminée en 123.6 min, mémoire max 7513 Mo ; 365 couples recalculés, 1 bloqués par la garde (C712_59) ; 344 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-01 08:01:11  Contrôle du 01/12 : vert — 370 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.46 Go sur 7.6 · charge 0.00 · disque 38.5 % · échange 0.03 Go

## Disque

Rythme des 14 derniers jours : +0.8 point(s) par semaine · 80 % dans **48.8 semaine(s)**

```
Mesure du 2026-12-02 05:45 :
  entrepot/sources                            3.58 Go
  entrepot/decp                               2.09 Go
  entrepot/boamp                              1.41 Go
  entrepot/passes                             1.25 Go
  production/controles                        0.75 Go
  entrepot/execution                          0.73 Go
  parallele                                   0.35 Go
  entrepot/marche                             0.26 Go
  production/publies                          0.25 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.20 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  entrepot/avis                                  3 Mo
  production/(fichiers)                          3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/mesures.jsonl                         2 Mo
  entrepot/tmp                                   1 Mo
  production/rejeu                               0 Mo
Croissance par dossier (depuis 2026-11-25, 7.0 j), en Go par semaine :
  parallele                                     +0.35
  entrepot/contrats                             +0.20
  entrepot/decp                                 +0.04
  entrepot/passes                               +0.03
  production/controles                          +0.03
  entrepot/execution                            +0.02
Dernière purge (2026-12-02 05:45) : faite, 3 élément(s), 0.49 Go libérés · fusions 1 (0.0 Go) · photographies_controle 2 (0.49 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 01/12 07:56 | 336 | 370 | 370 | 0 | 86.5 min |
| 30/11 07:51 | 284 | 366 | 68 | 0 | 81.8 min |
| 29/11 07:52 | 570 | 365 | 86 | 0 | 82.3 min |
| 28/11 07:52 | 449 | 365 | 50 | 0 | 82.1 min |
| 27/11 07:54 | 749 | 365 | 257 | 0 | 84.2 min |
| 26/11 07:31 | 719 | 365 | 101 | 0 | 61.2 min |
| 25/11 07:30 | 584 | 363 | 113 | 0 | 60.4 min |
| 24/11 07:30 | 586 | 363 | 114 | 0 | 60.2 min |
| 23/11 07:28 | 254 | 355 | 30 | 0 | 58.0 min |
| 22/11 07:29 | 692 | 361 | 100 | 0 | 59.3 min |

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
2026-12-01 08:01  Contrôle du 01/12 : vert — 370 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                          LEFT LAST                            PASSED UNIT                     ACTIVATES
Wed 2026-12-02 06:30:00 CET  29min Tue 2026-12-01 06:30:01 CET    23h ago tenderhit-collecte.timer tenderhit-collecte.service
Thu 2026-12-03 05:45:00 CET    23h Wed 2026-12-02 05:45:01 CET  15min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-05 03:00:00 CET 2 days Sat 2026-11-28 03:00:01 CET 4 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Wed 2026-12-02 06:00:01 CET     1s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Wed 2026-12-02 06:00:01 CET     1s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-01 07:43:20    M30_69 : 9 opportunités · rapport et opportunités · 12 s · 2.1 Go
2026-12-01 07:43:26    M33_01 : 8 opportunités · rapport et opportunités · 6 s · 1.5 Go
2026-12-01 07:43:34    M33_14 : 8 opportunités · rapport et opportunités · 9 s · 2.1 Go
2026-12-01 07:43:42    M33_27 : 4 opportunités · rapport et opportunités · 8 s · 2.1 Go
2026-12-01 07:43:53    M33_38 : 8 opportunités · rapport et opportunités · 11 s · 2.2 Go
2026-12-01 07:44:02    M33_42 : 2 opportunités · rapport et opportunités · 9 s · 2.2 Go
2026-12-01 07:44:11    M33_50 : 4 opportunités · rapport et opportunités · 9 s · 2.2 Go
2026-12-01 07:44:19    M33_61 : 2 opportunités · rapport et opportunités · 8 s · 2.1 Go
2026-12-01 07:44:34    M33_69 : 10 opportunités · rapport et opportunités · 15 s · 2.2 Go
2026-12-01 07:44:43    M33_71 : 5 opportunités · rapport et opportunités · 9 s · 2.0 Go
2026-12-01 07:44:55    M33_76 : 12 opportunités · rapport et opportunités · 12 s · 2.1 Go
2026-12-01 07:45:03    M33_85 : 4 opportunités · rapport et opportunités · 9 s · 2.1 Go
2026-12-01 07:52:35    M33_FR : 492 opportunités · rapport et opportunités · 452 s · 6.5 Go
2026-12-01 07:52:47    M37_13 : 11 opportunités · rapport et opportunités · 12 s · 2.2 Go
2026-12-01 07:53:05    M39_13 : 12 opportunités · rapport et opportunités · 18 s · 2.4 Go
2026-12-01 07:53:17    M40_05 : 0 opportunités · rapport et opportunités · 12 s · 2.2 Go
2026-12-01 07:53:25    M40_76 : 1 opportunités · rapport et opportunités · 8 s · 2.0 Go
2026-12-01 07:53:37    P1005_14 : 2 opportunités · rapport et opportunités · 12 s · 2.2 Go
2026-12-01 07:53:49    P1005_22 : 6 opportunités · rapport et opportunités · 11 s · 2.2 Go
2026-12-01 07:53:58    P1005_27 : 1 opportunités · rapport et opportunités · 9 s · 2.2 Go
2026-12-01 07:54:09    P1005_29 : 6 opportunités · rapport et opportunités · 11 s · 2.2 Go
2026-12-01 07:54:24    P1005_35 : 16 opportunités · rapport et opportunités · 15 s · 2.3 Go
2026-12-01 07:54:36    P1005_56 : 9 opportunités · rapport et opportunités · 12 s · 2.4 Go
2026-12-01 07:54:57    P1005_59 : 17 opportunités · rapport et opportunités · 21 s · 2.0 Go
2026-12-01 07:55:08    P1005_60 : 2 opportunités · rapport et opportunités · 11 s · 2.2 Go
2026-12-01 07:55:45    P1005_75 : 38 opportunités · rapport et opportunités · 37 s · 2.0 Go
2026-12-01 07:56:00    P1005_76 : 6 opportunités · rapport et opportunités · 3 identifiants DECP raccourcis · 14 s · 2.2 Go
2026-12-01 07:56:11    P1005_80 : 2 opportunités · rapport et opportunités · 11 s · 2.5 Go
2026-12-01 07:56:27    P1005_93 : 12 opportunités · rapport et opportunités · 16 s · 2.0 Go
2026-12-01 07:56:27    mémoire par couple : pic 7.7 Go sur C713_FR · puis M33_FR 6.5 Go, M01_FR 4.7 Go, M01_94 3.1 Go, M01_83 3.1 Go
2026-12-01 07:56:30    contrats des chaînes : 66 envoyé(s), 62 retiré(s), 3145 cité(s) au total
2026-12-01 07:56:30  OK, 336 avis collectés, 370 couples recalculés, 370 republiés en 86.5 min
2026-12-01 08:01:11  Contrôle du 01/12 : vert — 370 couples identiques au site ; tâches à l'heure, site à jour
2026-12-01 14:21:04  Rejeu sur le serveur : vert — 1 couples identiques aux envois du matin sur 1 comparés ; 177.3 s par couple (médiane), 3 min au total
2026-12-01 14:24:44  Rejeu sur le serveur : vert — 1 couples identiques aux envois du matin sur 1 comparés ; 158.6 s par couple (médiane), 3 min au total
2026-12-01 14:40:00  Rejeu sur le serveur : écarts — 6 couples identiques aux envois du matin sur 7 comparés ; en écart ou en échec : M33_FR ; 113.6 s par couple (médiane), 14 min au total
2026-12-01 15:00:43  Rejeu sur le serveur : écarts — 176 couples identiques aux envois du matin sur 178 comparés ; en écart ou en échec : C712_75, C713_75 ; 5.3 s par couple (médiane), 17 min au total
2026-12-01 15:28:42  Rejeu sur le serveur : écarts — 178 couples identiques aux envois du matin sur 179 comparés ; en écart ou en échec : P1005_75 ; 8.9 s par couple (médiane), 28 min au total
2026-12-01 15:32:30  Rejeu sur le serveur : écarts — 0 couples identiques aux envois du matin sur 2 comparés ; en écart ou en échec : C712_75, C713_75 ; 14.0 s par couple (médiane), 0 min au total
2026-12-02 05:45:01  purge du disque faite : 3 élément(s), 0.49 Go libérés — fusions 1 (0.0 Go), photographies_controle 2 (0.49 Go)
```
