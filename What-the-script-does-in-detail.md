TODO: This changed a little and needs an update.

Each time vhpi.py is executed by the cronjob, this is what happens:

* First vhpi makes sure there is no older instance of vhpi running. This is the case when an older backup takes longer than the cronjob interval. (['fcntl.flock'](https://docs.python.org/3.4/library/fcntl.html#fcntl.flock) is used to block the script)
* For each backup source that is defined in the config file vhpi uses the following routine:
    * It checks if any snapshot (e.g. hourly, daily, weekly, ..) is due. It uses a hidden time-stamp file for that, which is located in the dest dir. 
    * If there are due jobs vhpi sends a ping to checks if the source machine online and available.
    * It checks if the source directory is readable by reading the 'validation file' which must be located in the backup source dir. 
    * It checks if the destination directory is valid using 'os.path.exists'.
    * It runs the incremental backup using rsync with the options that are defined in the config file. The destination of the rsync backup is the 'backup.latest' dir.
    * It deletes old/deprecated snapshots. (every snapshot dir that has a number on it which is greater than the amount you want to keep is deleted.)
    * It shifts the snapshots by renaming their directories (hourly.0 -> hourly.1, hourly.1 -> hourly.2, monthly.0 -> monthly.1, etc..)
    * It creates 'hard links' from 'backup.latest' to each new snapshot dir.
    * It updates the timestamp for each successful snapshot
    * Done.

