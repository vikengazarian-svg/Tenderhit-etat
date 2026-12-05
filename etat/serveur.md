# Serveur du moteur V2

Mis à jour le 05/12/2026 à 04:50 · publication : **EN SERVICE (publie sur le site)**

## 🟢 **Tout va bien**

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-05 04:49:03  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-04 07:36:11  OK, 745 avis collectés, 378 couples recalculés, 109 republiés en 66.2 min |
| Passe DECP hebdomadaire | 2026-12-05 04:48:09  Passe hebdomadaire DECP 2026-12-05_decp : terminée en 108.1 min, mémoire max 5871 Mo ; 381 couples recalculés, 0 bloqués par la garde ; 361 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-04 07:41:00  Contrôle du 04/12 : vert — 378 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.52 Go sur 7.6 · charge 0.00 · disque 39.0 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : +1.1 point(s) par semaine · 80 % dans **37.3 semaine(s)**

```
Mesure du 2026-12-05 04:48 :
  entrepot/sources                            3.59 Go
  entrepot/decp                               2.12 Go
  entrepot/boamp                              1.42 Go
  entrepot/passes                             1.30 Go
  entrepot/execution                          0.80 Go
  production/controles                        0.77 Go
  parallele                                   0.35 Go
  production/publies                          0.28 Go
  entrepot/marche                             0.26 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.20 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  entrepot/avis                                  3 Mo
  entrepot/tmp                                   3 Mo
  production/(fichiers)                          3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/mesures.jsonl                         2 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
Croissance par dossier (depuis 2026-11-27, 8.0 j), en Go par semaine :
  parallele                                     +0.31
  entrepot/execution                            +0.07
  entrepot/decp                                 +0.06
  entrepot/passes                               +0.06
  production/controles                          +0.05
  production/publies                            +0.03
Dernière purge (2026-12-05 04:48) : faite, 4 élément(s), 0.84 Go libérés · decp_telechargees 1 (0.28 Go) · fusions 1 (0.0 Go) · passes_decp 1 (0.31 Go) · photographies_controle 1 (0.25 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 04/12 07:36 | 745 | 378 | 109 | 0 | 66.2 min |
| 03/12 07:34 | 712 | 376 | 123 | 0 | 64.2 min |
| 02/12 07:31 | 604 | 367 | 102 | 0 | 61.8 min |
| 01/12 07:56 | 336 | 370 | 370 | 0 | 86.5 min |
| 30/11 07:51 | 284 | 366 | 68 | 0 | 81.8 min |
| 29/11 07:52 | 570 | 365 | 86 | 0 | 82.3 min |
| 28/11 07:52 | 449 | 365 | 50 | 0 | 82.1 min |
| 27/11 07:54 | 749 | 365 | 257 | 0 | 84.2 min |
| 26/11 07:31 | 719 | 365 | 101 | 0 | 61.2 min |
| 25/11 07:30 | 584 | 363 | 113 | 0 | 60.4 min |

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

Aucune pour l'instant.

### Contrôles quotidiens (14 derniers)

```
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
2026-12-02 07:36  Contrôle du 02/12 : vert — 370 couples identiques au site ; tâches à l'heure, site à jour
2026-12-03 07:39  Contrôle du 03/12 : vert — 376 couples identiques au site ; tâches à l'heure, site à jour
2026-12-04 07:41  Contrôle du 04/12 : vert — 378 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                            LEFT LAST                              PASSED UNIT                     ACTIVATES
Sat 2026-12-05 05:45:00 CET    54min Fri 2026-12-04 05:45:01 CET      23h ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-05 06:30:00 CET 1h 39min Fri 2026-12-04 06:30:01 CET      22h ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2026-12-12 03:00:00 CET   6 days Sat 2026-12-05 03:00:01 CET 1h 50min ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                  - Sat 2026-12-05 04:50:01 CET       1s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                  - Sat 2026-12-05 04:50:01 CET       1s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-04 07:34:34    P1005_35 : 13 opportunités · rapport et opportunités · 12 s · 2.2 Go
2026-12-04 07:34:43    P1005_56 : 8 opportunités · inchangé · 9 s · 2.5 Go
2026-12-04 07:34:59    P1005_59 : 18 opportunités · inchangé · 16 s · 2.0 Go
2026-12-04 07:35:08    P1005_60 : 2 opportunités · inchangé · 9 s · 2.5 Go
2026-12-04 07:35:34    P1005_75 : 42 opportunités · rapport et opportunités · 26 s · 2.0 Go
2026-12-04 07:35:45    P1005_76 : 5 opportunités · inchangé · 11 s · 2.3 Go
2026-12-04 07:35:54    P1005_80 : 2 opportunités · inchangé · 9 s · 2.4 Go
2026-12-04 07:36:08    P1005_93 : 13 opportunités · inchangé · 13 s · 2.1 Go
2026-12-04 07:36:08    mémoire par couple : pic 3.0 Go sur M01_94 · puis M01_76 2.9 Go, M01_77 2.9 Go, M01_35 2.9 Go, M01_83 2.9 Go
2026-12-04 07:36:08    marché précédent : 156 appel(s) d'offres calculé(s) aujourd'hui, 4309 déjà en mémoire
2026-12-04 07:36:11    contrats des chaînes : 66 envoyé(s), 29 retiré(s), 3397 cité(s) au total
2026-12-04 07:36:11  OK, 745 avis collectés, 378 couples recalculés, 109 republiés en 66.2 min
2026-12-04 07:41:00  Contrôle du 04/12 : vert — 378 couples identiques au site ; tâches à l'heure, site à jour
2026-12-04 07:41:03  M28_50 : demande en attente
2026-12-04 07:41:11    publié (édition 2026-12, 4 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 9 s
2026-12-04 11:14:04  M24_33 : demande en attente
2026-12-04 11:14:04    carte du 33 téléchargée
2026-12-04 11:14:16    publié (édition 2026-12, 12 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 12 s
2026-12-04 11:20:04  M24_FR : demande en attente
2026-12-04 11:24:15    publié (édition 2026-12, 325 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 251 s
2026-12-04 17:22:35  tables du marché : 4 activité(s) envoyée(s), 0 inchangée(s), 53186 lignes en 29 paquets
2026-12-04 22:08:52  tables du marché : 7 activité(s) en erreur (C451, C481, C484, C642, C710, C715, C720), nouvel essai 1/2 dans 120 s — C451 : erreur 500 ; C481 : erreur 500 ; C484 : erreur 500 ; C642 : erreur 500 ; C710 : erreur 500
2026-12-04 22:12:05  tables du marché : 10 activité(s) envoyée(s), 0 inchangée(s), 427044 lignes en 138 paquets ; reprises : 1
2026-12-04 22:14:50  tables du marché : 10 activité(s) envoyée(s), 0 inchangée(s), 122569 lignes en 70 paquets
2026-12-04 22:17:44  tables du marché : 10 activité(s) envoyée(s), 0 inchangée(s), 411474 lignes en 124 paquets
2026-12-04 22:22:07  tables du marché : 4 activité(s) envoyée(s), 0 inchangée(s), 516198 lignes en 118 paquets
2026-12-04 22:25:32  tables du marché : 3 activité(s) envoyée(s), 0 inchangée(s), 390862 lignes en 90 paquets
2026-12-04 22:28:15  tables du marché : 1 activité(s) envoyée(s), 0 inchangée(s), 38170 lignes en 12 paquets
2026-12-05 03:20:10  tables du marché : 1 activité(s) en erreur (C451), nouvel essai 1/2 dans 120 s — C451 : erreur 500
2026-12-05 03:22:44  tables du marché : 296 activité(s) envoyée(s), 31 inchangée(s), 2069976 lignes en 844 paquets ; reprises : 1
2026-12-05 03:23:27  contrats : 1611077 contrats préparés en 44 s
2026-12-05 03:24:27  contrats : chaînage, 500000 contrats lus (59 s)
2026-12-05 03:24:58  contrats : chaînage, 1000000 contrats lus (90 s)
2026-12-05 03:26:38  contrats : chaînage, 1500000 contrats lus (190 s)
2026-12-05 03:27:13  contrats : 1207 contrats nouveaux, 71628 modifiés, 314 disparus ; marché précédent à recalculer pour 1186 appels d'offres (1048 sans précédent chez un acheteur touché, 138 citant un contrat modifié ou disparu) ; 0 appels d'offres clos retirés de la mémoire
2026-12-05 03:27:14  contrats : 1611077 contrats (295063 doublons fusionnés), chaînage {'aucun': 1309460, 'sur': 187932, 'probable': 113685} en 270.1 s
2026-12-05 04:48:09  Passe hebdomadaire DECP 2026-12-05_decp : terminée en 108.1 min, mémoire max 5871 Mo ; 381 couples recalculés, 0 bloqués par la garde ; 361 couples publiés, tables d'aide publiées
2026-12-05 04:48:09  passe DECP, par étape : telecharger 0.4 min 0.1 Go · installer 0.0 min 0.1 Go · preparer 0.1 min 2.8 Go · chiffrer 0.9 min 1.6 Go · aides 0.3 min 1.6 Go · etiqueter 1.5 min 1.3 Go · marche 19.5 min 5.9 Go · contrats 4.5 min 3.8 Go · couples 69.7 min 3.2 Go · publier_aides 11.3 min 0.7 Go
2026-12-05 04:48:09  passe DECP, mémoire par couple : pic 3.2 Go sur M01_83 · puis M01_77 3.1 Go, M01_69 3.1 Go, M01_42 3.1 Go, M01_76 3.0 Go
2026-12-05 04:48:09  purge du disque faite : 4 élément(s), 0.84 Go libérés — decp_telechargees 1 (0.28 Go), fusions 1 (0.0 Go), passes_decp 1 (0.31 Go), photographies_controle 1 (0.25 Go)
```
