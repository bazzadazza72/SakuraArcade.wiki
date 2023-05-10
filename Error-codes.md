When SakuraArcade encounters an error, it will display a code on the screen. This page outlines what the errors are and how to fix them.

### Error 001 - An unexpected error has occurred. Your machine will restart.
This means an unexpected bug in SakuraArcade's code has occurred. If the problem persists, open an [issue](https://github.com/bazzadazza72/SakuraArcade/issues/new/choose), including the full log file, which can be found at `C:\SakuraArcade\logs\systemlog.log` on Windows or `/var/log/sakuraarcade/systemlog.log` on Linux. See [Retrieving log files](https://github.com/bazzadazza72/SakuraArcade/wiki/Recovering-SakuraArcade#retrieving-log-files) if you're stumped.

### Error 100 - Core system files are corrupt.
This means that some or all of SakuraArcade's core files are corrupted or missing. This error will appear before the boot manager when your machine is starting up. If this issue persists, you will need to recover your machine by following [these instructions](https://github.com/bazzadazza72/SakuraArcade/wiki/Recovering-SakuraArcade#reinstalling-core-files).

### Error 101 - The configuration file could not be opened.
This means the SakuraArcade configuration file is corrupted or missing. You will need to recover your machine by following [these instructions](https://github.com/bazzadazza72/SakuraArcade/wiki/Recovery#regenerating-the-configuration-file).

### Error 102 - One or more devices could not be opened.
This means one or more of the devices that were installed in the system when you installed and configured SakuraArcade either cannot be found or can't be used.
When this error occurs, close the window and click Diagnostics. Click Partial diagnostic test, making sure **Restart machine after completion** is ticked.

### Error 200 - This installation of SakuraArcade is invalid. Please restart your machine.
This means the activation key you entered when you installed SakuraArcade has been deactivated or is invalid. Send an email over to [placeholderemail@thesakuraproject.xyz](mailto:placeholderemail@thesakuraproject.xyz) and we'll check your activation status.

### Error 201 - The operator key is not plugged in. Service Mode can't be opened.
This means the operator key you set up during installation is not plugged in or is invalid. The operator key needs to be plugged in for Service Mode to open.
When SakuraArcade opens and the key is not plugged in, the autostart application will launch.
If plugging the key into a different computer doesn't work, you will need to recreate it. Follow [these instructions](https://github.com/bazzadazza72/SakuraArcade/wiki/Recovering-SakuraArcade#recreating-the-operator-key).

### Error 202 - The ROMs folder cannot be found.
This means the ROM folder you configured when you set up SakuraArcade was deleted or can't be accessed. Make sure the folder has the required permissions for it to be read from and written to.