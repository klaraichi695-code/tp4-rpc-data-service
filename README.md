 TP4 – Mini RPC Data Service (Ingestion + Stats)

## Objectif

Construire un service RPC complet sur HTTP avec routeur de méthodes, threading, métriques et logs structurés JSON.

---

## Prérequis

- Python 3.11+

---

## Installation

```bash
cd TPs/TP4_RPC_DataService
# Pas de dépendances externes
Exécution
Option 1 – Démo sans réseau
bash
python cli.py --demo
Option 2 – Mode réseau réel (2 terminaux)
bash
# Terminal 1
python src/server.py

# Terminal 2
python cli.py ping
python cli.py ingest
python cli.py stats --date 2026-03-09
python cli.py top --n 3
Structure
text
TP4_RPC_DataService/
├── cli.py                  # Interface CLI + démo
├── src/
│   ├── models.py           # Dataclasses RPC
│   ├── rpc_protocol.py     # Construction/validation
│   ├── router.py           # MethodRouter
│   ├── services.py         # Logique métier
│   ├── server.py           # Serveur HTTP
│   ├── client.py           # Client RPC
│   └── observability.py    # Logs JSON + métriques
├── logs/                   # Journaux
└── outputs/                # Résultats
Méthodes RPC
Méthode	Params	Résultat
health.ping	{}	{status, ts}
ingest.batch	{readings: [...]}	{accepted, rejected, errors}
stats.daily_summary	{date}	{count, avg, min, max}
stats.top_sensors	{n}	{sensors: [{sensor_id, avg}]}
Codes d'erreur
Code	Signification
-32700	Parse error (JSON invalide)
-32601	Method not found
-32602	Invalid params
-32603	Internal error (retriable)
1002	Payload too large
Résultats
Indicateur	Valeur
Lectures reçues	10
Acceptées	6
Rejetées	4
Fichiers générés :

outputs/ingested_data.csv

outputs/run_report.json

logs/server.log (JSON structuré)

Sortie console (démo)
text
============================================================
  DÉMO TP4 — Mini RPC Data Service (sans réseau)
============================================================

Méthodes disponibles : ['health.ping', 'ingest.batch', 'stats.daily_summary', 'stats.top_sensors']

[1] health.ping
    → {'status': 'ok', 'ts': '2026-06-05T10:00:00'}

[2] ingest.batch (10 lectures)
    → accepted=6, rejected=4

[3] stats.daily_summary (2026-03-09)
    → {'date': '2026-03-09', 'count': 6, 'avg': 17.63, 'min': -5.1, 'max': 25.3}

[4] stats.top_sensors (n=3)
       S01 : avg=24.3
       S02 : avg=19.0
       S03 : avg=19.0

 Toutes les vérifications passent !
Difficultés rencontrées
ThreadingHTTPServer : bien gérer l'accès concurrent aux données partagées (Lock)

Stratégie de retry : distinguer erreurs retriables (-32603) des erreurs non retriables

Logs structurés JSON : format exploitable par des outils comme ELK
