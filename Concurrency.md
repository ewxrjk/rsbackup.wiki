# Improving Concurrency

We currently parallelize removals, it would be nice to do the same for backups, liveness checking, etc.

The current order of things happening is found in https://github.com/ewxrjk/rsbackup/blob/master/src/MakeBackup.cc.

Backups first:

1. live-HOST: Once per host, do a liveness check for the host.
2. mounted-VOLUME: Once per volume, test whether the volume is mounted.
3. flag-VOLUME: Once per volume, test whether the volume's flag file is present.
3. Identify devices.  This involves two steps...
4. pre-access-hook: Once globally, run `pre-access-hook`.
5. check-stores: Once globally, check all store paths for valid devices.
6. pre-backup-hook-HOST-VOLUME-DEVICE: Once per (volume, device), run `pre-backup-hook`.
7. backup-HOST-VOLUME-DEVICE: Once per (volume, device), make a backup.
8. underway-HOST-VOLUME-DEVICE: Once per (volume, device), store an 'underway' backup result.
9. post-backup-hook-HOST-VOLUME-DEVICE: Once per (volume, device), run `post-backup-hook`.
10. record-backup-HOST-VOLUME-DEVICE: Once per (volume, device), store the backup result.

Pruning:

11. find-prunable: Identify prunable backups and update database.
12. Identify devices.  See 3-5 above.
13. remove-prunable: Remove prunable backups.
14. log-prunable: Update database
15. expire-prune-logs: Expire pruning logs

Finally:

16. post-access-hook: Once globally, run `post-access-hook`.

The step 8/10 behaviour is a bit odd.  A backup can succeed but end up recorded as 'underway' only because `post-backup-hook fails`, or not be recorded at all despite the possibility of an 'underway' state.  This seems like a bug, leading to incomplete backups not reliably being pruned.

Work to do:
* <s>Expand retiry/pruning details</s>
* Define the ordering requirements between the individual actions.
* Expand `ActionList` to support the ordering requirements.
* ...
* Profit!

# Possibly-Relevant Issues

* https://github.com/ewxrjk/rsbackup/issues/17 - actually just about the way hooks are run
* https://github.com/ewxrjk/rsbackup/issues/26 - availability checking
* https://github.com/ewxrjk/rsbackup/issues/16 - also about hooks