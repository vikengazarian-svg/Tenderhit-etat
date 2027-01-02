# Serveur du moteur V2

Mis à jour le 02/01/2027 à 07:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : demandes des clients non traitées depuis plus de 15 min

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2027-01-02 06:29:03  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2027-01-01 07:52:14  OK, 225 avis collectés, 417 couples recalculés, 417 republiés en 82.2 min |
| Passe DECP hebdomadaire | 2027-01-02 05:23:30  Passe hebdomadaire DECP 2027-01-02_decp : terminée en 143.5 min, mémoire max 5092 Mo ; 461 couples recalculés, 1 bloqués par la garde (M09_80) ; 439 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2027-01-01 07:57:24  Contrôle du 01/01 : vert — 461 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 2.73 Go sur 7.6 · charge 1.77 · disque 41.0 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : +0.1 point(s) par semaine · 80 % dans **390.0 semaine(s)**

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
| 01/01 07:52 | 225 | 417 | 417 | 0 | 82.2 min |
| 31/12 07:56 | 445 | 461 | 71 | 0 | 86.2 min |
| 30/12 07:53 | 410 | 460 | 72 | 0 | 83.8 min |
| 29/12 07:55 | 200 | 457 | 139 | 5 | 85.7 min |
| 28/12 07:50 | 154 | 420 | 104 | 5 | 80.1 min |
| 27/12 07:51 | 250 | 436 | 71 | 4 | 81.9 min |
| 26/12 07:53 | 540 | 443 | 120 | 5 | 83.7 min |
| 25/12 07:52 | 439 | 441 | 106 | 3 | 82.9 min |
| 24/12 07:55 | 839 | 446 | 143 | 1 | 85.4 min |
| 23/12 07:55 | 730 | 446 | 139 | 2 | 85.8 min |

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

Aucune pour l'instant.

### Contrôles quotidiens (14 derniers)

```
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
2026-12-29 08:00  Contrôle du 29/12 : rouge — 459 couples identiques au site ; collecte du matin : 2026-12-29 07:55:49  5 ÉCHEC(S), 200 avis collectés, 457 couples recalculés, 139 republiés en 85.7 min
2026-12-30 07:58  Contrôle du 30/12 : vert — 460 couples identiques au site ; tâches à l'heure, site à jour
2026-12-31 08:01  Contrôle du 31/12 : vert — 461 couples identiques au site ; tâches à l'heure, site à jour
2027-01-01 07:57  Contrôle du 01/01 : vert — 461 couples identiques au site ; tâches à l'heure, site à jour
```

## Tâches planifiées
```
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Sun 2027-01-03 05:45:00 CET    22h Sat 2027-01-02 05:45:01 CET 1h 15min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2027-01-09 03:00:00 CET 6 days Sat 2027-01-02 03:00:01 CET  4h 0min ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Sat 2027-01-02 06:30:01 CET    30min ago tenderhit-collecte.timer tenderhit-collecte.service
-                                - Sat 2027-01-02 07:00:00 CET       1s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Sat 2027-01-02 07:00:00 CET       1s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2027-01-02 06:53:43    C772_89 : 0 opportunités · inchangé · 5 s · 2.3 Go
2027-01-02 06:53:48    C772_90 : 0 opportunités · inchangé · 5 s · 2.1 Go
2027-01-02 06:53:52    C772_93 : 1 opportunités · inchangé · 4 s · 2.4 Go
2027-01-02 06:55:48    C772_FR : 205 opportunités · inchangé · 116 s · 1.8 Go
2027-01-02 06:55:54    C794_40 : 0 opportunités · inchangé · 6 s · 2.5 Go
2027-01-02 06:56:07    C794_FR : 113 opportunités · inchangé · 14 s · 1.9 Go
2027-01-02 06:56:12    C805_34 : 7 opportunités · inchangé · 5 s · 2.4 Go
2027-01-02 06:56:16    C805_94 : 1 opportunités · inchangé · 4 s · 2.5 Go
2027-01-02 06:56:22    C921_59 : 0 opportunités · inchangé · 6 s · 2.4 Go
2027-01-02 06:56:28    C921_62 : 0 opportunités · inchangé · 6 s · 2.3 Go
2027-01-02 06:56:32    C921_69 : 2 opportunités · inchangé · 4 s · 2.5 Go
2027-01-02 06:56:38    C921_74 : 0 opportunités · inchangé · 6 s · 2.3 Go
2027-01-02 06:56:44    C923_13 : 0 opportunités · inchangé · 6 s · 2.3 Go
2027-01-02 06:56:48    C923_30 : 0 opportunités · inchangé · 4 s · 2.3 Go
2027-01-02 06:56:52    C923_34 : 1 opportunités · inchangé · 4 s · 2.3 Go
2027-01-02 06:56:58    C923_75 : 2 opportunités · inchangé · 6 s · 2.4 Go
2027-01-02 06:57:02    C923_77 : 0 opportunités · inchangé · 4 s · 2.4 Go
2027-01-02 06:57:11    C923_78 : 1 opportunités · inchangé · 9 s · 2.3 Go
2027-01-02 06:57:19    C923_84 : 4 opportunités · inchangé · 9 s · 2.4 Go
2027-01-02 06:57:23    C923_91 : 0 opportunités · inchangé · 4 s · 2.4 Go
2027-01-02 06:57:27    C923_92 : 0 opportunités · inchangé · 4 s · 2.3 Go
2027-01-02 06:57:31    C923_93 : 0 opportunités · inchangé · 4 s · 2.3 Go
2027-01-02 06:57:35    C923_94 : 2 opportunités · inchangé · 4 s · 2.3 Go
2027-01-02 06:57:39    C923_95 : 0 opportunités · inchangé · 4 s · 2.4 Go
2027-01-02 06:57:43    M01_01 : 7 opportunités · inchangé · 4 s · 3.1 Go
2027-01-02 06:57:58    M01_03 : 4 opportunités · inchangé · 16 s · 3.7 Go
2027-01-02 06:58:02    M01_04 : 4 opportunités · inchangé · 4 s · 3.3 Go
2027-01-02 06:58:17    M01_16 : 4 opportunités · inchangé · 15 s · 3.7 Go
2027-01-02 06:58:24    M01_17 : 11 opportunités · inchangé · 6 s · 4.1 Go
2027-01-02 06:58:30    M01_21 : 17 opportunités · inchangé · 6 s · 3.6 Go
2027-01-02 06:58:45    M01_24 : 1 opportunités · inchangé · 15 s · 3.7 Go
2027-01-02 06:58:51    M01_25 : 7 opportunités · inchangé · 6 s · 3.8 Go
2027-01-02 06:58:57    M01_26 : 12 opportunités · inchangé · 6 s · 3.7 Go
2027-01-02 06:59:04    M01_27 : 4 opportunités · inchangé · 7 s · 4.0 Go
2027-01-02 06:59:12    M01_31 : 20 opportunités · inchangé · 9 s · 4.0 Go
2027-01-02 06:59:20    M01_35 : 30 opportunités · inchangé · 7 s · 3.9 Go
2027-01-02 06:59:28    M01_38 : 19 opportunités · inchangé · 8 s · 4.0 Go
2027-01-02 06:59:41    M01_39 : 7 opportunités · inchangé · 13 s · 3.7 Go
2027-01-02 06:59:48    M01_42 : 12 opportunités · inchangé · 7 s · 3.9 Go
2027-01-02 06:59:54    M01_58 : 6 opportunités · inchangé · 5 s · 3.6 Go
```
