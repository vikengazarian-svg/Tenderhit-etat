# Serveur du moteur V2

Mis à jour le 08/12/2026 à 21:00 · publication : **EN SERVICE (publie sur le site)**

## 🟢 **Tout va bien**

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-08 20:59:04  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-08 07:44:27  OK, 632 avis collectés, 396 couples recalculés, 147 republiés en 74.4 min |
| Passe DECP hebdomadaire | 2026-12-05 04:48:09  Passe hebdomadaire DECP 2026-12-05_decp : terminée en 108.1 min, mémoire max 5871 Mo ; 381 couples recalculés, 0 bloqués par la garde ; 361 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-08 07:49:29  Contrôle du 08/12 : vert — 396 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.52 Go sur 7.6 · charge 0.00 · disque 39.8 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : +1.1 point(s) par semaine · 80 % dans **35.0 semaine(s)**

```
Mesure du 2026-12-08 05:45 :
  entrepot/sources                            3.60 Go
  entrepot/decp                               2.12 Go
  entrepot/boamp                              1.42 Go
  entrepot/passes                             1.30 Go
  entrepot/execution                          0.81 Go
  production/controles                        0.79 Go
  parallele                                   0.35 Go
  production/publies                          0.28 Go
  entrepot/marche                             0.26 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.20 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  entrepot/avis                                  3 Mo
  production/(fichiers)                          3 Mo
  logs                                           3 Mo
  entrepot/mesures.jsonl                         3 Mo
  entrepot/sirene                                2 Mo
  entrepot/tmp                                   2 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
Croissance par dossier (depuis 2026-12-01, 7.0 j), en Go par semaine :
  entrepot/execution                            +0.08
  entrepot/passes                               +0.05
  production/publies                            +0.04
  entrepot/decp                                 +0.03
  entrepot/sources                              +0.02
  entrepot/boamp                                +0.01
Dernière purge (2026-12-08 05:45) : faite, 2 élément(s), 0.26 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.26 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 08/12 07:44 | 632 | 396 | 147 | 0 | 74.4 min |
| 07/12 07:43 | 299 | 392 | 75 | 0 | 73.7 min |
| 06/12 07:38 | 572 | 383 | 127 | 0 | 68.5 min |
| 05/12 07:37 | 433 | 381 | 59 | 0 | 67.7 min |
| 04/12 07:36 | 745 | 378 | 109 | 0 | 66.2 min |
| 03/12 07:34 | 712 | 376 | 123 | 0 | 64.2 min |
| 02/12 07:31 | 604 | 367 | 102 | 0 | 61.8 min |
| 01/12 07:56 | 336 | 370 | 370 | 0 | 86.5 min |
| 30/11 07:51 | 284 | 366 | 68 | 0 | 81.8 min |
| 29/11 07:52 | 570 | 365 | 86 | 0 | 82.3 min |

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

- 10:40 : (édition 2026-12, 4 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 10 s
- 10:40 : (édition 2026-12, 4 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 12 s
- 16:14 : (édition 2026-12, 2 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 9 s
- 16:17 : (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 10 s
- 19:08 : (édition 2026-12, 8 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 10 s

### Contrôles quotidiens (14 derniers)

```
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
2026-12-05 07:42  Contrôle du 05/12 : vert — 381 couples identiques au site ; tâches à l'heure, site à jour
2026-12-06 07:43  Contrôle du 06/12 : vert — 383 couples identiques au site ; tâches à l'heure, site à jour
2026-12-07 07:48  Contrôle du 07/12 : vert — 392 couples identiques au site ; tâches à l'heure, site à jour
2026-12-08 07:49  Contrôle du 08/12 : vert — 396 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                          LEFT LAST                            PASSED UNIT                     ACTIVATES
Wed 2026-12-09 05:45:00 CET     8h Tue 2026-12-08 05:45:01 CET    15h ago tenderhit-purge.timer    tenderhit-purge.service
Wed 2026-12-09 06:30:00 CET     9h Tue 2026-12-08 06:30:01 CET    14h ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2026-12-12 03:00:00 CET 3 days Sat 2026-12-05 03:00:01 CET 3 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Tue 2026-12-08 21:00:01 CET     2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Tue 2026-12-08 21:00:01 CET     2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-08 07:37:48    M37_75 : 22 opportunités · rapport et opportunités · 12 s · 2.2 Go
2026-12-08 07:38:02    M39_13 : 8 opportunités · rapport et opportunités · 13 s · 2.5 Go
2026-12-08 07:38:12    M40_05 : 0 opportunités · inchangé · 10 s · 2.2 Go
2026-12-08 07:38:18    M40_76 : 1 opportunités · inchangé · 6 s · 2.1 Go
2026-12-08 07:38:32    M44_01 : 0 opportunités · inchangé · 13 s · 2.3 Go
2026-12-08 07:38:39    M44_69 : 0 opportunités · inchangé · 7 s · 2.2 Go
2026-12-08 07:38:48    P1005_14 : 2 opportunités · inchangé · 9 s · 2.2 Go
2026-12-08 07:38:57    P1005_22 : 6 opportunités · inchangé · 9 s · 2.5 Go
2026-12-08 07:39:05    P1005_27 : 1 opportunités · inchangé · 8 s · 2.3 Go
2026-12-08 07:39:14    P1005_29 : 7 opportunités · inchangé · 9 s · 2.3 Go
2026-12-08 07:39:26    P1005_35 : 14 opportunités · rapport et opportunités · 12 s · 2.4 Go
2026-12-08 07:39:36    P1005_56 : 6 opportunités · rapport et opportunités · 10 s · 2.4 Go
2026-12-08 07:39:53    P1005_59 : 17 opportunités · rapport et opportunités · 17 s · 2.1 Go
2026-12-08 07:40:02    P1005_60 : 3 opportunités · inchangé · 9 s · 2.3 Go
2026-12-08 07:40:28    P1005_75 : 43 opportunités · rapport et opportunités · 26 s · 2.0 Go
2026-12-08 07:40:39    P1005_76 : 5 opportunités · inchangé · 11 s · 2.3 Go
2026-12-08 07:40:48    P1005_80 : 3 opportunités · inchangé · 9 s · 2.4 Go
2026-12-08 07:41:01    P1005_93 : 15 opportunités · inchangé · 13 s · 2.1 Go
2026-12-08 07:42:03    P1006_01 : 0 opportunités · inchangé · 63 s · 5.1 Go
2026-12-08 07:43:12    P1006_69 : 0 opportunités · inchangé · 69 s · 5.1 Go
2026-12-08 07:44:24    P1007_38 : 16 opportunités · rapport et opportunités · 72 s · 5.0 Go
2026-12-08 07:44:24    mémoire par couple : pic 5.1 Go sur P1006_01 · puis P1006_69 5.1 Go, P1007_38 5.0 Go, M01_83 3.4 Go, M01_69 3.1 Go
2026-12-08 07:44:24    marché précédent : 86 appel(s) d'offres calculé(s) aujourd'hui, 4933 déjà en mémoire
2026-12-08 07:44:27    contrats des chaînes : 42 envoyé(s), 71 retiré(s), 3421 cité(s) au total
2026-12-08 07:44:27  OK, 632 avis collectés, 396 couples recalculés, 147 republiés en 74.4 min
2026-12-08 07:49:29  Contrôle du 08/12 : vert — 396 couples identiques au site ; tâches à l'heure, site à jour
2026-12-08 10:40:05  M25_27 : demande en attente
2026-12-08 10:40:15    publié (édition 2026-12, 4 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 10 s
2026-12-08 10:40:15  M25_76 : demande en attente
2026-12-08 10:40:27    publié (édition 2026-12, 4 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 12 s
2026-12-08 10:41:02  tables du marché : 1 activité(s) envoyée(s), 0 inchangée(s), 71798 lignes en 18 paquets
2026-12-08 16:14:04  M23_21 : demande en attente
2026-12-08 16:14:13    publié (édition 2026-12, 2 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 9 s
2026-12-08 16:17:04  C281_21 : demande en attente
2026-12-08 16:17:14    publié (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 10 s
2026-12-08 16:17:16  tables du marché : 1 activité(s) envoyée(s), 0 inchangée(s), 589 lignes en 6 paquets
2026-12-08 18:26:06    retrait DCE ca629a4d-4b84-4914-8481-70bee252f6ee : fait (atexo/megalis, 15272614 octets, 7 pièce(s))
2026-12-08 18:26:06  retrait DCE (retraits) : {"etat": "ok", "demandes": 1, "faits": 1, "echecs": 0, "closes": 0, "reportees": 0, "erreurs": 0}
2026-12-08 19:08:06  M37_63 : demande en attente
2026-12-08 19:08:15    publié (édition 2026-12, 8 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 10 s
```
