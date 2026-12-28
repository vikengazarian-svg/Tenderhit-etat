# Serveur du moteur V2

Mis à jour le 28/12/2026 à 12:00 · publication : **EN SERVICE (publie sur le site)**

## 🔴 **À regarder** : contrôle quotidien rouge ; pas de collecte réussie aujourd'hui

| Passe | Dernier résultat |
|---|---|
| Demandes des clients | 2026-12-28 11:59:04  connexion OK, 0 couple(s) en attente : aucun |
| Collecte des appels d'offres | 2026-12-28 07:50:06  5 ÉCHEC(S), 154 avis collectés, 420 couples recalculés, 104 republiés en 80.1 min |
| Passe DECP hebdomadaire | 2026-12-19 05:05:47  Passe hebdomadaire DECP 2026-12-19_decp : terminée avec échecs en 125.7 min, mémoire max 5150 Mo ; 446 couples recalculés, 1 bloqués par la garde (M12_80), échecs : M01_15 ; 431 couples publiés, tables d'aide publiées |
| Contrôle quotidien | 2026-12-28 07:55:18  Contrôle du 28/12 : rouge — 448 couples identiques au site ; collecte du matin : 2026-12-28 07:50:06  5 ÉCHEC(S), 154 avis collectés, 420 couples recalculés, 104 republiés en 80.1 min |

**Machine maintenant** : mémoire 0.52 Go sur 7.6 · charge 0.00 · disque 41.2 % · échange 0.0 Go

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
- 08:50 : (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 7 s
- 08:50 : (édition 2026-12, 8 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 7 s
- 08:50 : (édition 2026-12, 2 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 9 s
- 08:50 : (édition 2026-12, 8 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 6 s
- 08:50 : (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 9 s
- 08:50 : (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 8 s
- 08:51 : (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 8 s
- 08:51 : (édition 2026-12, 2 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 6 s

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
Tue 2026-12-29 05:45:00 CET    17h Mon 2026-12-28 05:45:01 CET       6h ago tenderhit-purge.timer    tenderhit-purge.service
Tue 2026-12-29 06:30:00 CET    18h Mon 2026-12-28 06:30:01 CET 5h 30min ago tenderhit-collecte.timer tenderhit-collecte.service
Sat 2027-01-02 03:00:00 CET 4 days Sat 2026-12-26 03:00:03 CET            - tenderhit-hebdo.timer    tenderhit-hebdo.service
-                                - Mon 2026-12-28 12:00:01 CET       2s ago tenderhit-demandes.timer tenderhit-demandes.service
-                                - Mon 2026-12-28 12:00:01 CET       2s ago tenderhit-relais.timer   tenderhit-relais.service

5 timers listed.
```

## Fin du journal du moteur
```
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
2026-12-28 08:50:07  C323_15 : demande en attente
2026-12-28 08:50:14    publié (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 7 s
2026-12-28 08:50:14  C323_59 : demande en attente
2026-12-28 08:50:21    publié (édition 2026-12, 8 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 7 s
2026-12-28 08:50:21  C323_62 : demande en attente
2026-12-28 08:50:30    publié (édition 2026-12, 2 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 9 s
2026-12-28 08:50:30  C323_69 : demande en attente
2026-12-28 08:50:36    publié (édition 2026-12, 8 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 6 s
2026-12-28 08:50:36  C921_15 : demande en attente
2026-12-28 08:50:45    publié (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 9 s
2026-12-28 08:50:45  C921_59 : demande en attente
2026-12-28 08:50:54    publié (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 8 s
2026-12-28 08:50:54  C921_62 : demande en attente
2026-12-28 08:51:02    publié (édition 2026-12, 0 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : 0) en 8 s
2026-12-28 08:51:02  C921_69 : demande en attente
2026-12-28 08:51:05    ÉCHEC 1/3 : CAUSE : _duckdb.OutOfMemoryException: Out of Memory Error: failed to allocate data of size 128.0 MiB (1.5 GiB/1.6 GiB used) · ur/generer.py", line 53, in <module>
    B, n = extraire(zone_imposee)
           ~~~~~~~~^^^^^^^^^^^^^^
  File "/srv/tenderhit/entrepot/execution/moteur/generer.py", line 41, in extraire
    subprocess.run([py, str(HERE / 'extract.py'), mid, dep] + ([f'--zone={zone}'] if zone else []), check=True)
    ~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/subprocess.py", line 578, in run
    raise CalledProcessError(retcode, process.args,
                             output=stdout, stderr=stderr)
subprocess.CalledProcessError: Command '['/srv/tenderhit/env/bin/python', '/srv/tenderhit/entrepot/execution/moteur/extract.py', 'C921', '69']' returned non-zero exit status 1.

2026-12-28 08:51:12  tables du marché : 1 activité(s) envoyée(s), 0 inchangée(s), 6637 lignes en 6 paquets
2026-12-28 08:51:16  C921_69 : demande en attente
2026-12-28 08:51:21    publié (édition 2026-12, 2 opportunités, 1 demande(s) livrée(s), attributions anciennes retirées : None) en 6 s
```
