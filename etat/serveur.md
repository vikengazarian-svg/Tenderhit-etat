# Serveur du moteur V2

Mis à jour le 16/12/2026 à 18:00 · publication : **EN SERVICE (publie sur le site)**

## 🟢 **Tout va bien**

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-16 17:59:06  connexion OK, 1 couple(s) en attente : M14_38 |
| Collecte des appels d'offres | 2026-12-16 07:49:15  OK, 388 avis collectés, 423 couples recalculés, 114 republiés en 79.2 min |
| Passe DECP hebdomadaire | 2026-12-12 04:50:29  Passe hebdomadaire DECP 2026-12-12_decp : terminée en 110.4 min, mémoire max 4846 Mo ; 405 couples recalculés, 1 bloqués par la garde (C712_59) ; 387 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-16 07:54:27  Contrôle du 16/12 : vert — 423 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.52 Go sur 7.6 · charge 0.27 · disque 40.1 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : +0.6 point(s) par semaine · 80 % dans **72.5 semaine(s)**

```
Mesure du 2026-12-16 05:45 :
  entrepot/sources                            3.61 Go
  entrepot/decp                               2.14 Go
  entrepot/boamp                              1.43 Go
  entrepot/passes                             1.37 Go
  entrepot/execution                          0.83 Go
  production/controles                        0.79 Go
  parallele                                   0.35 Go
  production/publies                          0.29 Go
  entrepot/marche                             0.26 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.20 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  production/(fichiers)                          3 Mo
  entrepot/mesures.jsonl                         3 Mo
  entrepot/avis                                  3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
  production/rejeu                               0 Mo
Croissance par dossier (depuis 2026-12-09, 7.0 j), en Go par semaine :
  entrepot/passes                               +0.07
  entrepot/decp                                 +0.03
  entrepot/execution                            +0.02
  entrepot/boamp                                +0.01
  entrepot/sources                              +0.01
  production/controles                          +0.01
Dernière purge (2026-12-16 05:45) : faite, 3 élément(s), 0.27 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.26 Go) · tmp 1 (0.0 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 16/12 07:49 | 388 | 423 | 114 | 0 | 79.2 min |
| 15/12 07:47 | 482 | 410 | 122 | 0 | 77.8 min |
| 14/12 07:46 | 309 | 405 | 45 | 0 | 76.1 min |
| 13/12 07:45 | 589 | 405 | 114 | 0 | 75.2 min |
| 12/12 07:44 | 469 | 405 | 77 | 0 | 74.8 min |
| 11/12 07:45 | 777 | 405 | 118 | 0 | 75.6 min |
| 10/12 07:45 | 690 | 401 | 125 | 0 | 75.7 min |
| 09/12 08:01 | 253 | 397 | 119 | 0 | 75.7 min |
| 08/12 07:44 | 632 | 396 | 147 | 0 | 74.4 min |
| 07/12 07:43 | 299 | 392 | 75 | 0 | 73.7 min |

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

- 11:33 : (édition 2026-12, 10 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 16 s
- 17:59 : (édition 2026-12, 32 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 9 s

### Contrôles quotidiens (14 derniers)

```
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
2026-12-15 07:53  Contrôle du 15/12 : vert — 410 couples identiques au site ; tâches à l'heure, site à jour
2026-12-16 07:54  Contrôle du 16/12 : vert — 423 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                          LEFT LAST                            PASSED UNIT                     ACTIVATES
Thu 2026-12-17 05:45:00 CET    11h Wed 2026-12-16 05:45:03 CET    12h ago tenderhit-purge.timer    tenderhit-purge.service
Thu 2026-12-17 06:30:00 CET    12h Wed 2026-12-16 06:30:03 CET    11h ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2026-12-19 03:00:00 CET 2 days Sat 2026-12-12 03:00:03 CET 4 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Wed 2026-12-16 18:00:03 CET     2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Wed 2026-12-16 18:00:03 CET     2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-16 07:36:50    M33_85 : 8 opportunités · rapport et opportunités · 9 s · 2.5 Go
2026-12-16 07:41:10    M33_FR : 460 opportunités · rapport et opportunités · 261 s · 2.6 Go
2026-12-16 07:41:21    M34_33 : 24 opportunités · rapport et opportunités · 11 s · 2.3 Go
2026-12-16 07:41:32    M37_13 : 9 opportunités · rapport et opportunités · 11 s · 2.4 Go
2026-12-16 07:41:39    M37_17 : 14 opportunités · inchangé · 7 s · 2.3 Go
2026-12-16 07:41:50    M37_33 : 17 opportunités · rapport et opportunités · 10 s · 2.3 Go
2026-12-16 07:41:57    M37_63 : 9 opportunités · rapport et opportunités · 7 s · 2.3 Go
2026-12-16 07:42:10    M37_75 : 28 opportunités · rapport et opportunités · 13 s · 2.4 Go
2026-12-16 07:42:19    M37_77 : 10 opportunités · rapport et opportunités · 9 s · 2.4 Go
2026-12-16 07:42:27    M37_94 : 7 opportunités · inchangé · 8 s · 2.4 Go
2026-12-16 07:42:40    M39_13 : 12 opportunités · rapport et opportunités · 14 s · 2.5 Go
2026-12-16 07:42:51    M40_05 : 0 opportunités · inchangé · 11 s · 2.3 Go
2026-12-16 07:42:58    M40_76 : 2 opportunités · inchangé · 7 s · 2.3 Go
2026-12-16 07:43:12    M44_01 : 0 opportunités · rapport et opportunités · 14 s · 2.3 Go
2026-12-16 07:43:19    M44_69 : 0 opportunités · inchangé · 7 s · 2.3 Go
2026-12-16 07:43:29    P1005_14 : 1 opportunités · inchangé · 10 s · 2.5 Go
2026-12-16 07:43:38    P1005_22 : 13 opportunités · inchangé · 9 s · 2.3 Go
2026-12-16 07:43:46    P1005_27 : 1 opportunités · inchangé · 8 s · 2.5 Go
2026-12-16 07:43:56    P1005_29 : 10 opportunités · inchangé · 9 s · 2.4 Go
2026-12-16 07:44:07    P1005_35 : 16 opportunités · inchangé · 11 s · 2.4 Go
2026-12-16 07:44:16    P1005_56 : 5 opportunités · inchangé · 9 s · 2.5 Go
2026-12-16 07:44:34    P1005_59 : 17 opportunités · rapport et opportunités · 18 s · 2.2 Go
2026-12-16 07:44:43    P1005_60 : 4 opportunités · inchangé · 9 s · 2.5 Go
2026-12-16 07:45:10    P1005_75 : 40 opportunités · rapport et opportunités · 26 s · 2.1 Go
2026-12-16 07:45:22    P1005_76 : 6 opportunités · opportunités · 3 identifiants DECP raccourcis · 12 s · 2.6 Go
2026-12-16 07:45:30    P1005_80 : 3 opportunités · inchangé · 9 s · 2.5 Go
2026-12-16 07:45:43    P1005_93 : 14 opportunités · inchangé · 13 s · 2.1 Go
2026-12-16 07:46:48    P1006_01 : 0 opportunités · inchangé · 64 s · 4.9 Go
2026-12-16 07:47:59    P1006_69 : 0 opportunités · inchangé · 72 s · 4.8 Go
2026-12-16 07:49:10    P1007_38 : 15 opportunités · inchangé · 71 s · 4.9 Go
2026-12-16 07:49:10    mémoire par couple : pic 4.9 Go sur P1006_01 · puis P1007_38 4.9 Go, P1006_69 4.8 Go, M01_83 3.2 Go, M01_77 3.1 Go
2026-12-16 07:49:10    marché précédent : 91 appel(s) d'offres calculé(s) aujourd'hui, 5433 déjà en mémoire
2026-12-16 07:49:15    contrats des chaînes : 46 envoyé(s), 32 retiré(s), 3415 cité(s) au total
2026-12-16 07:49:15  OK, 388 avis collectés, 423 couples recalculés, 114 republiés en 79.2 min
2026-12-16 07:54:27  Contrôle du 16/12 : vert — 423 couples identiques au site ; tâches à l'heure, site à jour
2026-12-16 11:33:07  M37_59 : demande en attente
2026-12-16 11:33:23    publié (édition 2026-12, 10 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 16 s
2026-12-16 17:59:07  M14_38 : demande en attente
2026-12-16 17:59:16    publié (édition 2026-12, 32 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 9 s
2026-12-16 17:59:32  tables du marché : 1 activité(s) envoyée(s), 0 inchangée(s), 33961 lignes en 11 paquets
```
