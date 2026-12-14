> [!CAUTION] 
> I have only tested any modifications in this repo on a ribbon cable model Neptune 4 Pro and cannot say for sure if they apply to other printer models.
> Even on that specific model I cannot make any guarantees.  Use at your own discretion, your mileage may vary.

# General  

1. Connect to printer over ssh/sftp to back up existing files in case of errors
    - I suggest using [WinSCP](https://winscp.net/eng/download.php) or [FileZilla](https://filezilla-project.org/download.php?show_all=1) (note that using the downloads page linked avoids "sponsored" installer linked to from home page)
    - Hostname: {{your printer IP Address}}
    - Port: 22
    - Username: mks
    - Password (if default): makerbase
2. Back up the files you plan to replace somewhere on your pc hard drive to return to the printer in the event something goes wrong
    - Alternatively, I will keep the unmodified versions of the files in the /\_orig directory of this repo for backup
3. Clone the repo or download/copy the desired files
    - the directory structure of this repo will mirror that of the klipper folder on the printer
    - if cloning, ensure that your local git settings for this repo have `autocrlf = input`, meaning the files should be checked out with unix style line endings
    - if downloading/copying, make sure that your text editor saves the files with Unix style line endings
    - to make sure the files have Unix line endings prior to uploading to the printer, use [notepad++](https://notepad-plus-plus.org/) or similar to check:
        - in the bottom right hand corner ![Line ending location npp](/_docs/imgs/Pasted%20image%2020261213165419.png)            
        - if it does not show "Unix (LF)" navigate to the top menu > Edit > EOL Conversion and select "Unix (LF)", then save the file.
4. Replace the files backed up earlier with the files from this repo at the same location (ex. /klippy/extras/probe.py)
5. Restart the klipper service via ssh with the command
```bash
	sudo service klipper restart
```
- alternatively, restart the printer host from fluidd

# Probe
`./klippy/extras/probe.py`

The edits made to the probe module primarily just re-enable the use of `probe_calibrate` and the `[probe] z_offset` setting.

For convenience and sanity checks, I also added a command, `PROBE_INFO` which will print out some current info about the probe including the `z_offset` currently in use and the `version` of the modified module.  This command also optionally accepts a list of keys, in the event you only want to see a subset of the information.
```
PROBE_INFO
```
```
PROBE_INFO KEYS=z_offset,version
```

The same data printed by this function can be accessed in a macro via `printer.probe` or, for instance, `printer.probe.z_offset`

> [!CAUTION]
> When using the modified module and `probe_calibrate`, I reccomend setting the "touchscreen z offset" to zero.
> Using a saved "touchscreen z offset", which automatically sets the gcode z offset, along with a `[probe] z_offset` might lead to a compounding z offset effect which might cause the nozzle to damage the bed.