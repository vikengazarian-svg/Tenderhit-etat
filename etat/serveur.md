# Serveur du moteur V2

Mis à jour le 26/12/2026 à 11:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : contrôle quotidien rouge ; pas de collecte réussie aujourd'hui

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-26 10:59:03  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-26 07:53:45  5 ÉCHEC(S), 540 avis collectés, 443 couples recalculés, 120 republiés en 83.7 min |
| Passe DECP hebdomadaire | 2026-12-19 05:05:47  Passe hebdomadaire DECP 2026-12-19_decp : terminée avec échecs en 125.7 min, mémoire max 5150 Mo ; 446 couples recalculés, 1 bloqués par la garde (M12_80), échecs : M01_15 ; 431 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-26 07:58:56  Contrôle du 26/12 : rouge — 448 couples identiques au site ; collecte du matin : 2026-12-26 07:53:45  5 ÉCHEC(S), 540 avis collectés, 443 couples recalculés, 120 republiés en 83.7 min |

**Machine maintenant** : mémoire 0.48 Go sur 7.6 · charge 0.00 · disque 41.2 % · échange 0.0 Go

## Disque

Rythme des 14 derniers jours : +0.6 point(s) par semaine · 80 % dans **64.7 semaine(s)**

```
Mesure du 2026-12-26 05:45 :
  entrepot/sources                            3.62 Go
  entrepot/decp                               2.15 Go
  entrepot/passes                             1.74 Go
  entrepot/boamp                              1.45 Go
  entrepot/execution                          0.85 Go
  production/controles                        0.81 Go
  parallele                                   0.35 Go
  production/publies                          0.30 Go
  entrepot/marche                             0.26 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.21 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  production/(fichiers)                          4 Mo
  entrepot/mesures.jsonl                         4 Mo
  entrepot/avis                                  3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/tmp                                   2 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
Croissance par dossier (depuis 2026-12-19, 7.0 j), en Go par semaine :
  entrepot/passes                               +0.32
  entrepot/boamp                                +0.01
  entrepot/sources                              +0.01
  production/controles                          +0.01
Dernière purge (2026-12-26 05:45) : faite, 2 élément(s), 0.55 Go libérés · decp_telechargees 1 (0.28 Go) · photographies_controle 1 (0.27 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 26/12 07:53 | 540 | 443 | 120 | 5 | 83.7 min |
| 25/12 07:52 | 439 | 441 | 106 | 3 | 82.9 min |
| 24/12 07:55 | 839 | 446 | 143 | 1 | 85.4 min |
| 23/12 07:55 | 730 | 446 | 139 | 2 | 85.8 min |
| 22/12 07:53 | 384 | 445 | 144 | 0 | 83.9 min |
| 21/12 07:53 | 424 | 446 | 111 | 1 | 83.5 min |
| 20/12 07:55 | 814 | 446 | 183 | 0 | 85.1 min |
| 19/12 07:55 | 1425 | 446 | 175 | 1 | 85.4 min |
| 17/12 07:55 | 841 | 445 | 167 | 2 | 85.1 min |
| 16/12 07:49 | 388 | 423 | 114 | 0 | 79.2 min |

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

- 05:54 : (édition 2026-12, 10 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 14 s
- 05:54 : (édition 2026-12, 7 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 10 s

### Contrôles quotidiens (14 derniers)

```
2026-12-12 07:49  Contrôle du 12/12 : vert — 405 couples identiques au site ; tâches à l'heure, site à jour
2026-12-13 07:50  Contrôle du 13/12 : vert — 405 couples identiques au site ; tâches à l'heure, site à jour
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
```

## Tâches planifiées
```
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Sun 2026-12-27 05:45:00 CET    18h Sat 2026-12-26 05:45:01 CET 5h 15min ago tenderhit-purge.timer    tenderhit-purge.service
Sun 2026-12-27 06:30:00 CET    19h Sat 2026-12-26 06:30:01 CET 4h 30min ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2027-01-02 03:00:00 CET 6 days Sat 2026-12-26 03:00:03 CET            - tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Sat 2026-12-26 11:00:04 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Sat 2026-12-26 11:00:04 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-26 07:44:07    M37_59 : 10 opportunités · rapport et opportunités · 15 s · 2.5 Go
2026-12-26 07:44:15    M37_63 : 8 opportunités · rapport et opportunités · 8 s · 2.4 Go
2026-12-26 07:44:29    M37_75 : 14 opportunités · rapport et opportunités · 14 s · 2.5 Go
2026-12-26 07:44:38    M37_77 : 5 opportunités · opportunités · 9 s · 2.5 Go
2026-12-26 07:44:46    M37_94 : 2 opportunités · rapport et opportunités · 9 s · 2.5 Go
2026-12-26 07:45:01    M39_13 : 14 opportunités · rapport et opportunités · 15 s · 2.9 Go
2026-12-26 07:45:14    M40_05 : 0 opportunités · rapport et opportunités · 12 s · 2.4 Go
2026-12-26 07:45:21    M40_76 : 2 opportunités · rapport et opportunités · 8 s · 2.4 Go
2026-12-26 07:45:36    M44_01 : 0 opportunités · rapport et opportunités · 15 s · 2.4 Go
2026-12-26 07:45:44    M44_69 : 0 opportunités · rapport et opportunités · 8 s · 2.3 Go
2026-12-26 07:45:54    P1005_14 : 1 opportunités · rapport et opportunités · 10 s · 2.5 Go
2026-12-26 07:46:04    P1005_22 : 11 opportunités · rapport et opportunités · 10 s · 2.5 Go
2026-12-26 07:46:13    P1005_27 : 2 opportunités · rapport et opportunités · 9 s · 2.6 Go
2026-12-26 07:46:22    P1005_29 : 8 opportunités · opportunités · 10 s · 2.6 Go
2026-12-26 07:46:34    P1005_35 : 15 opportunités · rapport et opportunités · 12 s · 2.6 Go
2026-12-26 07:46:45    P1005_56 : 4 opportunités · rapport et opportunités · 10 s · 2.5 Go
2026-12-26 07:47:03    P1005_59 : 17 opportunités · rapport et opportunités · 18 s · 2.4 Go
2026-12-26 07:47:13    P1005_60 : 3 opportunités · rapport et opportunités · 10 s · 2.7 Go
2026-12-26 07:47:38    P1005_75 : 38 opportunités · rapport et opportunités · 25 s · 2.2 Go
2026-12-26 07:47:50    P1005_76 : 5 opportunités · rapport et opportunités · 3 identifiants DECP raccourcis · 12 s · 2.6 Go
2026-12-26 07:48:00    P1005_80 : 3 opportunités · rapport et opportunités · 10 s · 2.6 Go
2026-12-26 07:48:14    P1005_93 : 11 opportunités · rapport et opportunités · 14 s · 2.3 Go
2026-12-26 07:49:18    P1006_01 : 0 opportunités · inchangé · 64 s · 5.0 Go
2026-12-26 07:50:28    P1006_69 : 0 opportunités · inchangé · 70 s · 4.9 Go
2026-12-26 07:51:40    P1007_38 : 14 opportunités · rapport et opportunités · 72 s · 4.8 Go
2026-12-26 07:51:48    P1008_27 : 5 opportunités · inchangé · 8 s · 2.5 Go
2026-12-26 07:51:56    P1008_28 : 3 opportunités · opportunités · 8 s · 2.6 Go
2026-12-26 07:52:18    P1008_75 : 23 opportunités · rapport et opportunités · 22 s · 2.3 Go
2026-12-26 07:52:30    P1008_77 : 19 opportunités · rapport et opportunités · 12 s · 2.3 Go
2026-12-26 07:52:41    P1008_78 : 10 opportunités · opportunités · 11 s · 2.3 Go
2026-12-26 07:52:52    P1008_91 : 21 opportunités · opportunités · 11 s · 2.3 Go
2026-12-26 07:53:05    P1008_92 : 11 opportunités · opportunités · 13 s · 2.2 Go
2026-12-26 07:53:18    P1008_93 : 14 opportunités · rapport et opportunités · 12 s · 2.2 Go
2026-12-26 07:53:30    P1008_94 : 10 opportunités · opportunités · 12 s · 2.4 Go
2026-12-26 07:53:42    P1008_95 : 10 opportunités · rapport et opportunités · 12 s · 2.6 Go
2026-12-26 07:53:42    mémoire par couple : pic 5.0 Go sur P1006_01 · puis P1006_69 4.9 Go, P1007_38 4.8 Go, M01_69 3.3 Go, M01_94 3.2 Go
2026-12-26 07:53:42    marché précédent : 1331 appel(s) d'offres calculé(s) aujourd'hui, 4880 déjà en mémoire
2026-12-26 07:53:45    contrats des chaînes : 209 envoyé(s), 37 retiré(s), 3953 cité(s) au total
2026-12-26 07:53:45  5 ÉCHEC(S), 540 avis collectés, 443 couples recalculés, 120 republiés en 83.7 min
2026-12-26 07:58:56  Contrôle du 26/12 : rouge — 448 couples identiques au site ; collecte du matin : 2026-12-26 07:53:45  5 ÉCHEC(S), 540 avis collectés, 443 couples recalculés, 120 republiés en 83.7 min
```
