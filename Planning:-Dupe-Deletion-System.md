###Dupe deletion system. (can be used optionally)

  * Search duplicate files across all snapshots via fdupes for each Backup source.
      * Only absolute identical files with same permissions, timestamps, etc. are dupes.
  * Delete all duplicates and replace them with hardlinks. Kepp just one file for each dupe-group.
  * Add config option to let user set a custom interval for dupe removal.
  * Add an config option to define a minimum file size, only files that are bigger than set value are included in dupe removal. (Dupe removal does not make sense for little files. I think.)
  * Add an config option to define which type of snapshots are to be included in dupe removal. (Dupe removal makes most sense to be used for snapshots that last long.)