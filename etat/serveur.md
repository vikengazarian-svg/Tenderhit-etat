# Serveur du moteur V2

Mis à jour le 19/12/2026 à 05:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : demandes des clients non traitées depuis plus de 15 min

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-19 02:59:06  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-18 06:30:04  ARRÊT : téléchargement du BOAMP impossible (exports parquet et jsonl en échec) |
| Passe DECP hebdomadaire | 2026-12-12 04:50:29  Passe hebdomadaire DECP 2026-12-12_decp : terminée en 110.4 min, mémoire max 4846 Mo ; 405 couples recalculés, 1 bloqués par la garde (C712_59) ; 387 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-17 08:00:19  Contrôle du 17/12 : rouge — 445 couples identiques au site ; collecte du matin : 2026-12-17 07:55:10  2 ÉCHEC(S), 841 avis collectés, 445 couples recalculés, 167 republiés en 85.1 min |

**Machine maintenant** : mémoire 1.13 Go sur 7.6 · charge 0.00 · disque 41.0 % · échange 0.02 Go

## Disque

Rythme des 14 derniers jours : +1.0 point(s) par semaine · 80 % dans **39.0 semaine(s)**

```
Mesure du 2026-12-18 05:45 :
  entrepot/sources                            3.61 Go
  entrepot/decp                               2.14 Go
  entrepot/boamp                              1.44 Go
  entrepot/passes                             1.37 Go
  entrepot/execution                          0.84 Go
  production/controles                        0.80 Go
  parallele                                   0.35 Go
  production/publies                          0.30 Go
  entrepot/marche                             0.26 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.20 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  entrepot/tmp                                   4 Mo
  production/(fichiers)                          3 Mo
  entrepot/mesures.jsonl                         3 Mo
  entrepot/avis                                  3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
Croissance par dossier (depuis 2026-12-11, 7.0 j), en Go par semaine :
  entrepot/passes                               +0.07
  entrepot/decp                                 +0.03
  entrepot/execution                            +0.03
  entrepot/boamp                                +0.01
  entrepot/sources                              +0.01
  production/controles                          +0.01
Dernière purge (2026-12-18 05:45) : faite, 2 élément(s), 0.27 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.26 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 17/12 07:55 | 841 | 445 | 167 | 2 | 85.1 min |
| 16/12 07:49 | 388 | 423 | 114 | 0 | 79.2 min |
| 15/12 07:47 | 482 | 410 | 122 | 0 | 77.8 min |
| 14/12 07:46 | 309 | 405 | 45 | 0 | 76.1 min |
| 13/12 07:45 | 589 | 405 | 114 | 0 | 75.2 min |
| 12/12 07:44 | 469 | 405 | 77 | 0 | 74.8 min |
| 11/12 07:45 | 777 | 405 | 118 | 0 | 75.6 min |
| 10/12 07:45 | 690 | 401 | 125 | 0 | 75.7 min |
| 09/12 08:01 | 253 | 397 | 119 | 0 | 75.7 min |
| 08/12 07:44 | 632 | 396 | 147 | 0 | 74.4 min |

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
2026-12-15 07:53  Contrôle du 15/12 : vert — 410 couples identiques au site ; tâches à l'heure, site à jour
2026-12-16 07:54  Contrôle du 16/12 : vert — 423 couples identiques au site ; tâches à l'heure, site à jour
2026-12-17 08:00  Contrôle du 17/12 : rouge — 445 couples identiques au site ; collecte du matin : 2026-12-17 07:55:10  2 ÉCHEC(S), 841 avis collectés, 445 couples recalculés, 167 republiés en 85.1 min
```

## Tâches planifiées
```
NEXT                            LEFT LAST                              PASSED UNIT                     ACTIVATES
Sat 2026-12-19 05:01:00 CET      57s Sat 2026-12-19 05:00:00 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
Sat 2026-12-19 05:45:00 CET    44min Fri 2026-12-18 05:45:03 CET      23h ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-19 06:30:00 CET 1h 29min Fri 2026-12-18 06:30:03 CET      22h ago tenderhit-collecte.timer tenderhit-collecte.service
-                                  - Sat 2026-12-19 03:00:03 CET 1h 59min ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                  - Sat 2026-12-19 05:00:00 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-17 07:48:28    P1005_59 : 17 opportunités · opportunités · 16 s · 2.2 Go
2026-12-17 07:48:37    P1005_60 : 4 opportunités · inchangé · 9 s · 2.4 Go
2026-12-17 07:49:04    P1005_75 : 42 opportunités · rapport et opportunités · 27 s · 2.1 Go
2026-12-17 07:49:15    P1005_76 : 6 opportunités · inchangé · 11 s · 2.6 Go
2026-12-17 07:49:24    P1005_80 : 3 opportunités · inchangé · 9 s · 2.6 Go
2026-12-17 07:49:38    P1005_93 : 13 opportunités · rapport et opportunités · 14 s · 2.2 Go
2026-12-17 07:50:43    P1006_01 : 0 opportunités · inchangé · 65 s · 5.1 Go
2026-12-17 07:51:54    P1006_69 : 0 opportunités · inchangé · 71 s · 5.2 Go
2026-12-17 07:53:08    P1007_38 : 15 opportunités · opportunités · 74 s · 5.5 Go
2026-12-17 07:53:16    P1008_27 : 5 opportunités · inchangé · 8 s · 2.6 Go
2026-12-17 07:53:24    P1008_28 : 3 opportunités · inchangé · 7 s · 2.4 Go
2026-12-17 07:53:44    P1008_75 : 24 opportunités · inchangé · 20 s · 2.1 Go
2026-12-17 07:53:55    P1008_77 : 20 opportunités · inchangé · 11 s · 2.2 Go
2026-12-17 07:54:07    P1008_78 : 10 opportunités · inchangé · 11 s · 2.2 Go
2026-12-17 07:54:17    P1008_91 : 16 opportunités · inchangé · 11 s · 2.3 Go
2026-12-17 07:54:30    P1008_92 : 10 opportunités · inchangé · 12 s · 2.2 Go
2026-12-17 07:54:43    P1008_93 : 12 opportunités · opportunités · 13 s · 2.3 Go
2026-12-17 07:54:54    P1008_94 : 9 opportunités · inchangé · 11 s · 2.3 Go
2026-12-17 07:55:07    P1008_95 : 9 opportunités · rapport et opportunités · 12 s · 2.4 Go
2026-12-17 07:55:07    mémoire par couple : pic 5.5 Go sur P1007_38 · puis P1006_69 5.2 Go, P1006_01 5.1 Go, M01_77 3.4 Go, M01_31 3.2 Go
2026-12-17 07:55:07    marché précédent : 188 appel(s) d'offres calculé(s) aujourd'hui, 5709 déjà en mémoire
2026-12-17 07:55:10    contrats des chaînes : 280 envoyé(s), 25 retiré(s), 3670 cité(s) au total
2026-12-17 07:55:10  2 ÉCHEC(S), 841 avis collectés, 445 couples recalculés, 167 republiés en 85.1 min
2026-12-17 08:00:19  Contrôle du 17/12 : rouge — 445 couples identiques au site ; collecte du matin : 2026-12-17 07:55:10  2 ÉCHEC(S), 841 avis collectés, 445 couples recalculés, 167 republiés en 85.1 min
2026-12-18 05:45:03  purge du disque faite : 2 élément(s), 0.27 Go libérés — fusions 1 (0.0 Go), photographies_controle 1 (0.26 Go)
2026-12-18 06:30:04  collecte des avis parus depuis le 17/12/2026 (complète)
2026-12-18 06:30:04    export parquet indisponible (HTTPError : 500 Server Error: Internal Server Error for url: https://boamp-datadila.opendatasoft.com/api/explore/v2.1/catalog/datasets/boamp/exports/parquet?where=dateparution+%3E%3D+date%272026-12-17%27)
2026-12-18 06:30:04    export jsonl indisponible (HTTPError : 500 Server Error: Internal Server Error for url: https://boamp-datadila.opendatasoft.com/api/explore/v2.1/catalog/datasets/boamp/exports/jsonl?where=dateparution+%3E%3D+date%272026-12-17%27)
2026-12-18 06:30:04  collecte ARRÊTÉE : RuntimeError : téléchargement du BOAMP impossible (exports parquet et jsonl en échec)
2026-12-18 20:57:07  M31_13 : demande en attente
2026-12-18 20:57:22    publié (édition 2026-12, 8 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 15 s
2026-12-18 20:57:56  tables du marché : 1 activité(s) envoyée(s), 0 inchangée(s), 81132 lignes en 19 paquets
2026-12-19 03:19:48  tables du marché : 22 activité(s) en erreur (C451, C455, C480, C481, C482, C483, C484, C485, C486, C487, C488, C489, C500, C501, C503, C504, C505, C506, C508, C511, C512, C513), nouvel essai 1/2 dans 120 s — C451 : erreur 500 ; C455 : erreur 500 ; C480 : erreur 500 ; C481 : erreur 500 ; C482 : erreur 500
2026-12-19 03:22:43  tables du marché : 308 activité(s) envoyée(s), 22 inchangée(s), 2455026 lignes en 969 paquets ; reprises : 1
2026-12-19 03:23:26  contrats : 1609217 contrats préparés en 43 s
2026-12-19 03:24:25  contrats : chaînage, 500000 contrats lus (58 s)
2026-12-19 03:24:55  contrats : chaînage, 1000000 contrats lus (88 s)
2026-12-19 03:26:31  contrats : chaînage, 1500000 contrats lus (185 s)
2026-12-19 03:27:06  contrats : 6481 contrats nouveaux, 84769 modifiés, 11601 disparus ; marché précédent à recalculer pour 1883 appels d'offres (1356 sans précédent chez un acheteur touché, 527 citant un contrat modifié ou disparu) ; 0 appels d'offres clos retirés de la mémoire
2026-12-19 03:27:07  contrats : 1609217 contrats (291379 doublons fusionnés), chaînage {'aucun': 1307361, 'sur': 188674, 'probable': 113182} en 263.4 s
```
