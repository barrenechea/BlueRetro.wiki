BlueRetro provide a way to emulate memory card through a generic interface internaly.
This means all console share the same 128KB of flash memory and that the adapter itself
do not provide any facility to format specific format.

The memory card format need to be done either through the web interface or via the target
system.

** FOR UNIVERSAL BLUERETRO USER **
Since all systems share the same memory on the adapter for memory card emulation, if you format this area for system X,
and then use your BlueRetro on system Y and format the memory card again, you have lost your data for system X.
Backup the data with this interface before switching systems.

## Controller pak manager

BlueRetro do not initialise controller pak by itself. You need to first format them using this
interface or by using a game that support doing so.
Since the BlueRetro memory card module support up to 128KB it's possible to emulated a total
of 4 controller pak banks simultaneously.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/web/dark/n64_ctrlpak.png"><img alt="N64 controller pak manager" src="img/web/light/n64_ctrlpak.png" width="1064"></picture>

Select one of the 4 controller pak bank via the dropbox. By default Bank 1 is selected.

* **Read**: This let you download a dump of the currently selected controller pak bank.
* **Format**: This let you initialize the currently selected controller pak bank.
* **Write**: This will write the selected MPK file into the currently selected controller pak bank.

To manage the notes contained inside the MPK file I suggest using bryc's [mempak tool](https://bryc.github.io/mempak/).
