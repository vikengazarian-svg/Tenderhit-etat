# Serveur du moteur V2

Mis à jour le 02/01/2027 à 16:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : contrôle quotidien rouge

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2027-01-02 15:59:04  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2027-01-02 07:45:49  OK, 225 avis collectés, 417 couples recalculés, 4 republiés en 75.8 min |
| Passe DECP hebdomadaire | 2027-01-02 05:23:30  Passe hebdomadaire DECP 2027-01-02_decp : terminée en 143.5 min, mémoire max 5092 Mo ; 461 couples recalculés, 1 bloqués par la garde (M09_80) ; 439 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2027-01-02 07:50:58  Contrôle du 02/01 : rouge — 461 couples identiques au site ; appels d'offres : dernière parution sur le site 2026-12-31 (attendu au moins 01/01) |

**Machine maintenant** : mémoire 0.54 Go sur 7.6 · charge 0.00 · disque 41.5 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : +0.6 point(s) par semaine · 80 % dans **70.0 semaine(s)**

```
Mesure du 2027-01-02 05:45 :
  entrepot/sources                            3.63 Go
  entrepot/decp                               2.15 Go
  entrepot/passes                             1.79 Go
  entrepot/boamp                              1.46 Go
  entrepot/execution                          0.86 Go
  production/controles                        0.83 Go
  parallele                                   0.35 Go
  production/publies                          0.31 Go
  entrepot/marche                             0.26 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.21 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  entrepot/mesures.jsonl                         4 Mo
  production/(fichiers)                          4 Mo
  entrepot/avis                                  3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/tmp                                   1 Mo
  entrepot/sources_temoin.jsonl                  1 Mo
Croissance par dossier (depuis 2026-12-25, 8.0 j), en Go par semaine :
  entrepot/passes                               +0.32
  entrepot/boamp                                +0.01
  entrepot/execution                            +0.01
  entrepot/sources                              +0.01
  production/controles                          +0.01
Dernière purge (2027-01-02 05:45) : faite, 0 élément(s), 0.0 Go libérés
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 02/01 07:45 | 225 | 417 | 4 | 0 | 75.8 min |
| 01/01 07:52 | 225 | 417 | 417 | 0 | 82.2 min |
| 31/12 07:56 | 445 | 461 | 71 | 0 | 86.2 min |
| 30/12 07:53 | 410 | 460 | 72 | 0 | 83.8 min |
| 29/12 07:55 | 200 | 457 | 139 | 5 | 85.7 min |
| 28/12 07:50 | 154 | 420 | 104 | 5 | 80.1 min |
| 27/12 07:51 | 250 | 436 | 71 | 4 | 81.9 min |
| 26/12 07:53 | 540 | 443 | 120 | 5 | 83.7 min |
| 25/12 07:52 | 439 | 441 | 106 | 3 | 82.9 min |
| 24/12 07:55 | 839 | 446 | 143 | 1 | 85.4 min |

### Passes DECP hebdomadaires

| Passe | Durée des couples | Mémoire max |
|---|---:|---:|
| 2027-01-02_decp | 88.6 min | 5092 Mo |
| 2026-12-19_decp | 86.7 min | 5150 Mo |
| 2026-12-12_decp | 78.0 min | 4846 Mo |
| 2026-12-05_decp | 69.7 min | 3202 Mo |
| 2026-11-28_decp | 83.1 min | 7513 Mo |
| 2026-11-21_decp | 59.9 min | 2890 Mo |

### Demandes des clients aujourd'hui

- 12:01 : (édition 2027-01, 4 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 18 s

### Contrôles quotidiens (14 derniers)

```
2026-12-20 08:00  Contrôle du 20/12 : vert — 446 couples identiques au site ; tâches à l'heure, site à jour
2026-12-21 07:58  Contrôle du 21/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-21 07:53:32  1 ÉCHEC(S), 424 avis collectés, 446 couples recalculés, 111 republiés en 83.5 min
2026-12-22 07:59  Contrôle du 22/12 : vert — 446 couples identiques au site ; tâches à l'heure, site à jour
2026-12-23 08:00  Contrôle du 23/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-23 07:55:48  2 ÉCHEC(S), 730 avis collectés, 446 couples recalculés, 139 republiés en 85.8 min ; CHUTES : C150_FR : opportunites 31 → 15
2026-12-24 08:00  Contrôle du 24/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-24 07:55:25  1 ÉCHEC(S), 839 avis collectés, 446 couples recalculés, 143 republiés en 85.4 min
2026-12-25 07:58  Contrôle du 25/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-25 07:52:54  3 ÉCHEC(S), 439 avis collectés, 441 couples recalculés, 106 republiés en 82.9 min
2026-12-26 07:58  Contrôle du 26/12 : rouge — 448 couples identiques au site ; collecte du matin : 2026-12-26 07:53:45  5 ÉCHEC(S), 540 avis collectés, 443 couples recalculés, 120 republiés en 83.7 min
2026-12-27 07:57  Contrôle du 27/12 : rouge — 448 couples identiques au site ; collecte du matin : 2026-12-27 07:51:56  4 ÉCHEC(S), 250 avis collectés, 436 couples recalculés, 71 republiés en 81.9 min
2026-12-28 07:55  Contrôle du 28/12 : rouge — 448 couples identiques au site ; collecte du matin : 2026-12-28 07:50:06  5 ÉCHEC(S), 154 avis collectés, 420 couples recalculés, 104 republiés en 80.1 min
2026-12-29 08:00  Contrôle du 29/12 : rouge — 459 couples identiques au site ; collecte du matin : 2026-12-29 07:55:49  5 ÉCHEC(S), 200 avis collectés, 457 couples recalculés, 139 republiés en 85.7 min
2026-12-30 07:58  Contrôle du 30/12 : vert — 460 couples identiques au site ; tâches à l'heure, site à jour
2026-12-31 08:01  Contrôle du 31/12 : vert — 461 couples identiques au site ; tâches à l'heure, site à jour
2027-01-01 07:57  Contrôle du 01/01 : vert — 461 couples identiques au site ; tâches à l'heure, site à jour
2027-01-02 07:50  Contrôle du 02/01 : rouge — 461 couples identiques au site ; appels d'offres : dernière parution sur le site 2026-12-31 (attendu au moins 01/01)
```

## Tâches planifiées
```
NEXT                          LEFT LAST                         PASSED UNIT                     ACTIVATES
Sun 2027-01-03 05:45:00 CET    13h Sat 2027-01-02 05:45:01 CET 10h ago tenderhit-purge.timer    tenderhit-purge.service
Sun 2027-01-03 06:30:00 CET    14h Sat 2027-01-02 06:30:01 CET  9h ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2027-01-09 03:00:00 CET 6 days Sat 2027-01-02 03:00:01 CET 13h ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Sat 2027-01-02 16:00:04 CET  2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Sat 2027-01-02 16:00:04 CET  2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2027-01-02 07:37:01    M37_94 : 2 opportunités · inchangé · 8 s · 2.4 Go
2027-01-02 07:37:14    M39_13 : 14 opportunités · inchangé · 12 s · 2.8 Go
2027-01-02 07:37:25    M39_33 : 18 opportunités · inchangé · 11 s · 2.7 Go
2027-01-02 07:37:36    M40_05 : 0 opportunités · inchangé · 11 s · 2.4 Go
2027-01-02 07:37:42    M40_76 : 2 opportunités · inchangé · 6 s · 2.5 Go
2027-01-02 07:37:56    M44_01 : 0 opportunités · inchangé · 14 s · 2.6 Go
2027-01-02 07:38:03    M44_69 : 0 opportunités · inchangé · 7 s · 2.3 Go
2027-01-02 07:38:12    P1005_22 : 11 opportunités · inchangé · 9 s · 2.5 Go
2027-01-02 07:38:20    P1005_27 : 2 opportunités · inchangé · 8 s · 2.5 Go
2027-01-02 07:38:30    P1005_29 : 8 opportunités · inchangé · 9 s · 2.4 Go
2027-01-02 07:38:40    P1005_35 : 15 opportunités · inchangé · 11 s · 2.5 Go
2027-01-02 07:38:50    P1005_56 : 4 opportunités · inchangé · 9 s · 2.5 Go
2027-01-02 07:39:05    P1005_59 : 17 opportunités · inchangé · 15 s · 2.3 Go
2027-01-02 07:39:14    P1005_60 : 3 opportunités · inchangé · 9 s · 2.5 Go
2027-01-02 07:39:38    P1005_75 : 38 opportunités · inchangé · 24 s · 2.3 Go
2027-01-02 07:39:49    P1005_76 : 5 opportunités · inchangé · 11 s · 2.7 Go
2027-01-02 07:39:58    P1005_80 : 2 opportunités · inchangé · 9 s · 2.6 Go
2027-01-02 07:40:11    P1005_93 : 11 opportunités · inchangé · 13 s · 2.3 Go
2027-01-02 07:41:14    P1006_01 : 0 opportunités · inchangé · 63 s · 5.0 Go
2027-01-02 07:42:25    P1006_69 : 0 opportunités · inchangé · 71 s · 5.0 Go
2027-01-02 07:43:35    P1007_38 : 16 opportunités · inchangé · 70 s · 4.9 Go
2027-01-02 07:43:43    P1008_27 : 5 opportunités · inchangé · 8 s · 2.7 Go
2027-01-02 07:44:03    P1008_75 : 23 opportunités · inchangé · 20 s · 2.2 Go
2027-01-02 07:44:14    P1008_77 : 19 opportunités · inchangé · 11 s · 2.4 Go
2027-01-02 07:44:25    P1008_78 : 11 opportunités · inchangé · 11 s · 2.3 Go
2027-01-02 07:44:36    P1008_91 : 22 opportunités · inchangé · 11 s · 2.3 Go
2027-01-02 07:44:48    P1008_92 : 11 opportunités · inchangé · 12 s · 2.2 Go
2027-01-02 07:45:00    P1008_93 : 14 opportunités · inchangé · 12 s · 2.3 Go
2027-01-02 07:45:11    P1008_94 : 11 opportunités · inchangé · 11 s · 2.4 Go
2027-01-02 07:45:21    P1008_95 : 9 opportunités · inchangé · 10 s · 2.4 Go
2027-01-02 07:45:32    P1009_33 : 5 opportunités · inchangé · 11 s · 2.5 Go
2027-01-02 07:45:45    P1010_33 : 15 opportunités · inchangé · 13 s · 2.6 Go
2027-01-02 07:45:45    mémoire par couple : pic 5.0 Go sur P1006_69 · puis P1006_01 5.0 Go, P1007_38 4.9 Go, M01_83 4.1 Go, M01_70 4.1 Go
2027-01-02 07:45:45    marché précédent : 1464 appel(s) d'offres calculé(s) aujourd'hui, 4937 déjà en mémoire
2027-01-02 07:45:49    contrats des chaînes : 209 envoyé(s), 6 retiré(s), 4058 cité(s) au total
2027-01-02 07:45:49  OK, 225 avis collectés, 417 couples recalculés, 4 republiés en 75.8 min
2027-01-02 07:50:58  Contrôle du 02/01 : rouge — 461 couples identiques au site ; appels d'offres : dernière parution sur le site 2026-12-31 (attendu au moins 01/01)
2027-01-02 12:01:04  M12_12 : demande en attente
2027-01-02 12:01:04    carte du 12 téléchargée
2027-01-02 12:01:22    publié (édition 2027-01, 4 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 18 s
```
