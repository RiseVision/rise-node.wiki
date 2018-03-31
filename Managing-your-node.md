Managing your node is an important task. The new TypeScript core comes with some facilities that will help you perform normal operations such as starting,stopping,backupping and more.

## Manager.sh

To access manager.sh script you just need to enter the `rise` folder. When calling the manager without parameters an help screen will be shown.

### Checking status
This command will help you understand the current node situation.

```
./manager.sh status
```

It will spit out basic informations such as PID (Process ID) and other things.


### Stopping node or dependency
Some times you'd like to stop the node or a dependency. The manager can help you with that and will automatically stop the desired entity.

```
./manager.sh stop node
```
In this example the manager will stop the node (if not running).

If you need to stop everything just pass `all` instead of `node`

### Starting

The start command is following the same syntax of the stop command described above. 

Example:
```
./manager.sh start node
```

### Reload
In such cases you'll need to reload an entity. This command is basically a wrapper for `stop` + `start` and it follows the same syntax of those commands

### Backup
This command will perform a DataBase backup handling all the operations involved to safely produce a backup.

Example:

```
./manager.sh backup
```

It accepts no arguments.

### Restore Backup
When you need to restore a backup (or a verified snapshot) you can use this command by providing the file containing the backup.

Example:
```
./manager.sh restoreBackup ./backup.tgz
```

**Important** If the backup is not within the `rise` folder please provide **full absolute path**

If you already have a backup performed with the backup command, `restoreBackup` will use the latest backup in case you don't provide any file argument.



