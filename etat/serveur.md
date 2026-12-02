# Serveur du moteur V2

Mis à jour le 02/12/2026 à 23:00 · publication : **EN SERVICE (publie sur le site)**

## 🟢 **Tout va bien**

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-02 22:59:04  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-02 07:31:48  OK, 604 avis collectés, 367 couples recalculés, 102 republiés en 61.8 min |
| Passe DECP hebdomadaire | 2026-11-28 05:03:36  Passe hebdomadaire DECP 2026-11-28_decp : terminée en 123.6 min, mémoire max 7513 Mo ; 365 couples recalculés, 1 bloqués par la garde (C712_59) ; 344 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-02 07:36:35  Contrôle du 02/12 : vert — 370 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.48 Go sur 7.6 · charge 0.00 · disque 39.1 % · échange 0.02 Go

## Disque

Rythme des 14 derniers jours : +1.1 point(s) par semaine · 80 % dans **37.2 semaine(s)**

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
| 02/12 07:31 | 604 | 367 | 102 | 0 | 61.8 min |
| 01/12 07:56 | 336 | 370 | 370 | 0 | 86.5 min |
| 30/11 07:51 | 284 | 366 | 68 | 0 | 81.8 min |
| 29/11 07:52 | 570 | 365 | 86 | 0 | 82.3 min |
| 28/11 07:52 | 449 | 365 | 50 | 0 | 82.1 min |
| 27/11 07:54 | 749 | 365 | 257 | 0 | 84.2 min |
| 26/11 07:31 | 719 | 365 | 101 | 0 | 61.2 min |
| 25/11 07:30 | 584 | 363 | 113 | 0 | 60.4 min |
| 24/11 07:30 | 586 | 363 | 114 | 0 | 60.2 min |
| 23/11 07:28 | 254 | 355 | 30 | 0 | 58.0 min |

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

- 13:44 : (édition 2026-12, 6 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 12 s
- 13:44 : (édition 2026-12, 7 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 9 s
- 17:28 : (édition 2026-12, 1 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 9 s
- 21:07 : (édition 2026-12, 258 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 44 s
- 21:09 : (édition 2026-12, 28 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 33 s
- 21:09 : (édition 2026-12, 18 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 19 s

### Contrôles quotidiens (14 derniers)

```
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
2026-12-02 07:36  Contrôle du 02/12 : vert — 370 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                          LEFT LAST                            PASSED UNIT                     ACTIVATES
Thu 2026-12-03 05:45:00 CET     6h Wed 2026-12-02 05:45:01 CET    17h ago tenderhit-purge.timer    tenderhit-purge.service
Thu 2026-12-03 06:30:00 CET     7h Wed 2026-12-02 06:30:01 CET    16h ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2026-12-05 03:00:00 CET 2 days Sat 2026-11-28 03:00:01 CET 4 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Wed 2026-12-02 23:00:01 CET     1s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Wed 2026-12-02 23:00:01 CET     1s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-02 07:24:33    M33_85 : 4 opportunités · inchangé · 7 s · 2.2 Go
2026-12-02 07:28:44    M33_FR : 492 opportunités · rapport et opportunités · 251 s · 2.4 Go
2026-12-02 07:28:55    M37_13 : 11 opportunités · rapport et opportunités · 11 s · 2.1 Go
2026-12-02 07:29:08    M39_13 : 13 opportunités · rapport et opportunités · 13 s · 2.5 Go
2026-12-02 07:29:18    M40_05 : 0 opportunités · inchangé · 10 s · 1.9 Go
2026-12-02 07:29:25    M40_76 : 1 opportunités · inchangé · 6 s · 2.2 Go
2026-12-02 07:29:34    P1005_14 : 2 opportunités · inchangé · 9 s · 2.5 Go
2026-12-02 07:29:42    P1005_22 : 6 opportunités · inchangé · 8 s · 2.3 Go
2026-12-02 07:29:51    P1005_27 : 1 opportunités · rapport et opportunités · 9 s · 2.2 Go
2026-12-02 07:30:00    P1005_29 : 6 opportunités · inchangé · 9 s · 2.5 Go
2026-12-02 07:30:11    P1005_35 : 16 opportunités · inchangé · 11 s · 2.2 Go
2026-12-02 07:30:22    P1005_56 : 8 opportunités · rapport et opportunités · 10 s · 2.2 Go
2026-12-02 07:30:38    P1005_59 : 18 opportunités · rapport et opportunités · 17 s · 2.0 Go
2026-12-02 07:30:48    P1005_60 : 2 opportunités · inchangé · 9 s · 2.1 Go
2026-12-02 07:31:11    P1005_75 : 38 opportunités · opportunités · 23 s · 2.0 Go
2026-12-02 07:31:23    P1005_76 : 5 opportunités · rapport et opportunités · 3 identifiants DECP raccourcis · 12 s · 2.3 Go
2026-12-02 07:31:32    P1005_80 : 2 opportunités · inchangé · 9 s · 2.5 Go
2026-12-02 07:31:45    P1005_93 : 13 opportunités · rapport et opportunités · 13 s · 2.0 Go
2026-12-02 07:31:45    mémoire par couple : pic 3.1 Go sur M01_76 · puis M01_83 3.1 Go, M01_69 3.0 Go, M01_94 3.0 Go, M01_73 3.0 Go
2026-12-02 07:31:45    marché précédent : 110 appel(s) d'offres calculé(s) aujourd'hui, 3767 déjà en mémoire
2026-12-02 07:31:48    contrats des chaînes : 18 envoyé(s), 29 retiré(s), 3134 cité(s) au total
2026-12-02 07:31:48  OK, 604 avis collectés, 367 couples recalculés, 102 republiés en 61.8 min
2026-12-02 07:36:35  Contrôle du 02/12 : vert — 370 couples identiques au site ; tâches à l'heure, site à jour
2026-12-02 13:44:04  M30_44 : demande en attente
2026-12-02 13:44:16    publié (édition 2026-12, 6 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 12 s
2026-12-02 13:44:16  M30_85 : demande en attente
2026-12-02 13:44:25    publié (édition 2026-12, 7 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 9 s
2026-12-02 15:18:18  tables du marché : 1 activité(s) envoyée(s), 0 inchangée(s), 13905 lignes en 6 paquets
2026-12-02 15:30:12  tables du marché : 1 activité(s) envoyée(s), 0 inchangée(s), 13905 lignes en 6 paquets
2026-12-02 16:24:14  tables du marché : 1 activité(s) envoyée(s), 0 inchangée(s), 13905 lignes en 6 paquets
2026-12-02 17:28:05  C158_92 : demande en attente
2026-12-02 17:28:14    publié (édition 2026-12, 1 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 9 s
2026-12-02 17:28:29  tables du marché : 1 activité(s) envoyée(s), 0 inchangée(s), 38184 lignes en 11 paquets
2026-12-02 21:07:06  C158_FR : demande en attente
2026-12-02 21:07:50    publié (édition 2026-12, 258 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 44 s
2026-12-02 21:09:05  C150_FR : demande en attente
2026-12-02 21:09:38    publié (édition 2026-12, 28 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 33 s
2026-12-02 21:09:39  C153_FR : demande en attente
2026-12-02 21:09:57    publié (édition 2026-12, 18 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 19 s
2026-12-02 21:10:17  tables du marché : 2 activité(s) envoyée(s), 0 inchangée(s), 13858 lignes en 12 paquets
```
