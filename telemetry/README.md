# Warstwa telemetrii — Telegraf gNMI Collector

Telegraf zbiera streaming telemetry z 6 urządzeń Arista cEOS (2 spine + 4 leaf)
przez gNMI (port 6030, VRF MGMT) i zapisuje próbki do pliku lokalnego.

## Wymagania wstępne

1. Lab ContainerLab musi być uruchomiony (`clab deploy -t lab.clab.yml`).
2. Na urządzeniach musi być włączone `management api gnmi` — patrz etap 3 (AVD).
3. Docker i Docker Compose (v2) zainstalowane na hoście.

## Uruchomienie

```bash
cd telemetry
docker compose up -d
```

Sprawdzenie statusu:
```bash
docker compose ps
docker logs telegraf-collector --follow
```

## Weryfikacja napływu próbek

```bash
# Podgląd na żywo — próbki w formacie InfluxLine Protocol
tail -f telemetry/output/metrics.out

# Filtrowanie konkretnych metryk
grep interface_counters telemetry/output/metrics.out | tail -5
grep bgp_neighbors      telemetry/output/metrics.out | tail -5
grep system_memory      telemetry/output/metrics.out | tail -5
grep mlag               telemetry/output/metrics.out | tail -5
```

Próbka pojawia się co 30 sekund per urządzenie per subskrypcja.
Jeśli plik jest pusty po >60s, sprawdź logi (`docker logs telegraf-collector`).

## Zatrzymanie

```bash
cd telemetry
docker compose down
```

## Kolejny etap — Azure Event Hub

Odkomentuj sekcję `[[outputs.kafka]]` w `telegraf.conf` i uzupełnij:
- `brokers` — adres Kafka endpoint w Event Hub Namespace
- `sasl_password` — Primary Connection String z polityki dostępu

## Struktura plików

```
telemetry/
├── docker-compose.yml   # serwis Telegraf, sieć custom_mgmt (external)
├── telegraf.conf        # konfiguracja kolekcji gNMI i outputów
├── output/              # próbki zapisywane przez outputs.file (gitignored)
└── README.md            # ten plik
```
