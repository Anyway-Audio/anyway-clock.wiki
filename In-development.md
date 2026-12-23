# In development

**None of this is ready.** Some of it is written and waiting, some is being written. It may change or be dropped. There are no dates.

- **The first run on a TimeHAT,** and then a first release.
- **An NTP server and client of our own,** in Rust, to stand beside chrony. A Raspberry Pi has kept its clock with it for 8 hours of a 24-hour test: typically 0.7 ms (thousandths of a second) from three public time servers it does not use, and 4.5 ms at most after the first hour. Part of that is the internet, not the clock.
- **The clock on Anyway Route's page:** see it and pin it there.
- **A plain Pi in true time,** set from NTP.
- **Safer handling of a lost or stale GPS lock,** from a review of the code.
- **A compliance switch,** the same one as in the other products.

**Only if a measurement shows it is worth it:** a clock servo of our own, in Rust, in place of linuxptp's.

More work on PTP and NTP waits for the TimeHAT, so that we can measure against true time. How exactly Anyway follows PTP today: [Clock accuracy](https://github.com/Anyway-Audio/anyway-stream/wiki/Clock-accuracy).

The short plan for every product: [roadmap](https://anyway.audio/roadmap/).
