# Monitoring

## Look now

```
sudo anyway-clock status
```

With the scripts installed, one line goes to the journal every 10 seconds:

```
journalctl -t anyway-clock-record --since -1h
```

## Prometheus

In `site/site.env`, set `SERVE_ARGS="--metrics 192.0.2.5:9101"` with the clock's own address, and run `provision.sh` again. The scripts' firewall does not open this port: add a rule for TCP 9101 from your monitoring computer. Then:

```
curl http://192.0.2.5:9101/metrics
```

It is read-only, and answers its own subnet only.

| Question | Metric | Alarm when |
|---|---|---|
| Is anything wrong? | `anyway_clock_healthy` | 0 for a minute |
| Does it tell the truth? | `anyway_clock_quality_honest` | 0 for 5 minutes |
| Is GPS locked? | `anyway_clock_gnss_locked` | 0 |
| Is GPS doubted? | `anyway_clock_gnss_sanity_alarm` | 1 |
| Does it lead? | `anyway_clock_leading` | Not what you expect |
| Is a pin waiting? | `anyway_clock_role_applied` | 0 for 10 minutes |

Every metric: [docs/metrics.md](https://github.com/Anyway-Audio/anyway-clock/blob/main/docs/metrics.md). For the audio side, see [Anyway Route's metrics](https://github.com/Anyway-Audio/anyway-route/wiki/Monitoring).

Anyway Route's page cannot find this clock by itself yet. It shows it as the leader once an engine follows it, and may raise "Unknown leader". Click **Trust leaders** there.
