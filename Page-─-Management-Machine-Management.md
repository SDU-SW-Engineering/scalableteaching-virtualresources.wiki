This page shows the machines that you are managing.
It has most of the same functionalities as the "My Machines" page, but in addition, it has the options to reset(delete and recreate) and delete machines.
[[images/Management-Machines-page.png]]

Instead of the explicit selector for ordering column and direction, a set of buttons are presented. The ordering can still be done with the arrows on the column headers.\
The buttons allow for mass actions performed on virtual machines.\
To use the buttons, machines first have to be selected. Selection is done by clicking on one of the rows in the table.
To select a span of machines, the first machine is selected, then the shift key is held down, while the machine at the other end of the span is selected. This will select all machines between the two, including the two.\
To select multiple machines that are not in a span, the ctrl key can be held down while each individual machine is clicked.\
To deselect specific machines, the ctrl key can be held while clicking on the machines that are to be deselected.\
To deselect all machines, the "Deselect Selected Machines" button can be used.

[[images/Management-Machines-buttons-mass.png]]

The buttons for mass action include the following:
* **Reboot Selected Machines** - This button will instantly power off all the selected machines and power them on again.
* **Deselect Selected Machines** - This button will deselect all selected machines.
* **Delete Selected Machines** - This button will schedule the selected machines for deletion. A week after the button has been pressed the machines will be irreversibly deleted. To undo a deletion before the deadline, please contact an administrator of virtual resources.
* **Reset Selected Machines** - This button will instantly delete the machines and then re-create them. This can be used when a machine is broken beyond repair, like if ssh breaks.




