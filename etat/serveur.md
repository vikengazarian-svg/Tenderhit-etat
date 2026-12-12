# Serveur du moteur V2

Mis à jour le 12/12/2026 à 04:52 · publication : **EN SERVICE (publie sur le site)**

## 🟢 **Tout va bien**

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-12 04:51:05  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-11 07:45:37  OK, 777 avis collectés, 405 couples recalculés, 118 republiés en 75.6 min |
| Passe DECP hebdomadaire | 2026-12-12 04:50:29  Passe hebdomadaire DECP 2026-12-12_decp : terminée en 110.4 min, mémoire max 4846 Mo ; 405 couples recalculés, 1 bloqués par la garde (C712_59) ; 387 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-11 07:50:43  Contrôle du 11/12 : vert — 405 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.5 Go sur 7.6 · charge 0.00 · disque 39.4 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : -0.2 point(s) par semaine · pas de hausse

```
Mesure du 2026-12-12 04:50 :
  entrepot/sources                            3.61 Go
  entrepot/decp                               2.14 Go
  entrepot/boamp                              1.43 Go
  entrepot/passes                             1.37 Go
  entrepot/execution                          0.82 Go
  production/controles                        0.79 Go
  parallele                                   0.35 Go
  production/publies                          0.28 Go
  entrepot/marche                             0.26 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.20 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  entrepot/tmp                                   3 Mo
  production/(fichiers)                          3 Mo
  entrepot/avis                                  3 Mo
  entrepot/mesures.jsonl                         3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
Croissance par dossier (depuis 2026-12-05, 7.0 j), en Go par semaine :
  entrepot/passes                               +0.07
  entrepot/decp                                 +0.03
  entrepot/execution                            +0.02
  production/controles                          +0.02
  entrepot/boamp                                +0.01
  entrepot/sources                              +0.01
Dernière purge (2026-12-12 04:50) : faite, 4 élément(s), 0.84 Go libérés · decp_telechargees 1 (0.28 Go) · fusions 1 (0.0 Go) · passes_decp 1 (0.3 Go) · photographies_controle 1 (0.26 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 11/12 07:45 | 777 | 405 | 118 | 0 | 75.6 min |
| 10/12 07:45 | 690 | 401 | 125 | 0 | 75.7 min |
| 09/12 08:01 | 253 | 397 | 119 | 0 | 75.7 min |
| 08/12 07:44 | 632 | 396 | 147 | 0 | 74.4 min |
| 07/12 07:43 | 299 | 392 | 75 | 0 | 73.7 min |
| 06/12 07:38 | 572 | 383 | 127 | 0 | 68.5 min |
| 05/12 07:37 | 433 | 381 | 59 | 0 | 67.7 min |
| 04/12 07:36 | 745 | 378 | 109 | 0 | 66.2 min |
| 03/12 07:34 | 712 | 376 | 123 | 0 | 64.2 min |
| 02/12 07:31 | 604 | 367 | 102 | 0 | 61.8 min |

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
2026-12-08 07:49  Contrôle du 08/12 : vert — 396 couples identiques au site ; tâches à l'heure, site à jour
2026-12-09 08:06  Contrôle du 09/12 : vert — 401 couples identiques au site ; tâches à l'heure, site à jour
2026-12-10 07:50  Contrôle du 10/12 : vert — 401 couples identiques au site ; tâches à l'heure, site à jour
2026-12-11 07:50  Contrôle du 11/12 : vert — 405 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                            LEFT LAST                              PASSED UNIT                     ACTIVATES
Sat 2026-12-12 05:45:00 CET    52min Fri 2026-12-11 05:45:03 CET      23h ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-12 06:30:00 CET 1h 37min Fri 2026-12-11 06:30:03 CET      22h ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2026-12-19 03:00:00 CET   6 days Sat 2026-12-12 03:00:03 CET 1h 52min ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                  - Sat 2026-12-12 04:52:03 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                  - Sat 2026-12-12 04:52:03 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-11 07:38:29    M37_33 : 16 opportunités · rapport et opportunités · 10 s · 2.3 Go
2026-12-11 07:38:35    M37_63 : 8 opportunités · inchangé · 6 s · 2.3 Go
2026-12-11 07:38:48    M37_75 : 23 opportunités · rapport et opportunités · 12 s · 2.2 Go
2026-12-11 07:39:01    M39_13 : 10 opportunités · rapport et opportunités · 13 s · 2.6 Go
2026-12-11 07:39:12    M40_05 : 0 opportunités · rapport et opportunités · 12 s · 2.3 Go
2026-12-11 07:39:19    M40_76 : 2 opportunités · inchangé · 6 s · 2.3 Go
2026-12-11 07:39:33    M44_01 : 0 opportunités · rapport et opportunités · 14 s · 2.3 Go
2026-12-11 07:39:40    M44_69 : 0 opportunités · rapport et opportunités · 8 s · 2.1 Go
2026-12-11 07:39:50    P1005_14 : 2 opportunités · inchangé · 9 s · 2.4 Go
2026-12-11 07:39:58    P1005_22 : 9 opportunités · inchangé · 9 s · 2.3 Go
2026-12-11 07:40:07    P1005_27 : 1 opportunités · inchangé · 8 s · 2.4 Go
2026-12-11 07:40:17    P1005_29 : 9 opportunités · rapport et opportunités · 10 s · 2.4 Go
2026-12-11 07:40:28    P1005_35 : 16 opportunités · inchangé · 11 s · 2.4 Go
2026-12-11 07:40:37    P1005_56 : 7 opportunités · inchangé · 9 s · 2.4 Go
2026-12-11 07:40:52    P1005_59 : 17 opportunités · inchangé · 15 s · 2.1 Go
2026-12-11 07:41:02    P1005_60 : 3 opportunités · inchangé · 9 s · 2.6 Go
2026-12-11 07:41:25    P1005_75 : 41 opportunités · inchangé · 23 s · 2.0 Go
2026-12-11 07:41:37    P1005_76 : 6 opportunités · rapport et opportunités · 3 identifiants DECP raccourcis · 12 s · 2.4 Go
2026-12-11 07:41:46    P1005_80 : 3 opportunités · inchangé · 8 s · 2.5 Go
2026-12-11 07:41:58    P1005_93 : 15 opportunités · inchangé · 13 s · 2.1 Go
2026-12-11 07:43:05    P1006_01 : 0 opportunités · inchangé · 66 s · 4.8 Go
2026-12-11 07:44:18    P1006_69 : 0 opportunités · inchangé · 74 s · 5.3 Go
2026-12-11 07:45:33    P1007_38 : 16 opportunités · inchangé · 75 s · 5.4 Go
2026-12-11 07:45:33    mémoire par couple : pic 5.4 Go sur P1007_38 · puis P1006_69 5.3 Go, P1006_01 4.8 Go, M01_27 3.2 Go, M01_77 3.1 Go
2026-12-11 07:45:33    marché précédent : 123 appel(s) d'offres calculé(s) aujourd'hui, 5250 déjà en mémoire
2026-12-11 07:45:37    contrats des chaînes : 40 envoyé(s), 46 retiré(s), 3390 cité(s) au total
2026-12-11 07:45:37  OK, 777 avis collectés, 405 couples recalculés, 118 republiés en 75.6 min
2026-12-11 07:50:43  Contrôle du 11/12 : vert — 405 couples identiques au site ; tâches à l'heure, site à jour
2026-12-12 03:16:43  tables du marché : 299 activité(s) envoyée(s), 30 inchangée(s), 2291099 lignes en 910 paquets
2026-12-12 03:17:25  contrats : 1614337 contrats préparés en 42 s
2026-12-12 03:18:24  contrats : chaînage, 500000 contrats lus (58 s)
2026-12-12 03:18:54  contrats : chaînage, 1000000 contrats lus (88 s)
2026-12-12 03:20:32  contrats : chaînage, 1500000 contrats lus (186 s)
2026-12-12 03:21:07  contrats : 3570 contrats nouveaux, 77503 modifiés, 310 disparus ; marché précédent à recalculer pour 1559 appels d'offres (1341 sans précédent chez un acheteur touché, 218 citant un contrat modifié ou disparu) ; 0 appels d'offres clos retirés de la mémoire
2026-12-12 03:21:08  contrats : 1614337 contrats (295322 doublons fusionnés), chaînage {'aucun': 1311508, 'probable': 114110, 'sur': 188719} en 265.3 s
2026-12-12 04:50:29  Passe hebdomadaire DECP 2026-12-12_decp : terminée en 110.4 min, mémoire max 4846 Mo ; 405 couples recalculés, 1 bloqués par la garde (C712_59) ; 387 couples publiés, tables d'aide publiées
2026-12-12 04:50:29  garde : C712_59 bloqué — sortants_changes_pct 41.7 % (seuil 15 %)
2026-12-12 04:50:29  passe DECP, par étape : telecharger 0.2 min 0.1 Go · installer 0.0 min 0.1 Go · preparer 0.1 min 2.2 Go · chiffrer 0.9 min 1.6 Go · aides 0.3 min 1.6 Go · etiqueter 1.5 min 1.3 Go · marche 13.6 min 4.3 Go · contrats 4.4 min 3.7 Go · couples 78.0 min 4.8 Go · publier_aides 11.3 min 0.7 Go
2026-12-12 04:50:29  passe DECP, mémoire par couple : pic 4.9 Go sur P1007_38 · puis P1006_69 4.9 Go, P1006_01 4.9 Go, M01_83 3.1 Go, M01_74 3.1 Go
2026-12-12 04:50:29  purge du disque faite : 4 élément(s), 0.84 Go libérés — decp_telechargees 1 (0.28 Go), fusions 1 (0.0 Go), passes_decp 1 (0.3 Go), photographies_controle 1 (0.26 Go)
```
