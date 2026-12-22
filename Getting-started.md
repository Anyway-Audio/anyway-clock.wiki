# Getting started

From a fresh Raspberry Pi to a running clock. Some comfort with a terminal is needed. Choose your board first: [Hardware](Hardware).

> **Start in a PTP domain nobody uses,** such as 100. The examples say domain 0, which is where your audio devices are. The clock starts serving at once.

## With the scripts

They set up everything: packages, driver, firewall, services.

1. Write **Raspberry Pi OS Lite (64-bit)**, based on Debian 13, to a card. Set an account and turn on SSH in the Imager. Boot, and log in.
2. Get the code, with [Rust](https://rustup.rs) 1.95 or later installed:

   ```
   sudo apt install git build-essential
   git clone https://github.com/Anyway-Audio/anyway-clock && cd anyway-clock
   cargo build --release --locked
   ```

3. Make your settings:

   ```
   mkdir -p site
   cp provision/site.example.env site/site.env
   cp examples/plain-pi.toml site/clock.toml      # or examples/timehat.toml
   ```

   In `site/clock.toml`, add or change the line `domain = 100` (above the first `[section]`). In the `plain-pi` example, also set `serve = false` under `[ntp]`, or put your own network there.

   In `site/site.env`, fill in each `CHANGEME` that fits your board: host name, account, SSH public key. The scripts turn password log-in off once that key is in place.

4. Run them:

   ```
   sudo ./provision/provision.sh
   ```

   With a TimeHAT it asks for a reboot. Reboot, then run it again.

5. Look:

   ```
   sudo anyway-clock status
   ```

Every script can be run again safely. What each does: [docs/provisioning.md](https://github.com/Anyway-Audio/anyway-clock/blob/main/docs/provisioning.md).

## By hand

Step by step: [docs/getting-started.md](https://github.com/Anyway-Audio/anyway-clock/blob/main/docs/getting-started.md).

## Is it right?

`status` has two parts to compare: what the clock **announces**, and what it can **honestly** show. They should agree. It ends with 0 for good, 1 for a warning, 2 for a fault.

Next: [What the clock tells the network](What-the-clock-tells-the-network), then [Lead a network](Lead-a-network).
