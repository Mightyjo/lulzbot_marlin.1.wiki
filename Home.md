# Goal
Fix up the history of lulzbot/master so it can track changes to the Marlin upstream more easily from now on.
Most of the bugfixes to Marlin v1.1.8 were merged into lulzbot/master as a single commit, 4ed5d705fb49.
The goal of this repo is to rebase lulzbot/master onto marlin/1.1.x so that the history represented by that one commit is replayed instead of squashed and future merges will have a more recent merge-base that the v1.1.8 tag.

# Tracking Branches
### Lulzbot 
Tracks branch master from https://code.alephobjects.com/diffusion/MARLIN/marlin.git
### Marlin_1.1.x 
Tracks branch 1.1.x from  https://github.com/MarlinFirmware/Marlin.git
