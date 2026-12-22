# Lead a network

A new grandmaster moves every follower to its time. If that time differs from the old one, audio may glitch. So prove the clock first, in a domain of its own.

## Prove it

The full list is [docs/proving.md](https://github.com/Anyway-Audio/anyway-clock/blob/main/docs/proving.md). In short:

1. GPS locks and stays locked for 30 minutes. (With GPS only.)
2. The card's clock stays close to the GPS pulse for an hour. (With GPS only.)
3. It leads its own domain for 24 hours with no fault.
4. Another computer follows it for an hour. Its offset stays small.
5. You know what the present leader announces, and which clock will win.
6. Nobody can change its rank over the network.

Nobody has finished this list on a TimeHAT yet.

A follower for step 4 can be any Linux computer with [Anyway Stream](https://github.com/Anyway-Audio/anyway-stream/wiki/Getting-started):

```
anyway ptp --interface 192.0.2.10 --domain 100 --no-serve --seconds 3600
```

## Move it to the real domain

1. Choose a quiet moment. Tell the people who use the network.
2. Set `domain` in `clock.toml`. AES67 devices are normally on 0, ST 2110 plants on 127.
3. Run `sudo ./provision/provision.sh`, then `sudo anyway-clock status`.
4. Watch one follower for half an hour.

To go back, set the old domain and run the script again.

## Which clock wins?

The lowest priority1. A TimeHAT announces 128 and leads Dante devices such as an AVIO (249) and computers running Anyway (250). Against another grandmaster at 128 the better quality wins.

**Two clocks:** pin one as primary and one as backup.

```
sudo anyway-clock pin primary      # on the first
sudo anyway-clock pin backup       # on the second
```

## Protect it

- The set-up closes PTP management to everyone but the hosts you list in `PTP_MANAGERS`.
- On the switch, let only the clock's port offer time. See [Firewalls and switches](https://github.com/Anyway-Audio/anyway-stream/wiki/Firewalls-and-switches#protect-the-clock).
