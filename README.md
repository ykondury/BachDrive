# BachDrive

**Keep the archive on HDD. Cache the parts you use on SSD.**

BachDrive is an early-stage Windows storage project for people with a large HDD and limited SSD space. The goal is to make games and large project libraries feel closer to an SSD install without having to move the whole library. That is the goal, not a performance claim.

[Try the interactive browser demo](https://bachdrive.tech/) · [Pitch deck (PDF)](https://bachdrive.tech/BachDrive-Pitch-Submission.pdf)

## What you can try today

Open the demo at bachdrive.tech, run the example workload, then change the parameters and run it again. It shows how cache policy affects a sequence of reads. It does not touch your disks, benchmark your PC or run the Windows app.

A separate read-only Windows prototype has been demonstrated internally. No public Windows installer is available. This repository is the public project page; it does not contain the Windows engine or unpublished R&D.

## Why cache part of a file?

Some applications revisit small ranges inside files that are too large to move onto a small SSD. BachDrive explores using that limited space for frequently needed ranges, with the original files remaining on the HDD. When the entire workload fits on the SSD, copying it there is the simpler baseline and may be better.

## What we are validating

- **Games:** time until playable, long frame gaps while traversing, and visible asset loading. Frame rate during a loading screen is not gameplay evidence.
- **Large project libraries:** time until the project opens and work can resume after reopening it.
- **Fair comparison:** same workload against HDD alone, direct SSD and the best practical same-capacity manual staging, with first and repeat runs separated.
- **Safety before distribution:** data integrity, bounded cache size, installation, uninstall and recovery.

## Founder

Built by [Hoang Bach Tran](https://github.com/ykondury), an engineering physics undergraduate in Hanoi, Vietnam. For questions about the project or a prospective pilot, use [GitHub Issues](https://github.com/ykondury/BachDrive/issues). Please do not post private files, credentials, or system logs.
