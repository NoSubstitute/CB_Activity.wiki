## When you have many devices, you will eventually run into timeouts.
The script simply can't run through all devices before it times out. It's simple, really. Every time you introduce a column, you also introduce another 32000 (or how many devices you have) cells of data.

## Current version

Here's what I currently use to fill [this **CB_Activity-Link-GAM** Sheets template](https://docs.google.com/spreadsheets/d/1CuSD7SqCKLu4ximb3NGnnvdCsGQtCkjTGK6Nx_ygPVk/copy). This time excluding _deprovisioned_ devices.

It will upload fresh data to the **DevicesGAM** sheet, and then in the **AdjustData** sheet I manipulate that data to look like I want it, while minimising the amount of data that ends up the **Devices** sheet which will speed up the query from [CB_LookUp](https://github.com/NoSubstitute/CB_LookUp).

`time gam config csv_output_row_drop_filter "'^status$:regex:deprovisioned'" redirect csv - multiprocess todrive tdfileid FileIDOfTheCB_ActivityGAMSheet tdtitle "CB_Activity-Link-GAM" tdsheet DevicesGAM tdupdatesheet true redirect stdout ./logfile.log redirect stderr stdout print cros fields ou,serialNumber,lastSync,status,recentusers,activeTimeRanges listlimit 1`

If you want, you can also limit the amount of columns printed to the Sheet in the first place. That will of course require changing the AdjustData sheet.

This command will only print these seven columns:
`orgUnitPath,serialNumber,lastSync,status,activeTimeRanges.date,activeTimeRanges.duration,recentUsers.email`

`time gam config csv_output_header_filter orgUnitPath,serialNumber,lastSync,status,activeTimeRanges.date,activeTimeRanges.duration,recentUsers.email csv_output_row_drop_filter "'^status$:regex:deprovisioned'" redirect csv - multiprocess todrive tdfileid FileIDOfTheCB_ActivityGAMSheet tdtitle "CB_Activity-Link-GAM" tdsheet DevicesGAM tdupdatesheet true redirect stdout ./logfile.log redirect stderr stdout print cros fields ou,serialNumber,lastSync,status,activeTimeRanges,recentusers listlimit 1`

Then you just schedule that to run as often as you like. No script time limits and rarely any crashes.

## Older description of the process
### However, there is a completely separate solution.
I use this for other purposes. Of course I mean using GAMADV-XTD3. :-)

Here's how you can upload fresh device data into the same sheet again and again.

The gam command below will upload devices to the sheet called **Devices**, filter only those that are _active_ and are tagged as _Chromebox_ models.

`gam config csv_output_row_filter "'^model$:regex:Chromebox','^status$:regex:active'" redirect csv - multiprocess todrive tdfileid FileIDOfTheCB_ActivitySheet tdtitle "CB_Activity" tdsheet Devices tdupdatesheet true print cros fields serialNumber,ou,lastSync,model,recentusers,status listlimit 1`

Do note that the headers of the columns are different, and also in another order in my GAM example. You can adjust the order, but you can't decide the headers, as they are pulled straight from the API. You may have to adjust column references in [CB_LookUp](https://github.com/NoSubstitute/CB_LookUp) to match these new columns.

These are just my filters, no need to have them, but _Deprovisioned_ devices, for example, aren't that relevant for [CB_LookUp](https://github.com/NoSubstitute/CB_LookUp).

If you only want to skip deprovisioned devices you could instead use a _drop filter_ only.

`config csv_output_row_drop_filter "'^status$:regex:deprovisioned'"`

