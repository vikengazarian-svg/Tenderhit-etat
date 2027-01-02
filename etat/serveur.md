# Serveur du moteur V2

Mis à jour le 02/01/2027 à 05:24 · publication : **EN SERVICE (publie sur le site)**

## 🟢 **Tout va bien**

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2027-01-02 05:24:03  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2027-01-01 07:52:14  OK, 225 avis collectés, 417 couples recalculés, 417 republiés en 82.2 min |
| Passe DECP hebdomadaire | 2027-01-02 05:23:30  Passe hebdomadaire DECP 2027-01-02_decp : terminée en 143.5 min, mémoire max 5092 Mo ; 461 couples recalculés, 1 bloqués par la garde (M09_80) ; 439 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2027-01-01 07:57:24  Contrôle du 01/01 : vert — 461 couples identiques au site ; tâches à l'heure, site à jour |

**Machine maintenant** : mémoire 0.51 Go sur 7.6 · charge 0.00 · disque 41.1 % · échange 0.01 Go

## Disque

Rythme des 14 derniers jours : +0.6 point(s) par semaine · 80 % dans **64.8 semaine(s)**

```
Mesure du 2027-01-02 05:23 :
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
  entrepot/passes                               +0.33
  entrepot/boamp                                +0.01
  entrepot/execution                            +0.01
  entrepot/sources                              +0.01
  production/controles                          +0.01
Dernière purge (2027-01-02 05:23) : faite, 4 élément(s), 0.88 Go libérés · decp_telechargees 1 (0.28 Go) · fusions 1 (0.0 Go) · passes_decp 1 (0.33 Go) · photographies_controle 1 (0.27 Go)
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
NEXT                           LEFT LAST                              PASSED UNIT                     ACTIVATES
Sat 2027-01-02 05:25:00 CET     56s Sat 2027-01-02 05:24:01 CET       1s ago tenderhit-demandes.timer tenderhit-demandes.service
Sat 2027-01-02 05:45:00 CET   20min Fri 2027-01-01 05:45:01 CET      23h ago tenderhit-purge.timer    tenderhit-purge.service
Sat 2027-01-02 06:30:00 CET 1h 5min Fri 2027-01-01 06:30:01 CET      22h ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2027-01-09 03:00:00 CET  6 days Sat 2027-01-02 03:00:01 CET 2h 24min ago tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                 - Sat 2027-01-02 05:24:01 CET       1s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
2027-01-01 07:44:45    P1005_35 : 15 opportunités · rapport et opportunités · 12 s · 2.7 Go
2027-01-01 07:44:56    P1005_56 : 4 opportunités · rapport et opportunités · 10 s · 2.8 Go
2027-01-01 07:45:12    P1005_59 : 17 opportunités · rapport et opportunités · 16 s · 2.3 Go
2027-01-01 07:45:22    P1005_60 : 3 opportunités · rapport et opportunités · 10 s · 2.7 Go
2027-01-01 07:45:47    P1005_75 : 38 opportunités · rapport et opportunités · 25 s · 2.3 Go
2027-01-01 07:45:59    P1005_76 : 5 opportunités · rapport et opportunités · 3 identifiants DECP raccourcis · 12 s · 2.5 Go
2027-01-01 07:46:08    P1005_80 : 2 opportunités · rapport et opportunités · 10 s · 2.6 Go
2027-01-01 07:46:22    P1005_93 : 11 opportunités · rapport et opportunités · 14 s · 2.3 Go
2027-01-01 07:47:26    P1006_01 : 0 opportunités · rapport et opportunités · 64 s · 4.8 Go
2027-01-01 07:48:38    P1006_69 : 0 opportunités · rapport et opportunités · 71 s · 5.0 Go
2027-01-01 07:49:49    P1007_38 : 16 opportunités · rapport et opportunités · 71 s · 4.9 Go
2027-01-01 07:49:57    P1008_27 : 5 opportunités · rapport et opportunités · 9 s · 2.5 Go
2027-01-01 07:50:18    P1008_75 : 23 opportunités · rapport et opportunités · 21 s · 2.5 Go
2027-01-01 07:50:30    P1008_77 : 19 opportunités · rapport et opportunités · 12 s · 2.5 Go
2027-01-01 07:50:43    P1008_78 : 11 opportunités · rapport et opportunités · 12 s · 2.3 Go
2027-01-01 07:50:54    P1008_91 : 22 opportunités · rapport et opportunités · 12 s · 2.5 Go
2027-01-01 07:51:07    P1008_92 : 11 opportunités · rapport et opportunités · 13 s · 2.4 Go
2027-01-01 07:51:20    P1008_93 : 14 opportunités · rapport et opportunités · 13 s · 2.5 Go
2027-01-01 07:51:32    P1008_94 : 11 opportunités · rapport et opportunités · 12 s · 2.5 Go
2027-01-01 07:51:43    P1008_95 : 9 opportunités · rapport et opportunités · 11 s · 2.4 Go
2027-01-01 07:51:56    P1009_33 : 5 opportunités · rapport et opportunités · 13 s · 2.6 Go
2027-01-01 07:52:10    P1010_33 : 15 opportunités · rapport et opportunités · 15 s · 2.5 Go
2027-01-01 07:52:10    mémoire par couple : pic 5.0 Go sur P1006_69 · puis P1007_38 4.9 Go, P1006_01 4.8 Go, M01_59 4.2 Go, M01_76 4.2 Go
2027-01-01 07:52:11    marché précédent : 10 appel(s) d'offres calculé(s) aujourd'hui, 6536 déjà en mémoire
2027-01-01 07:52:14    contrats des chaînes : 5 envoyé(s), 2 retiré(s), 4044 cité(s) au total
2027-01-01 07:52:14  OK, 225 avis collectés, 417 couples recalculés, 417 republiés en 82.2 min
2027-01-01 07:57:24  Contrôle du 01/01 : vert — 461 couples identiques au site ; tâches à l'heure, site à jour
2027-01-02 03:34:40  tables du marché : 20 activité(s) en erreur (M34, M35, M36, M37, M38, M39, M40, M41, M42, M43, M44, M45, P1002, P1003, P1004, P1005, P1007, P1008, P1009, P1010), nouvel essai 1/2 dans 120 s — M34 : erreur 500 ; M35 : erreur 500 ; M36 : erreur 500 ; M37 : erreur 500 ; M38 : erreur 500
2027-01-02 03:39:45  tables du marché : 331 activité(s) envoyée(s), 1 inchangée(s), 2540557 lignes en 1023 paquets ; reprises : 1
2027-01-02 03:40:28  contrats : 1616304 contrats préparés en 42 s
2027-01-02 03:41:28  contrats : chaînage, 500000 contrats lus (60 s)
2027-01-02 03:41:58  contrats : chaînage, 1000000 contrats lus (90 s)
2027-01-02 03:43:38  contrats : chaînage, 1500000 contrats lus (189 s)
2027-01-02 03:44:14  contrats : 2841 contrats nouveaux, 98379 modifiés, 311 disparus ; marché précédent à recalculer pour 1609 appels d'offres (1369 sans précédent chez un acheteur touché, 240 citant un contrat modifié ou disparu) ; 0 appels d'offres clos retirés de la mémoire
2027-01-02 03:44:15  contrats : 1616304 contrats (291043 doublons fusionnés), chaînage {'aucun': 1311824, 'probable': 114119, 'sur': 190361} en 269.6 s
2027-01-02 05:23:30  Passe hebdomadaire DECP 2027-01-02_decp : terminée en 143.5 min, mémoire max 5092 Mo ; 461 couples recalculés, 1 bloqués par la garde (M09_80) ; 439 couples publiés, tables d'aide publiées
2027-01-02 05:23:30  garde : M09_80 bloqué — attributions_baisse_pct 90.3 % (seuil 10 %); historique_baisse_pct 89.7 % (seuil 10 %); entreprises_baisse_pct 88.1 % (seuil 15 %)
2027-01-02 05:23:30  passe DECP, par étape : telecharger 0.3 min 0.1 Go · installer 0.0 min 0.1 Go · preparer 0.1 min 2.3 Go · chiffrer 0.9 min 1.6 Go · aides 0.3 min 1.5 Go · etiqueter 1.6 min 1.3 Go · marche 36.5 min 4.3 Go · contrats 4.5 min 3.6 Go · couples 88.6 min 5.1 Go · publier_aides 10.6 min 0.8 Go
2027-01-02 05:23:30  passe DECP, mémoire par couple : pic 5.1 Go sur P1006_01 · puis P1006_69 4.8 Go, P1007_38 4.8 Go, M01_77 4.1 Go, M01_14 4.1 Go
2027-01-02 05:23:30  purge du disque faite : 4 élément(s), 0.88 Go libérés — decp_telechargees 1 (0.28 Go), fusions 1 (0.0 Go), passes_decp 1 (0.33 Go), photographies_controle 1 (0.27 Go)
```
