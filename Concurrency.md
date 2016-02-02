# Improving Concurrency

We currently parallelize removals, it would be nice to do the same for backups, liveness checking, etc.

The current order of things happening is found in https://github.com/ewxrjk/rsbackup/blob/master/src/MakeBackup.cc.

Backups first:

1. Once per host, do a liveness check for the host.
2. Once per volume, test whether the volume is mounted.
3. Once per volume, test whether the volume's flag file is present.
3. Identify devices.  This involves two steps...
4. Once globally, run `pre-access-hook`.
5. Once globally, check all store paths for valid devices.
6. Once per (volume, device), run `pre-backup-hook`.
7. Once per (volume, device), make a backup.
8. Once per (volume, device), store an 'underway' backup result.
9. Once per (volume, device), run `post-backup-hook`.
10. Once per (volume, device), store the backup result.

Pruning:

11. Identify prunable backups and update database.
12. Identify devices.  See 3-5 above.
13. Remove prunable backups.
14. Update database
15. Expire pruning logs

Finally:

16. Once globally, run `post-access-hook`.

The step 8/10 behaviour is a bit odd.  A backup can success but end up recorded as 'underway' only because `post-backup-hook fails`, or not be recorded at all despite the possibility of an 'underway' state.  This seems like a bug, leading to incomplete backups not reliably being pruned.

Work to do:
* Expand retiry/pruning details
* Define the ordering requirements between the individual actions.
* Expand `ActionList` to support the ordering requirements.
* ...
* Profit!

# Possibly-Relevant Issues

* https://github.com/ewxrjk/rsbackup/issues/17 - actually just about the way hooks are run
* https://github.com/ewxrjk/rsbackup/issues/26 - availability checking
* https://github.com/ewxrjk/rsbackup/issues/16 - also about hooks