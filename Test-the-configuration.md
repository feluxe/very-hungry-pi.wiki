
If you are not already familiar with rsync, this is a little advice on how to configure a first test-run.

If you run vhpi for the first time you should use the rsync `--dry-run` flag.  That way the backup is just simulated:

```
-n, --dry-run               perform a trial run with no changes made
```

So a good command to test the config would be `-avn --delete`
`-a` = archive mode. This is the standard backup mode for rsync. 
`-v` = verbose mode. This option increases the amount of information you are given during rsync execution.
`-n` = dry-run. See above.
`--delete` = This option deletes all files that are found in the backup but not in the source. This is very important. If you don't add it your snapshots will be flooeded with deprecated files.
 
More on rsync options can be found here: http://linux.die.net/man/1/rsync
 
Now you should be ready to test-run vhpi manually like that:
 ```
 $ cd /opt/very_hungry_pi/
 $ python3 -m vhpi.main
 ```
 If you get an error use the given information to adjust the config/setup.
 You can find the results of each execution in the log files as well (.very_hungry_pi/debug.log and .very_hungry_pi/info.log)
 If the configuration works like expected you should create a cronjob to make your Pi run vhpi automatically. (see the next step.)
 
