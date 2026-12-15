# Serveur du moteur V2

Mis à jour le 15/12/2026 à 22:00 · publication : **EN SERVICE (publie sur le site)**

## 🟢 **Tout va bien**

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-15 21:59:06  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-15 07:47:51  OK, 482 avis collectés, 410 couples recalculés, 122 republiés en 77.8 min |
| Passe DECP hebdomadaire | 2026-12-12 04:50:29  Passe hebdomadaire DECP 2026-12-12_decp : terminée en 110.4 min, mémoire max 4846 Mo ; 405 couples recalculés, 1 bloqués par la garde (C712_59) ; 387 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-15 07:53:08  Contrôle du 15/12 : vert — 410 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.52 Go sur 7.6 · charge 0.00 · disque 40.1 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : +0.3 point(s) par semaine · 80 % dans **114.0 semaine(s)**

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
| 15/12 07:47 | 482 | 410 | 122 | 0 | 77.8 min |
| 14/12 07:46 | 309 | 405 | 45 | 0 | 76.1 min |
| 13/12 07:45 | 589 | 405 | 114 | 0 | 75.2 min |
| 12/12 07:44 | 469 | 405 | 77 | 0 | 74.8 min |
| 11/12 07:45 | 777 | 405 | 118 | 0 | 75.6 min |
| 10/12 07:45 | 690 | 401 | 125 | 0 | 75.7 min |
| 09/12 08:01 | 253 | 397 | 119 | 0 | 75.7 min |
| 08/12 07:44 | 632 | 396 | 147 | 0 | 74.4 min |
| 07/12 07:43 | 299 | 392 | 75 | 0 | 73.7 min |
| 06/12 07:38 | 572 | 383 | 127 | 0 | 68.5 min |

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

- 09:37 : (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 6 s
- 09:37 : (édition 2026-12, 3 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 7 s
- 09:37 : (édition 2026-12, 4 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 7 s
- 09:37 : (édition 2026-12, 12 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 10 s
- 09:37 : (édition 2026-12, 2 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 7 s
- 09:37 : (édition 2026-12, 1 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 10 s
- 09:38 : (édition 2026-12, 1 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 9 s
- 09:38 : (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 10 s
- 09:38 : (édition 2026-12, 1 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 7 s
- 09:38 : (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 8 s
- 11:13 : (édition 2026-12, 12 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 10 s
- 11:13 : (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 8 s
- 14:58 : (édition 2026-12, 7 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 9 s

### Contrôles quotidiens (14 derniers)

```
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
2026-12-15 07:53  Contrôle du 15/12 : vert — 410 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                          LEFT LAST                            PASSED UNIT                     ACTIVATES
Wed 2026-12-16 05:45:00 CET     7h Tue 2026-12-15 05:45:03 CET    16h ago tenderhit-purge.timer    tenderhit-purge.service
Wed 2026-12-16 06:30:00 CET     8h Tue 2026-12-15 06:30:03 CET    15h ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2026-12-19 03:00:00 CET 3 days Sat 2026-12-12 03:00:03 CET 3 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Tue 2026-12-15 22:00:03 CET     2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Tue 2026-12-15 22:00:03 CET     2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-15 07:43:43    P1005_75 : 42 opportunités · opportunités · 24 s · 2.1 Go
2026-12-15 07:43:54    P1005_76 : 6 opportunités · inchangé · 12 s · 2.4 Go
2026-12-15 07:44:03    P1005_80 : 3 opportunités · inchangé · 9 s · 2.3 Go
2026-12-15 07:44:17    P1005_93 : 14 opportunités · rapport et opportunités · 14 s · 2.0 Go
2026-12-15 07:45:23    P1006_01 : 0 opportunités · inchangé · 66 s · 5.1 Go
2026-12-15 07:46:35    P1006_69 : 0 opportunités · inchangé · 71 s · 5.0 Go
2026-12-15 07:47:48    P1007_38 : 15 opportunités · rapport et opportunités · 73 s · 4.8 Go
2026-12-15 07:47:48    mémoire par couple : pic 5.1 Go sur P1006_01 · puis P1006_69 5.0 Go, P1007_38 4.8 Go, M01_14 3.2 Go, M01_31 3.1 Go
2026-12-15 07:47:48    marché précédent : 47 appel(s) d'offres calculé(s) aujourd'hui, 5363 déjà en mémoire
2026-12-15 07:47:51    contrats des chaînes : 32 envoyé(s), 48 retiré(s), 3401 cité(s) au total
2026-12-15 07:47:51  OK, 482 avis collectés, 410 couples recalculés, 122 republiés en 77.8 min
2026-12-15 07:53:08  Contrôle du 15/12 : vert — 410 couples identiques au site ; tâches à l'heure, site à jour
2026-12-15 09:37:07  C713_16 : demande en attente
2026-12-15 09:37:14    publié (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 6 s
2026-12-15 09:37:14  C713_17 : demande en attente
2026-12-15 09:37:21    publié (édition 2026-12, 3 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 7 s
2026-12-15 09:37:22  C713_25 : demande en attente
2026-12-15 09:37:29    publié (édition 2026-12, 4 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 7 s
2026-12-15 09:37:29  C713_33 : demande en attente
2026-12-15 09:37:39    publié (édition 2026-12, 12 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 10 s
2026-12-15 09:37:40  C713_87 : demande en attente
2026-12-15 09:37:46    publié (édition 2026-12, 2 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 7 s
2026-12-15 09:37:47  C714_16 : demande en attente
2026-12-15 09:37:57    publié (édition 2026-12, 1 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 10 s
2026-12-15 09:37:57  C714_17 : demande en attente
2026-12-15 09:38:06    publié (édition 2026-12, 1 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 9 s
2026-12-15 09:38:06  C714_25 : demande en attente
2026-12-15 09:38:16    publié (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 10 s
2026-12-15 09:38:16  C714_33 : demande en attente
2026-12-15 09:38:24    publié (édition 2026-12, 1 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 7 s
2026-12-15 09:38:24  C714_87 : demande en attente
2026-12-15 09:38:32    publié (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 8 s
2026-12-15 09:38:45  tables du marché : 1 activité(s) envoyée(s), 0 inchangée(s), 15380 lignes en 8 paquets
2026-12-15 11:13:06  C712_33 : demande en attente
2026-12-15 11:13:16    publié (édition 2026-12, 12 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 10 s
2026-12-15 11:13:16  C715_33 : demande en attente
2026-12-15 11:13:24    publié (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 8 s
2026-12-15 14:58:08  M06_34 : demande en attente
2026-12-15 14:58:17    publié (édition 2026-12, 7 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 9 s
2026-12-15 14:58:28  tables du marché : 1 activité(s) envoyée(s), 0 inchangée(s), 15747 lignes en 7 paquets
```
