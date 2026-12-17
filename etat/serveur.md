# Serveur du moteur V2

Mis à jour le 17/12/2026 à 06:00 · publication : **EN SERVICE (publie sur le site)**

## 🟢 **Tout va bien**

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-17 05:59:05  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-16 07:49:15  OK, 388 avis collectés, 423 couples recalculés, 114 republiés en 79.2 min |
| Passe DECP hebdomadaire | 2026-12-12 04:50:29  Passe hebdomadaire DECP 2026-12-12_decp : terminée en 110.4 min, mémoire max 4846 Mo ; 405 couples recalculés, 1 bloqués par la garde (C712_59) ; 387 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-16 07:54:27  Contrôle du 16/12 : vert — 423 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.52 Go sur 7.6 · charge 0.01 · disque 39.7 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : +0.6 point(s) par semaine · 80 % dans **73.3 semaine(s)**

```
Mesure du 2026-12-17 05:45 :
  entrepot/sources                            3.61 Go
  entrepot/decp                               2.14 Go
  entrepot/boamp                              1.44 Go
  entrepot/passes                             1.37 Go
  entrepot/execution                          0.84 Go
  production/controles                        0.79 Go
  parallele                                   0.35 Go
  production/publies                          0.30 Go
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
  entrepot/tmp                                   1 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
Croissance par dossier (depuis 2026-12-10, 7.0 j), en Go par semaine :
  entrepot/passes                               +0.07
  entrepot/decp                                 +0.03
  entrepot/execution                            +0.03
  entrepot/boamp                                +0.01
  entrepot/sources                              +0.01
  production/publies                            +0.01
Dernière purge (2026-12-17 05:45) : faite, 2 élément(s), 0.26 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.26 Go)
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

Aucune pour l'instant.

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
NEXT                             LEFT LAST                            PASSED UNIT                     ACTIVATES
Thu 2026-12-17 06:30:00 CET     29min Wed 2026-12-16 06:30:03 CET    23h ago tenderhit-collecte.timer tenderhit-collecte.service
Fri 2026-12-18 05:45:00 CET       23h Thu 2026-12-17 05:45:03 CET  15min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2026-12-19 03:00:00 CET 1 day 20h Sat 2026-12-12 03:00:03 CET 5 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                   - Thu 2026-12-17 06:00:03 CET     2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                   - Thu 2026-12-17 06:00:03 CET     2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-16 23:48:19    publié (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 13 s
2026-12-16 23:48:20  M02_28 : demande en attente
2026-12-16 23:48:20    carte du 28 téléchargée
2026-12-16 23:48:32    publié (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 12 s
2026-12-16 23:48:32  M02_75 : demande en attente
2026-12-16 23:48:44    publié (édition 2026-12, 13 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 12 s
2026-12-16 23:48:45  M02_77 : demande en attente
2026-12-16 23:49:00    publié (édition 2026-12, 6 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 15 s
2026-12-16 23:49:00  M02_91 : demande en attente
2026-12-16 23:49:15    publié (édition 2026-12, 7 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 15 s
2026-12-16 23:49:15  M02_92 : demande en attente
2026-12-16 23:49:30    publié (édition 2026-12, 3 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 15 s
2026-12-16 23:49:30  M02_93 : demande en attente
2026-12-16 23:49:45    publié (édition 2026-12, 6 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 15 s
2026-12-16 23:49:45  M02_94 : demande en attente
2026-12-16 23:50:00    publié (édition 2026-12, 5 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 14 s
2026-12-16 23:50:00  M02_95 : demande en attente
2026-12-16 23:50:15    publié (édition 2026-12, 4 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 15 s
2026-12-16 23:50:22  P1008_27 : demande en attente
2026-12-16 23:50:33    publié (édition 2026-12, 5 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 11 s
2026-12-16 23:50:33  P1008_28 : demande en attente
2026-12-16 23:50:43    publié (édition 2026-12, 3 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 10 s
2026-12-16 23:50:43  P1008_75 : demande en attente
2026-12-16 23:51:10    publié (édition 2026-12, 24 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 27 s
2026-12-16 23:51:10  P1008_77 : demande en attente
2026-12-16 23:51:26    publié (édition 2026-12, 20 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 15 s
2026-12-16 23:51:26  P1008_78 : demande en attente
2026-12-16 23:51:39    publié (édition 2026-12, 10 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 14 s
2026-12-16 23:51:40  P1008_91 : demande en attente
2026-12-16 23:51:54    publié (édition 2026-12, 16 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 14 s
2026-12-16 23:51:54  P1008_92 : demande en attente
2026-12-16 23:52:09    publié (édition 2026-12, 10 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 15 s
2026-12-16 23:52:09  P1008_93 : demande en attente
2026-12-16 23:52:23    publié (édition 2026-12, 12 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 14 s
2026-12-16 23:52:23  P1008_94 : demande en attente
2026-12-16 23:52:37    publié (édition 2026-12, 9 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 14 s
2026-12-16 23:52:38  P1008_95 : demande en attente
2026-12-16 23:52:51    publié (édition 2026-12, 8 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 14 s
2026-12-16 23:52:51  tables du marché : 0 activité(s) envoyée(s), 0 inchangée(s), 0 lignes en 0 paquets
2026-12-17 05:45:03  purge du disque faite : 2 élément(s), 0.26 Go libérés — fusions 1 (0.0 Go), photographies_controle 1 (0.26 Go)
```
