# Anyway Clock

Anyway Clock turns a Raspberry Pi into a PTP clock for an audio network, with GPS or without. It sets up linuxptp and chrony, says honestly how good the time is, and lets you decide which clock leads.

> **No release yet.** This wiki describes the main branch, which you build yourself. It is an alpha. **The GPS path has not run on real hardware yet.** Do not make it the only clock of a network that people rely on.

## Do I need it?

Probably not. Every AES67 network needs one good clock, and a Dante device or any PTP grandmaster is one already. [PTP clocks, simply](https://github.com/Anyway-Audio/anyway-stream/wiki/PTP-basics-and-domains) explains.

It is for you if you want a clock tied to GPS time, on open hardware, that you can watch and control.

## Start here

| I want to... | Page |
|---|---|
| Know what to buy or use | [Hardware](Hardware) |
| Set it up | [Getting started](Getting-started) |
| Know what the clock claims, and why | [What the clock tells the network](What-the-clock-tells-the-network) |
| Use the commands | [Commands](Commands) |
| Make it the leader | [Lead a network](Lead-a-network) |
| Give computers NTP time too | [Serve NTP](Serve-NTP) |
| Watch it | [Monitoring](Monitoring) |
| Fix a problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |
| See which standards it follows | [Standards and departures](Standards-and-departures) |
| See what is being built | [In development](In-development) |

## The family

Anyway Clock is one part of [Anyway Audio](https://anyway.audio). [How the products fit together](https://github.com/Anyway-Audio/anyway-route/wiki/How-the-products-fit-together). It works with any AES67 or ST 2110 network, not only with Anyway.

## Credits

Ideas from Jeff Geerling's [Time Pi](https://github.com/geerlingguy/time-pi) and the Time Appliances Project's [TimeHAT](https://github.com/Time-Appliances-Project/TimeHAT). No code or text from either.
