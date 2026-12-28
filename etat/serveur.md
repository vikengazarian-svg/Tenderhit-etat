# Serveur du moteur V2

Mis à jour le 28/12/2026 à 08:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : contrôle quotidien rouge ; pas de collecte réussie aujourd'hui

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-28 07:59:07  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-28 07:50:06  5 ÉCHEC(S), 154 avis collectés, 420 couples recalculés, 104 republiés en 80.1 min |
| Passe DECP hebdomadaire | 2026-12-19 05:05:47  Passe hebdomadaire DECP 2026-12-19_decp : terminée avec échecs en 125.7 min, mémoire max 5150 Mo ; 446 couples recalculés, 1 bloqués par la garde (M12_80), échecs : M01_15 ; 431 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-28 07:55:18  Contrôle du 28/12 : rouge — 448 couples identiques au site ; collecte du matin : 2026-12-28 07:50:06  5 ÉCHEC(S), 154 avis collectés, 420 couples recalculés, 104 republiés en 80.1 min |

**Machine maintenant** : mémoire 0.51 Go sur 7.6 · charge 0.05 · disque 41.2 % · échange 0.0 Go

## Disque

Rythme des 14 derniers jours : +0.6 point(s) par semaine · 80 % dans **64.7 semaine(s)**

```
Mesure du 2026-12-28 05:45 :
  entrepot/sources                            3.62 Go
  entrepot/decp                               2.15 Go
  entrepot/passes                             1.74 Go
  entrepot/boamp                              1.45 Go
  entrepot/execution                          0.86 Go
  production/controles                        0.81 Go
  parallele                                   0.35 Go
  production/publies                          0.30 Go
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
  entrepot/sources_temoin.jsonl                  0 Mo
  production/rejeu                               0 Mo
Croissance par dossier (depuis 2026-12-20, 8.0 j), en Go par semaine :
  entrepot/passes                               +0.28
  entrepot/boamp                                +0.01
  entrepot/execution                            +0.01
  entrepot/sources                              +0.01
  production/controles                          +0.01
Dernière purge (2026-12-28 05:45) : faite, 4 élément(s), 0.27 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.27 Go) · tmp 2 (0.0 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 28/12 07:50 | 154 | 420 | 104 | 5 | 80.1 min |
| 27/12 07:51 | 250 | 436 | 71 | 4 | 81.9 min |
| 26/12 07:53 | 540 | 443 | 120 | 5 | 83.7 min |
| 25/12 07:52 | 439 | 441 | 106 | 3 | 82.9 min |
| 24/12 07:55 | 839 | 446 | 143 | 1 | 85.4 min |
| 23/12 07:55 | 730 | 446 | 139 | 2 | 85.8 min |
| 22/12 07:53 | 384 | 445 | 144 | 0 | 83.9 min |
| 21/12 07:53 | 424 | 446 | 111 | 1 | 83.5 min |
| 20/12 07:55 | 814 | 446 | 183 | 0 | 85.1 min |
| 19/12 07:55 | 1425 | 446 | 175 | 1 | 85.4 min |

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

- 07:56 : (édition 2026-12, 17 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 15 s
- 07:56 : (édition 2026-12, 4 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 14 s
- 07:56 : (édition 2026-12, 14 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 16 s

### Contrôles quotidiens (14 derniers)

```
2026-12-14 07:51  Contrôle du 14/12 : vert — 405 couples identiques au site ; tâches à l'heure, site à jour
2026-12-15 07:53  Contrôle du 15/12 : vert — 410 couples identiques au site ; tâches à l'heure, site à jour
2026-12-16 07:54  Contrôle du 16/12 : vert — 423 couples identiques au site ; tâches à l'heure, site à jour
2026-12-17 08:00  Contrôle du 17/12 : rouge — 445 couples identiques au site ; collecte du matin : 2026-12-17 07:55:10  2 ÉCHEC(S), 841 avis collectés, 445 couples recalculés, 167 republiés en 85.1 min
2026-12-19 08:00  Contrôle du 19/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-19 07:55:28  1 ÉCHEC(S), 1425 avis collectés, 446 couples recalculés, 175 republiés en 85.4 min
2026-12-20 08:00  Contrôle du 20/12 : vert — 446 couples identiques au site ; tâches à l'heure, site à jour
2026-12-21 07:58  Contrôle du 21/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-21 07:53:32  1 ÉCHEC(S), 424 avis collectés, 446 couples recalculés, 111 republiés en 83.5 min
2026-12-22 07:59  Contrôle du 22/12 : vert — 446 couples identiques au site ; tâches à l'heure, site à jour
2026-12-23 08:00  Contrôle du 23/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-23 07:55:48  2 ÉCHEC(S), 730 avis collectés, 446 couples recalculés, 139 republiés en 85.8 min ; CHUTES : C150_FR : opportunites 31 → 15
2026-12-24 08:00  Contrôle du 24/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-24 07:55:25  1 ÉCHEC(S), 839 avis collectés, 446 couples recalculés, 143 republiés en 85.4 min
2026-12-25 07:58  Contrôle du 25/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-25 07:52:54  3 ÉCHEC(S), 439 avis collectés, 441 couples recalculés, 106 republiés en 82.9 min
2026-12-26 07:58  Contrôle du 26/12 : rouge — 448 couples identiques au site ; collecte du matin : 2026-12-26 07:53:45  5 ÉCHEC(S), 540 avis collectés, 443 couples recalculés, 120 republiés en 83.7 min
2026-12-27 07:57  Contrôle du 27/12 : rouge — 448 couples identiques au site ; collecte du matin : 2026-12-27 07:51:56  4 ÉCHEC(S), 250 avis collectés, 436 couples recalculés, 71 republiés en 81.9 min
2026-12-28 07:55  Contrôle du 28/12 : rouge — 448 couples identiques au site ; collecte du matin : 2026-12-28 07:50:06  5 ÉCHEC(S), 154 avis collectés, 420 couples recalculés, 104 republiés en 80.1 min
```

## Tâches planifiées
```
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Tue 2026-12-29 05:45:00 CET    21h Mon 2026-12-28 05:45:01 CET 2h 15min ago tenderhit-purge.timer    tenderhit-purge.service
Tue 2026-12-29 06:30:00 CET    22h Mon 2026-12-28 06:30:01 CET 1h 30min ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2027-01-02 03:00:00 CET 4 days Sat 2026-12-26 03:00:03 CET            - tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Mon 2026-12-28 08:00:01 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Mon 2026-12-28 08:00:01 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-28 07:41:44    M39_13 : 14 opportunités · inchangé · 13 s · 2.9 Go
2026-12-28 07:41:54    M40_05 : 0 opportunités · inchangé · 11 s · 2.5 Go
2026-12-28 07:42:01    M40_76 : 2 opportunités · inchangé · 7 s · 2.4 Go
2026-12-28 07:42:16    M44_01 : 0 opportunités · rapport et opportunités · 14 s · 2.4 Go
2026-12-28 07:42:24    M44_69 : 0 opportunités · rapport et opportunités · 8 s · 2.5 Go
2026-12-28 07:42:32    P1005_22 : 11 opportunités · inchangé · 9 s · 2.6 Go
2026-12-28 07:42:40    P1005_27 : 2 opportunités · inchangé · 8 s · 2.5 Go
2026-12-28 07:42:50    P1005_29 : 8 opportunités · inchangé · 10 s · 2.8 Go
2026-12-28 07:43:01    P1005_35 : 15 opportunités · inchangé · 11 s · 2.5 Go
2026-12-28 07:43:10    P1005_56 : 4 opportunités · inchangé · 9 s · 2.7 Go
2026-12-28 07:43:26    P1005_59 : 17 opportunités · inchangé · 16 s · 2.3 Go
2026-12-28 07:43:35    P1005_60 : 3 opportunités · inchangé · 9 s · 2.7 Go
2026-12-28 07:43:59    P1005_75 : 38 opportunités · opportunités · 24 s · 2.3 Go
2026-12-28 07:44:11    P1005_76 : 5 opportunités · inchangé · 11 s · 2.5 Go
2026-12-28 07:44:19    P1005_80 : 3 opportunités · inchangé · 9 s · 2.6 Go
2026-12-28 07:44:32    P1005_93 : 11 opportunités · opportunités · 13 s · 2.4 Go
2026-12-28 07:45:41    P1006_01 : 0 opportunités · inchangé · 68 s · 5.4 Go
2026-12-28 07:46:56    P1006_69 : 0 opportunités · inchangé · 75 s · 5.4 Go
2026-12-28 07:48:13    P1007_38 : 16 opportunités · rapport et opportunités · 77 s · 5.4 Go
2026-12-28 07:48:21    P1008_27 : 5 opportunités · inchangé · 8 s · 2.5 Go
2026-12-28 07:48:41    P1008_75 : 23 opportunités · opportunités · 20 s · 2.3 Go
2026-12-28 07:48:53    P1008_77 : 19 opportunités · inchangé · 12 s · 2.5 Go
2026-12-28 07:49:04    P1008_78 : 10 opportunités · inchangé · 11 s · 2.3 Go
2026-12-28 07:49:16    P1008_91 : 22 opportunités · rapport et opportunités · 12 s · 2.4 Go
2026-12-28 07:49:28    P1008_92 : 11 opportunités · inchangé · 12 s · 2.3 Go
2026-12-28 07:49:40    P1008_93 : 14 opportunités · inchangé · 12 s · 2.3 Go
2026-12-28 07:49:52    P1008_94 : 11 opportunités · rapport et opportunités · 12 s · 2.4 Go
2026-12-28 07:50:02    P1008_95 : 10 opportunités · inchangé · 10 s · 2.5 Go
2026-12-28 07:50:02    mémoire par couple : pic 5.4 Go sur P1006_01 · puis P1006_69 5.4 Go, P1007_38 5.4 Go, M01_31 3.2 Go, M01_FR 3.2 Go
2026-12-28 07:50:02    marché précédent : 18 appel(s) d'offres calculé(s) aujourd'hui, 6267 déjà en mémoire
2026-12-28 07:50:06    contrats des chaînes : 20 envoyé(s), 11 retiré(s), 3983 cité(s) au total
2026-12-28 07:50:06  5 ÉCHEC(S), 154 avis collectés, 420 couples recalculés, 104 republiés en 80.1 min
2026-12-28 07:55:18  Contrôle du 28/12 : rouge — 448 couples identiques au site ; collecte du matin : 2026-12-28 07:50:06  5 ÉCHEC(S), 154 avis collectés, 420 couples recalculés, 104 republiés en 80.1 min
2026-12-28 07:56:04  M39_33 : demande en attente
2026-12-28 07:56:19    publié (édition 2026-12, 17 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 15 s
2026-12-28 07:56:19  P1009_33 : demande en attente
2026-12-28 07:56:33    publié (édition 2026-12, 4 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 14 s
2026-12-28 07:56:33  P1010_33 : demande en attente
2026-12-28 07:56:49    publié (édition 2026-12, 14 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 16 s
2026-12-28 07:56:50  tables du marché : 0 activité(s) envoyée(s), 0 inchangée(s), 0 lignes en 0 paquets
```
