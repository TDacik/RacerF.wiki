## Deadlock GUI

Results of lockset analysis can be visualised using Frama-C's GUI application. Note that this feature is experimental and therefore not so user-friendly as it could be. It can be run by:

``frama-c-gui -deadlock ...``

Once analysis is computed, locksets for a selected statement are displayed in the lower panel under tab *Deadlock*: 

![](https://github.com/TDacik/Deadlock/blob/master/doc/img/dl_gui1.png)

In the same way, computed function summaries can be displayed when selecting function's header in the source code:


![](https://github.com/TDacik/Deadlock/blob/master/doc/img/dl_gui2.png)

Graphs and contexts that are too large to fit a line can be opened in a new window:


![](https://github.com/TDacik/Deadlock/blob/master/doc/img/dl_gui5.png)


