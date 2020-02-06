## Intro

Wyng is a backup utility designed to take advantage of snapshot-capable storage systems like thin-provisioned LVM (or simply "thin LVM") to make incremental backups fast. This type of storage holds information about the time and locations where volumes were changed, which enables programs like Wyng to forgo the extensive pre-backup scanning of data that "advanced" backup tools like rsync, borg and duplicity do for each backup in order to find changes. When you have source data that weighs in at tens of gigabytes or even terabytes, the difference in delays and resource usage from (not) scanning whole volumes can make or break your ability perform backups.

Wyng also takes a cue from OS X Time Machine, permitting quick recovery of disk space from old backups so that you can keep adding new backups on a frequent basis. The only catch for gaining this speed and convenience is that the backup destination resides on a Unix-like filesystem, which today is very common.

## Prerequisites

The local system (the source to be backed-up) currently must be running Linux with at least Python 3.5 and thin-provisioning-tools installed. A thin LVM [storage pool](https://www.tecmint.com/setup-thin-provisioning-volumes-in-lvm/) should also be setup to hold your local volumes; on a Qubes OS system this was probably done already when the OS was installed.

## Getting Wyng

Wyng is currently available from [github](https://github.com/tasket/wyng-backup), just use the _Clone or Download_ button. The program itself is simply the 'wyng' file, which requires at least Python version 3.5 to run; this can be placed wherever you choose, such as '/usr/local/bin'. The LVM _thin-provisioning-tools_ package is also required to make backups.

```
$ unzip wyng-backup-master.zip
$ sudo cp wyng-backup-master/wyng /usr/local/bin
$ sudo chmod +x /usr/local/bin/wyng
```

## Initialize an archive
To configure an archive to store our data, use `wyng arch-init` command like so:
```
$ sudo wyng --local=myvg/mypool --dest=internal:/mnt/backups arch-init
```
The above command will point Wyng to our local LVM storage pool at "myvg/mypool". On a Qubes system this setting would be "qubes_dom0/pool00". We're also pointing to an "internal:" destination which in this case is simply a filesystem mounted at "/mnt/backups".

## Create an initial backup
To start backing up volumes we can now simply `add` the volume name to the configuration and tell Wyng to `send`...
```
$ sudo wyng add vm-work-private
Volume vm-work-private added to archive config.

$ sudo wyng add documents
Volume documents added to archive config.

$ sudo wyng send
Preparing snapshots...
  Initial snapshot created for vm-work-private
  Initial snapshot created for documents

Sending backup session 20200204-161849 to /mnt/backup

Volume : vm-work-private
  100%   1141.0MB 

Volume : documents
  100%   32070.5MB 
```
Since these are initial (full) backups, they will take about as long and use about as much disk space as with other backup tools. However, any time we perform a `send` in the future, Wyng will automatically go into its fast incremental mode. We can keep adding more volumes as we wish and Wyng will automatically know to do a full backup on their first session. Also notice the "backup session" is identified as the current local date-time starting with the year and ending with seconds.

Subsequent backups will always be incremental should run quite fast. We need only tell Wyng to `send`...
```
$ time sudo wyng send
Preparing snapshots...
Acquiring deltas.

Sending backup session 20200205-110000 to /mnt/backup

Volume : vm-work-private
  100%   31.1MB 

Volume : documents
  No changes. 

real    0m18.953s                                                                                                                        
user    0m3.128s                                                                                                                         
sys     0m2.837s                                                                                                                         
```
This time around Wyng is performing incremental backups, so it says "Acquiring deltas" which is the change information that makes it so fast. Note that the volume 'vm-work-private' had 31.1MB of changes while 'documents' had none. And this time, instead of taking many minutes like the initial backup session, both volumes were completed in less than half a minute as the `time` command reveals.

## Restore
Restoring volumes is easy with the `receive` command, we just tell Wyng where to save the restored data and which volume we want:
```
$ sudo wyng --save-to=/dev/myvg/documents receive documents
```

If we are recovering a crashed system and have no locally saved Wyng configuration, we can explicitly tell Wyng where the archive is located and it will automatically read the configuration from there:
```
$ sudo wyng --from=internal:/mnt/backups --save-to=/dev/myvg/documents receive documents
```
Note that `--save-to` can also point to a regular file to create a disk image.

Finally, we can tell Wyng to receive an older version of the volume, if that's what we need:
```
$ sudo wyng list documents
Sessions for volume documents :
  20200204-161849  20200205-133214  20200205-233038  20200206-120001

$ sudo wyng --session=20200205-133214 --save-to=/dev/myvg/documents receive documents
```

## Maintenance

Space can be freed from an archive by removing older backup sessions with the `prune` command. A session or range of session times must be specified with `--session`. For example, the following will remove one session from the volume 'documents':
```
$ sudo wyng --session=20200204-161849 prune documents
```
A range of date-times can also be used; just add a second date-time to `--session` separated by a comma. The `--all-before` option is an even more convenient alternative:
```
$ sudo wyng --all-before --session=20200205-230000 prune
```
Here, all backup sessions created before 11PM on Feb. 5 are removed. Also note the volume name can be omitted; as with the `send` command, omitting the volume will apply the operation to all volumes in the archive.

Another of Wyng's features is a snapshot-rotation method that saves space on the source system and helps address a common problem with snapshots: As they age waiting for the next backup to occur, snapshots consume more and more space in the overall storage pool. Simply schedule `wyng monitor` to run periodically and the old snapshots' metadata will be condensed and their data blocks freed by replacing them with fresh snapshots.