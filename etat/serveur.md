# Serveur du moteur V2

Mis à jour le 28/12/2026 à 07:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : demandes des clients non traitées depuis plus de 15 min

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-28 06:29:07  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-27 07:51:56  4 ÉCHEC(S), 250 avis collectés, 436 couples recalculés, 71 republiés en 81.9 min |
| Passe DECP hebdomadaire | 2026-12-19 05:05:47  Passe hebdomadaire DECP 2026-12-19_decp : terminée avec échecs en 125.7 min, mémoire max 5150 Mo ; 446 couples recalculés, 1 bloqués par la garde (M12_80), échecs : M01_15 ; 431 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-27 07:57:03  Contrôle du 27/12 : rouge — 448 couples identiques au site ; collecte du matin : 2026-12-27 07:51:56  4 ÉCHEC(S), 250 avis collectés, 436 couples recalculés, 71 republiés en 81.9 min |

**Machine maintenant** : mémoire 2.45 Go sur 7.6 · charge 1.90 · disque 41.4 % · échange 0.0 Go

## Disque

Rythme des 14 derniers jours : +0.8 point(s) par semaine · 80 % dans **45.4 semaine(s)**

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
| 27/12 07:51 | 250 | 436 | 71 | 4 | 81.9 min |
| 26/12 07:53 | 540 | 443 | 120 | 5 | 83.7 min |
| 25/12 07:52 | 439 | 441 | 106 | 3 | 82.9 min |
| 24/12 07:55 | 839 | 446 | 143 | 1 | 85.4 min |
| 23/12 07:55 | 730 | 446 | 139 | 2 | 85.8 min |
| 22/12 07:53 | 384 | 445 | 144 | 0 | 83.9 min |
| 21/12 07:53 | 424 | 446 | 111 | 1 | 83.5 min |
| 20/12 07:55 | 814 | 446 | 183 | 0 | 85.1 min |
| 19/12 07:55 | 1425 | 446 | 175 | 1 | 85.4 min |
| 17/12 07:55 | 841 | 445 | 167 | 2 | 85.1 min |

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

Aucune pour l'instant.

### Contrôles quotidiens (14 derniers)

```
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
2026-12-27 07:57  Contrôle du 27/12 : rouge — 448 couples identiques au site ; collecte du matin : 2026-12-27 07:51:56  4 ÉCHEC(S), 250 avis collectés, 436 couples recalculés, 71 republiés en 81.9 min
```

## Tâches planifiées
```
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Tue 2026-12-29 05:45:00 CET    22h Mon 2026-12-28 05:45:01 CET 1h 15min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2027-01-02 03:00:00 CET 4 days Sat 2026-12-26 03:00:03 CET            - tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Mon 2026-12-28 06:30:01 CET    30min ago tenderhit-collecte.timer tenderhit-collecte.service
-                                - Mon 2026-12-28 07:00:00 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Mon 2026-12-28 07:00:00 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-28 06:53:25    C772_69 : 2 opportunités · inchangé · 4 s · 2.4 Go
2026-12-28 06:53:31    C772_70 : 0 opportunités · inchangé · 5 s · 2.0 Go
2026-12-28 06:53:37    C772_71 : 0 opportunités · inchangé · 6 s · 2.5 Go
2026-12-28 06:53:40    C772_73 : 2 opportunités · inchangé · 3 s · 2.2 Go
2026-12-28 06:53:44    C772_74 : 3 opportunités · rapport et opportunités · 4 s · 2.4 Go
2026-12-28 06:53:50    C772_76 : 1 opportunités · inchangé · 6 s · 2.3 Go
2026-12-28 06:53:54    C772_83 : 7 opportunités · inchangé · 4 s · 2.4 Go
2026-12-28 06:54:00    C772_89 : 0 opportunités · inchangé · 5 s · 2.2 Go
2026-12-28 06:54:05    C772_90 : 0 opportunités · inchangé · 5 s · 2.2 Go
2026-12-28 06:54:09    C772_93 : 1 opportunités · inchangé · 4 s · 2.4 Go
2026-12-28 06:56:07    C772_FR : 201 opportunités · rapport et opportunités · 118 s · 1.9 Go
2026-12-28 06:56:12    C794_40 : 0 opportunités · inchangé · 6 s · 2.3 Go
2026-12-28 06:56:26    C794_FR : 116 opportunités · inchangé · 14 s · 1.9 Go
2026-12-28 06:56:31    C805_34 : 7 opportunités · inchangé · 4 s · 2.4 Go
2026-12-28 06:56:35    C805_94 : 1 opportunités · inchangé · 5 s · 2.4 Go
2026-12-28 06:56:41    C923_07 : 0 opportunités · inchangé · 6 s · 1.9 Go
2026-12-28 06:56:47    C923_11 : 0 opportunités · inchangé · 6 s · 2.3 Go
2026-12-28 06:56:54    C923_13 : 0 opportunités · inchangé · 6 s · 2.4 Go
2026-12-28 06:56:57    C923_30 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-28 06:57:01    C923_34 : 1 opportunités · inchangé · 4 s · 2.4 Go
2026-12-28 06:57:07    C923_75 : 2 opportunités · inchangé · 6 s · 2.4 Go
2026-12-28 06:57:11    C923_77 : 0 opportunités · inchangé · 4 s · 2.4 Go
2026-12-28 06:57:20    C923_78 : 1 opportunités · inchangé · 9 s · 2.3 Go
2026-12-28 06:57:28    C923_84 : 4 opportunités · inchangé · 9 s · 2.3 Go
2026-12-28 06:57:32    C923_91 : 0 opportunités · inchangé · 4 s · 2.4 Go
2026-12-28 06:57:36    C923_92 : 0 opportunités · inchangé · 4 s · 2.4 Go
2026-12-28 06:57:41    C923_93 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-28 06:57:45    C923_94 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-28 06:57:48    C923_95 : 0 opportunités · inchangé · 4 s · 2.4 Go
2026-12-28 06:57:53    M01_01 : 7 opportunités · inchangé · 4 s · 2.6 Go
2026-12-28 06:58:13    M01_03 : 5 opportunités · inchangé · 20 s · 3.0 Go
2026-12-28 06:58:17    M01_04 : 4 opportunités · inchangé · 4 s · 2.6 Go
2026-12-28 06:58:35    M01_07 : 2 opportunités · inchangé · 18 s · 3.0 Go
2026-12-28 06:58:55    M01_16 : 4 opportunités · inchangé · 20 s · 3.2 Go
2026-12-28 06:59:03    M01_17 : 11 opportunités · opportunités · 8 s · 2.9 Go
2026-12-28 06:59:11    M01_21 : 17 opportunités · inchangé · 8 s · 2.9 Go
2026-12-28 06:59:30    M01_24 : 1 opportunités · inchangé · 19 s · 3.0 Go
2026-12-28 06:59:38    M01_25 : 7 opportunités · inchangé · 8 s · 3.0 Go
2026-12-28 06:59:46    M01_26 : 12 opportunités · inchangé · 8 s · 3.0 Go
2026-12-28 06:59:54    M01_27 : 4 opportunités · inchangé · 8 s · 2.9 Go
```
