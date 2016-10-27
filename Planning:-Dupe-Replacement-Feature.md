#Dupe Replacement Feature

Vhpi already creates snapshots using hard-links, but vhpi doesn't know when files are moved around within a source directory. Moved files are being backuped into a new snapshot as if they were new files.
The dupe replacement feature let's vhpi search for duplicate files among snapshots for each backup source and replaces them with hard-links, to keep the backup as slim as possible. I don't know yet if the Pi can handle the amount of overhead. I think it would make most sense to add config options that allow to limit the amount of comparison work to find dupes. E.g. filter out all files that are less than 10MB, then search dupes. Or do only search dupes among snapshots that last a while, like 'monthly' and 'yearly' snapshots.

This will be an optional feature which the user can decide to use.


  * Search duplicate files across all snapshots via fdupes for each Backup source.
      * Only absolute identical files with same permissions, timestamps, etc. are dupes.
  * Delete all duplicates and replace them with hardlinks. Kepp just one file for each dupe-group.
  * Add config option to let user set a custom interval for dupe removal.
  * Add an config option to define a minimum file size, only files that are bigger than set value are included in dupe removal. (Dupe removal does not make sense for little files. I think.)
  * Add an config option to define which type of snapshots are to be included in dupe removal. (Dupe removal makes most sense to be used for snapshots that last long.)