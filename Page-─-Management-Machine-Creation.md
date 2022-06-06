<h1>The page itself</h1>
The "Machine Creation" page is used by educators to create machines for the courses that they are assigned to.

<h1>Course Selection</h1>

[[images/Management-Creation-class-selector.png]]

The first option presented is the class selection. To proceed the educator has to select one of the classes that they are assigned. If they have not been assigned to any class, then please contact the virtual resources administrator with the following information:

* Full name of the course e.g. "Software Technology for Internet of Things"
* The internal course code e.g. "SM2-IOT"
* The course id e.g. "T520035101"
* The SDU username of the person who will be administering the course and virtual machines. An example could be "asjo" or "frhou18".

<h1>Replication Directive Selection</h1>

[[images/Management-Creation-replication-selector.png]]

The next option is the replication directive. This describes how machines are allocated, and in with the "Per Group" and "Per User" options it is a part of describing the number of machines created.

* **Single Machine** - Describes the creation of a single machine. This means that only one machine will be created in total.
* **Per Group** - Describes the creation of a single machine per group. This means that there will be as many machines as selected groups.
* **Per User** - Describes the creation of a single machine per user. This means that there will be as many machines as input users.

<h1>Machine specifications</h1>

By default, all virtual machines come allocated with 16 GB. This cannot be reconfigured at the moment but is under development. To increase the size of a virtual machine contact an administrator of virtual resources.

<h3>Valid machine names</h3>
A valid name for a virtual machine must start with a letter and can contain numbers, letters and dashes. It must end with a letter or a number, and it must be no longer than 32 characters.

<h3>Valid Usernames</h3>

Usernames are the part before the @ in the SDU emails.\
An example could be with the email "abcde99@student.sdu.dk" where the username would be "abcde99".\
Another example could be with the email "abc@mmmi.sdu.dk" where the username would be "abc".

<details><summary><h2>Single Machine</h2></summary>

[[images/Management-Creation-single-machine.png]]

The single machine creation page contains the following options:

* **Name** - This option at the top is where the name for the virtual machine will be entered. To be compliant, the name has to be a [valid name](Page-─-Management-Machine-Creation#a-valid-machine-name) for a URL.
* **Usernames** - By entering usernames here, the persons are given access to the machine, and users on the machine will be created for them. By default, only the educator creating the machine has access. Usernames are entered as a list in the text field or uploaded as a text file. They can be separated with commas, spaces or newlines in the text field, as well as the file upload.
* **Linux Groups** - These are the groups that the users with access will be added to. An example of relevant groups could be the "docker" group, which allows docker access without sudo being required.
* **PPA** - This is where you would enter the PPAs that should be installed on the machine
* **APT** - This is where you denote the packages that should be installed.
* **Ports** - This is where ports that should be forwarded from the users machine to the virtual machine are denoted. Note that this does not open any ports in the firewall, it only adds a line to the users ssh config that specifies that the port should be tunneled through the ssh connection.
* **Memory Amount** - This denotes the amount of RAM allocated to the machine. This should not be changed unless absolutely needed, as RAM is a very scarce resource.
* **VCPU** - This denotes the number of CPU cores allocated to the machine. This should not be changed unless absolutely needed, as CPU cores cannot be over-provisioned, and are therefore in very short supply.

To proceed to the next page, the machine name, and list of users have to be filled in.

</details>

<details><summary><h2>Per Group Machines</h2></summary>

[[images/Management-Creation-group-machine.png]]

The single machine creation page contains the following options:

* **Name** - This option at the top is where the name for the virtual machine will be entered. To be compliant, the name has to be a [valid name](Page-─-Management-Machine-Creation#a-valid-machine-name) for a URL. The name has a selection of possibilities for per-group naming of the machines.

[[images/Management-Creation-group-machine-name-rules.png]]

* **Groups** - Using the "Per Group" method requires that groups have been predefined on the "[Groups](Page-─-Management-Groups)" page. When a group is selected, a machine is created for that group and all users in the group will get access to as well as their own user on the machine. The educator also has access to the machines created.
* **Linux Groups** - These are the groups that the users with access will be added to. An example of relevant groups could be the "docker" group, which allows docker access without sudo being required.
* **PPA** - This is where you would enter the PPAs that should be installed on the machines.
* **APT** - This is where you denote the packages that should be installed.
* **Ports** - This is where ports that should be forwarded from the users machine to the virtual machine are denoted. Note that this does not open any ports in the firewall, it only adds a line to the users ssh config that specifies that the port should be tunneled through the ssh connection.
* **Memory Amount** - This denotes the amount of RAM allocated to the machine. This should not be changed unless absolutely needed, as RAM is a very scarce resource.
* **VCPU** - This denotes the number of CPU cores allocated to the machine. This should not be changed unless absolutely needed, as CPU cores cannot be over-provisioned, and are therefore in very short supply.
To proceed to the next page, the machine name, and list of users have to be filled in.
</details>


<details><summary><h2>Per User Machine</h2></summary>

[[images/Management-Creation-user-machine.png]]

The single machine creation page contains the following options:

* **Name** - This option at the top is where the name for the virtual machine will be entered. To be compliant, the name has to be a [valid name](Page-─-Management-Machine-Creation#a-valid-machine-name) for a URL. The name has a selection of possibilities for the per-user naming of the machines.

[[images/Management-Creation-user-machine-name-rules.png]]

* **Usernames** - By entering usernames here, the persons are given access to a machine each, and a user will be created for them on their each own allocated machine. By default, only the educator creating the machine has access. Usernames are entered as a list in the text field or uploaded as a text file. They can be separated with commas, spaces or newlines in the text field, as well as the file upload.
* **Linux Groups** - These are the groups that the users with access will be added to. An example of relevant groups could be the "docker" group, which allows docker access without sudo being required.
* **PPA** - This is where you would enter the PPAs that should be installed on the machine
* **APT** - This is where you denote the packages that should be installed.
* **Ports** - This is where ports that should be forwarded from the users machine to the virtual machine are denoted. Note that this does not open any ports in the firewall, it only adds a line to the users ssh config that specifies that the port should be tunnelled through the ssh connection.
* **Memory Amount** - This denotes the amount of RAM allocated to the machine. This should not be changed unless absolutely needed, as RAM is a very scarce resource.
* **VCPU** - This denotes the number of CPU cores allocated to the machine. This should not be changed unless absolutely needed, as CPU cores cannot be over-provisioned, and are therefore in very short supply.

To proceed to the next page, the machine name, and list of users have to be filled in.

</details>



<h1>The confirmation page</h1>

[[images/Management-Creation-confirm.png]]

This page shows the machines that are about to be created. Should you be satisfied with the machines the "Create Machines" button can be pressed, setting the creation into motion. The machines will then start to be created and booted over a period of time.

