# Serveur du moteur V2

Mis à jour le 24/12/2026 à 10:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : contrôle quotidien rouge ; pas de collecte réussie aujourd'hui

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-24 09:59:07  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-24 07:55:25  1 ÉCHEC(S), 839 avis collectés, 446 couples recalculés, 143 republiés en 85.4 min |
| Passe DECP hebdomadaire | 2026-12-19 05:05:47  Passe hebdomadaire DECP 2026-12-19_decp : terminée avec échecs en 125.7 min, mémoire max 5150 Mo ; 446 couples recalculés, 1 bloqués par la garde (M12_80), échecs : M01_15 ; 431 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-24 08:00:39  Contrôle du 24/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-24 07:55:25  1 ÉCHEC(S), 839 avis collectés, 446 couples recalculés, 143 republiés en 85.4 min |

**Machine maintenant** : mémoire 0.49 Go sur 7.6 · charge 0.00 · disque 40.5 % · échange 0.02 Go

## Disque

Rythme des 14 derniers jours : +0.4 point(s) par semaine · 80 % dans **98.7 semaine(s)**

```
Mesure du 2026-12-24 05:45 :
  entrepot/sources                            3.62 Go
  entrepot/decp                               2.15 Go
  entrepot/boamp                              1.45 Go
  entrepot/passes                             1.42 Go
  entrepot/execution                          0.85 Go
  production/controles                        0.81 Go
  parallele                                   0.35 Go
  production/publies                          0.30 Go
  entrepot/marche                             0.26 Go
  entrepot/photographie                       0.23 Go
  entrepot/contrats                           0.20 Go
  entrepot/etiquettes                           38 Mo
  entrepot/referentiel                          16 Mo
  production/(fichiers)                          4 Mo
  entrepot/mesures.jsonl                         4 Mo
  entrepot/avis                                  3 Mo
  entrepot/tmp                                   3 Mo
  logs                                           3 Mo
  entrepot/sirene                                2 Mo
  entrepot/sources_temoin.jsonl                  0 Mo
Croissance par dossier (depuis 2026-12-17, 7.0 j), en Go par semaine :
  entrepot/passes                               +0.05
  production/controles                          +0.02
  entrepot/boamp                                +0.01
  entrepot/execution                            +0.01
  entrepot/sources                              +0.01
Dernière purge (2026-12-24 05:45) : faite, 2 élément(s), 0.27 Go libérés · fusions 1 (0.0 Go) · photographies_controle 1 (0.27 Go)
```

## Performances

![Durée des collectes](graphiques/collectes.svg)

![Temps par couple](graphiques/temps_couple.svg)

![Mémoire](graphiques/memoire.svg)

Les mesures d'avant la bascule viennent du PC ; celles d'après, du serveur.

### 10 dernières collectes

| Quand | Avis | Couples recalculés | Republiés | Échecs | Durée |
|---|---:|---:|---:|---:|---:|
| 24/12 07:55 | 839 | 446 | 143 | 1 | 85.4 min |
| 23/12 07:55 | 730 | 446 | 139 | 2 | 85.8 min |
| 22/12 07:53 | 384 | 445 | 144 | 0 | 83.9 min |
| 21/12 07:53 | 424 | 446 | 111 | 1 | 83.5 min |
| 20/12 07:55 | 814 | 446 | 183 | 0 | 85.1 min |
| 19/12 07:55 | 1425 | 446 | 175 | 1 | 85.4 min |
| 17/12 07:55 | 841 | 445 | 167 | 2 | 85.1 min |
| 16/12 07:49 | 388 | 423 | 114 | 0 | 79.2 min |
| 15/12 07:47 | 482 | 410 | 122 | 0 | 77.8 min |
| 14/12 07:46 | 309 | 405 | 45 | 0 | 76.1 min |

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
2026-12-10 07:50  Contrôle du 10/12 : vert — 401 couples identiques au site ; tâches à l'heure, site à jour
2026-12-11 07:50  Contrôle du 11/12 : vert — 405 couples identiques au site ; tâches à l'heure, site à jour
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
```

## Tâches planifiées
```
NEXT                             LEFT LAST                              PASSED UNIT                     ACTIVATES
Fri 2026-12-25 05:45:00 CET       19h Thu 2026-12-24 05:45:03 CET 4h 15min ago tenderhit-purge.timer    tenderhit-purge.service
Fri 2026-12-25 06:30:00 CET       20h Thu 2026-12-24 06:30:03 CET 3h 30min ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2026-12-26 03:00:00 CET 1 day 16h Sat 2026-12-19 03:00:03 CET   5 days ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                   - Thu 2026-12-24 10:00:03 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                   - Thu 2026-12-24 10:00:03 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2026-12-24 07:45:59    M37_59 : 11 opportunités · rapport et opportunités · 13 s · 2.6 Go
2026-12-24 07:46:06    M37_63 : 9 opportunités · inchangé · 7 s · 2.5 Go
2026-12-24 07:46:19    M37_75 : 25 opportunités · rapport et opportunités · 13 s · 2.5 Go
2026-12-24 07:46:26    M37_77 : 8 opportunités · inchangé · 8 s · 2.4 Go
2026-12-24 07:46:35    M37_94 : 4 opportunités · rapport et opportunités · 8 s · 2.6 Go
2026-12-24 07:46:48    M39_13 : 14 opportunités · inchangé · 13 s · 2.8 Go
2026-12-24 07:46:59    M40_05 : 0 opportunités · rapport et opportunités · 12 s · 2.4 Go
2026-12-24 07:47:06    M40_76 : 2 opportunités · inchangé · 6 s · 2.3 Go
2026-12-24 07:47:20    M44_01 : 0 opportunités · rapport et opportunités · 14 s · 2.5 Go
2026-12-24 07:47:29    M44_69 : 0 opportunités · rapport et opportunités · 8 s · 2.4 Go
2026-12-24 07:47:38    P1005_14 : 2 opportunités · inchangé · 9 s · 2.6 Go
2026-12-24 07:47:47    P1005_22 : 11 opportunités · inchangé · 9 s · 2.5 Go
2026-12-24 07:47:55    P1005_27 : 2 opportunités · inchangé · 8 s · 2.6 Go
2026-12-24 07:48:04    P1005_29 : 9 opportunités · inchangé · 9 s · 2.5 Go
2026-12-24 07:48:16    P1005_35 : 15 opportunités · inchangé · 11 s · 2.5 Go
2026-12-24 07:48:25    P1005_56 : 4 opportunités · inchangé · 9 s · 2.4 Go
2026-12-24 07:48:43    P1005_59 : 16 opportunités · rapport et opportunités · 18 s · 2.2 Go
2026-12-24 07:48:53    P1005_60 : 3 opportunités · inchangé · 9 s · 2.7 Go
2026-12-24 07:49:18    P1005_75 : 41 opportunités · rapport et opportunités · 25 s · 2.4 Go
2026-12-24 07:49:29    P1005_76 : 5 opportunités · inchangé · 11 s · 2.5 Go
2026-12-24 07:49:38    P1005_80 : 3 opportunités · inchangé · 9 s · 2.6 Go
2026-12-24 07:49:51    P1005_93 : 11 opportunités · inchangé · 13 s · 2.3 Go
2026-12-24 07:50:57    P1006_01 : 0 opportunités · inchangé · 67 s · 5.0 Go
2026-12-24 07:52:11    P1006_69 : 0 opportunités · inchangé · 74 s · 5.4 Go
2026-12-24 07:53:26    P1007_38 : 14 opportunités · inchangé · 75 s · 5.4 Go
2026-12-24 07:53:34    P1008_27 : 5 opportunités · inchangé · 8 s · 2.4 Go
2026-12-24 07:53:41    P1008_28 : 3 opportunités · inchangé · 7 s · 2.4 Go
2026-12-24 07:54:01    P1008_75 : 27 opportunités · inchangé · 20 s · 2.3 Go
2026-12-24 07:54:13    P1008_77 : 21 opportunités · inchangé · 12 s · 2.5 Go
2026-12-24 07:54:23    P1008_78 : 10 opportunités · inchangé · 11 s · 2.3 Go
2026-12-24 07:54:34    P1008_91 : 21 opportunités · inchangé · 11 s · 2.5 Go
2026-12-24 07:54:46    P1008_92 : 11 opportunités · inchangé · 12 s · 2.3 Go
2026-12-24 07:54:58    P1008_93 : 13 opportunités · inchangé · 12 s · 2.2 Go
2026-12-24 07:55:11    P1008_94 : 10 opportunités · rapport et opportunités · 13 s · 2.5 Go
2026-12-24 07:55:22    P1008_95 : 10 opportunités · opportunités · 11 s · 2.5 Go
2026-12-24 07:55:22    mémoire par couple : pic 5.4 Go sur P1006_69 · puis P1007_38 5.4 Go, P1006_01 5.0 Go, M01_73 3.3 Go, M01_90 3.3 Go
2026-12-24 07:55:22    marché précédent : 66 appel(s) d'offres calculé(s) aujourd'hui, 6418 déjà en mémoire
2026-12-24 07:55:25    contrats des chaînes : 22 envoyé(s), 4 retiré(s), 3946 cité(s) au total
2026-12-24 07:55:25  1 ÉCHEC(S), 839 avis collectés, 446 couples recalculés, 143 republiés en 85.4 min
2026-12-24 08:00:39  Contrôle du 24/12 : rouge — 446 couples identiques au site ; collecte du matin : 2026-12-24 07:55:25  1 ÉCHEC(S), 839 avis collectés, 446 couples recalculés, 143 republiés en 85.4 min
```
