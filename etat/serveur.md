# Serveur du moteur V2

Mis à jour le 30/12/2026 à 07:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : demandes des clients non traitées depuis plus de 15 min

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-30 06:29:04  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-29 07:55:49  5 ÉCHEC(S), 200 avis collectés, 457 couples recalculés, 139 republiés en 85.7 min |
| Passe DECP hebdomadaire | 2026-12-19 05:05:47  Passe hebdomadaire DECP 2026-12-19_decp : terminée avec échecs en 125.7 min, mémoire max 5150 Mo ; 446 couples recalculés, 1 bloqués par la garde (M12_80), échecs : M01_15 ; 431 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-29 08:00:55  Contrôle du 29/12 : rouge — 459 couples identiques au site ; collecte du matin : 2026-12-29 07:55:49  5 ÉCHEC(S), 200 avis collectés, 457 couples recalculés, 139 republiés en 85.7 min |

**Machine maintenant** : mémoire 2.49 Go sur 7.6 · charge 1.73 · disque 40.7 % · échange 0.0 Go

## Disque

Rythme des 14 derniers jours : +0.6 point(s) par semaine · 80 % dans **71.4 semaine(s)**

```
Mesure du 2026-12-30 05:45 :
  entrepot/sources                            3.62 Go
  entrepot/decp                               2.15 Go
  entrepot/passes                             1.74 Go
  entrepot/boamp                              1.45 Go
  entrepot/execution                          0.86 Go
  production/controles                        0.81 Go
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
  entrepot/sources_temoin.jsonl                  0 Mo
Croissance par dossier (depuis 2026-12-22, 8.0 j), en Go par semaine :
  entrepot/passes                               +0.28
  entrepot/boamp                                +0.01
  entrepot/execution                            +0.01
  entrepot/sources                              +0.01
Dernière purge (2026-12-30 05:45) : faite, 2 élément(s), 0.27 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.27 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 29/12 07:55 | 200 | 457 | 139 | 5 | 85.7 min |
| 28/12 07:50 | 154 | 420 | 104 | 5 | 80.1 min |
| 27/12 07:51 | 250 | 436 | 71 | 4 | 81.9 min |
| 26/12 07:53 | 540 | 443 | 120 | 5 | 83.7 min |
| 25/12 07:52 | 439 | 441 | 106 | 3 | 82.9 min |
| 24/12 07:55 | 839 | 446 | 143 | 1 | 85.4 min |
| 23/12 07:55 | 730 | 446 | 139 | 2 | 85.8 min |
| 22/12 07:53 | 384 | 445 | 144 | 0 | 83.9 min |
| 21/12 07:53 | 424 | 446 | 111 | 1 | 83.5 min |
| 20/12 07:55 | 814 | 446 | 183 | 0 | 85.1 min |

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
2026-12-29 08:00  Contrôle du 29/12 : rouge — 459 couples identiques au site ; collecte du matin : 2026-12-29 07:55:49  5 ÉCHEC(S), 200 avis collectés, 457 couples recalculés, 139 republiés en 85.7 min
```

## Tâches planifiées
```
NEXT                          LEFT LAST                              PASSED UNIT                     ACTIVATES
Thu 2026-12-31 05:45:00 CET    22h Wed 2026-12-30 05:45:01 CET 1h 15min ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2027-01-02 03:00:00 CET 2 days Sat 2026-12-26 03:00:03 CET            - tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Wed 2026-12-30 06:30:01 CET    30min ago tenderhit-collecte.timer tenderhit-collecte.service
-                                - Wed 2026-12-30 07:00:00 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Wed 2026-12-30 07:00:00 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-30 06:54:34    C772_26 : 2 opportunités · inchangé · 6 s · 2.1 Go
2026-12-30 06:54:40    C772_38 : 4 opportunités · inchangé · 6 s · 2.5 Go
2026-12-30 06:54:46    C772_39 : 3 opportunités · inchangé · 5 s · 2.2 Go
2026-12-30 06:54:52    C772_42 : 2 opportunités · inchangé · 6 s · 2.3 Go
2026-12-30 06:54:57    C772_43 : 0 opportunités · inchangé · 5 s · 2.0 Go
2026-12-30 06:55:03    C772_58 : 1 opportunités · inchangé · 6 s · 2.5 Go
2026-12-30 06:55:09    C772_63 : 3 opportunités · inchangé · 6 s · 2.2 Go
2026-12-30 06:55:13    C772_69 : 2 opportunités · inchangé · 4 s · 2.5 Go
2026-12-30 06:55:18    C772_70 : 0 opportunités · inchangé · 5 s · 2.2 Go
2026-12-30 06:55:24    C772_71 : 0 opportunités · inchangé · 6 s · 2.4 Go
2026-12-30 06:55:28    C772_73 : 2 opportunités · inchangé · 3 s · 2.3 Go
2026-12-30 06:55:31    C772_74 : 3 opportunités · inchangé · 4 s · 2.4 Go
2026-12-30 06:55:37    C772_76 : 1 opportunités · inchangé · 6 s · 2.3 Go
2026-12-30 06:55:41    C772_83 : 8 opportunités · inchangé · 4 s · 2.3 Go
2026-12-30 06:55:47    C772_89 : 0 opportunités · inchangé · 6 s · 2.3 Go
2026-12-30 06:55:52    C772_90 : 0 opportunités · inchangé · 5 s · 2.2 Go
2026-12-30 06:55:56    C772_93 : 1 opportunités · inchangé · 4 s · 2.4 Go
2026-12-30 06:57:53    C772_FR : 205 opportunités · rapport et opportunités · 117 s · 1.9 Go
2026-12-30 06:57:59    C794_40 : 0 opportunités · inchangé · 6 s · 2.3 Go
2026-12-30 06:58:14    C794_FR : 127 opportunités · rapport et opportunités · 1 identifiant DECP raccourci · 15 s · 1.8 Go
2026-12-30 06:58:18    C805_34 : 7 opportunités · inchangé · 4 s · 2.4 Go
2026-12-30 06:58:23    C805_94 : 2 opportunités · inchangé · 5 s · 2.4 Go
2026-12-30 06:58:28    C921_15 : 0 opportunités · inchangé · 5 s · 2.2 Go
2026-12-30 06:58:34    C921_59 : 0 opportunités · inchangé · 6 s · 2.4 Go
2026-12-30 06:58:40    C921_62 : 0 opportunités · inchangé · 6 s · 2.3 Go
2026-12-30 06:58:44    C921_69 : 2 opportunités · inchangé · 4 s · 2.4 Go
2026-12-30 06:58:50    C921_74 : 0 opportunités · inchangé · 6 s · 2.4 Go
2026-12-30 06:58:55    C923_07 : 0 opportunités · inchangé · 6 s · 2.0 Go
2026-12-30 06:59:02    C923_11 : 0 opportunités · inchangé · 6 s · 2.4 Go
2026-12-30 06:59:08    C923_13 : 0 opportunités · inchangé · 6 s · 2.3 Go
2026-12-30 06:59:12    C923_30 : 0 opportunités · inchangé · 4 s · 2.5 Go
2026-12-30 06:59:16    C923_34 : 1 opportunités · inchangé · 4 s · 2.5 Go
2026-12-30 06:59:22    C923_75 : 4 opportunités · inchangé · 6 s · 2.3 Go
2026-12-30 06:59:26    C923_77 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-30 06:59:34    C923_78 : 1 opportunités · inchangé · 9 s · 2.4 Go
2026-12-30 06:59:43    C923_84 : 4 opportunités · inchangé · 9 s · 2.3 Go
2026-12-30 06:59:47    C923_91 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-30 06:59:51    C923_92 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-30 06:59:55    C923_93 : 0 opportunités · inchangé · 4 s · 2.3 Go
2026-12-30 06:59:59    C923_94 : 0 opportunités · inchangé · 4 s · 2.3 Go
```
