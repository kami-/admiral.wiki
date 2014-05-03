Admiral uses the [ArmA RPT file](https://community.bistudio.com/wiki/Crash_Files) for logging. Currently Admiral only logs configuration errors when debugging is enabled. (Logging will be extended with more features in the near future.)

### Message format
All of Admirals log messages use a predefined format like this:

`[ADMIRAL] <time> [<level>] <message>`

where 
* `<time>` is the [time](https://community.bistudio.com/wiki/time) elapsed since mission started in seconds
* `<level>` is the logging level, which is not used for now. Values can be `ERROR`, `WARN`, `INFO` and `DEBUG`
* `<message>` is the actual log message