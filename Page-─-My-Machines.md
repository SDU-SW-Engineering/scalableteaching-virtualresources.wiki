# The page itself
This page shows the machines that you have access to.\
[[Documentation/Wiki-Images/MyMachines-full_page_two_machines.png]]

# Filtering and searching 
At the top of the page, you have options to search and filter the machines available to you.\
[[Documentation/Wiki-Images/MyMachines-top_of_page_two_machines.png]]
Here you can select the column on which the list of machines is sorted, as well as the direction.\
You can also search in the different columns by entering a search value into the filter field.\
By selecting one of the "filter on" checkboxes, you can limit what columns are searched.\
Finally, there is the "Reload table" button, which as is named, reloads the table, which can be useful if machines are rebooted or recently added.

# The machines
Each row in the table represents a single machine. First is the name, followed by the class associated with the machine, and finally the state of the machine.\
<Insert Image showing the two machines and the header>
[[Documentation/Wiki-Images/MyMachines-two-machines-with-header.png]]

The row also contains two buttons. The first button reboots the machine(as in turning it off and on again) and the other button shows some information about the machine.\
## Machine details
When clicking the "Show Details" button the following is presented.\
<Insert image with details of machine>[[Documentation/Wiki-Images/MyMachines-machine-details.png]]
Among the information, only the available ports, and the IP address are of interest, as most of the other information is already available.\
The ports field lists ports that are forwarded from the local machine to the virtual machine when a connection is made using the config provided.\

## Connection config
With the machines available to you comes a connection config.
To download the configuration click your name in the top right corner of the screen and select "Download Connection Data" from the dropdown.
<Insert image of download connection data dropdown>
[[Documentation/Wiki-Images/MyMachines-connection-data-dropdown.png]]
When the button has been clicked a zip file will be downloaded.\
Within the zip file, three things can be found. 
* The first is the config, which is an ssh config that has been generated for you with certain settings in mind.\
* Secondly is the ssh private key which has been generated to allow connection to the virtual machine.\
* Thirdly is the ssh public key which can be used if you want to use the key-pair for other things.\

To "install" the configuration, you need to take the contents of the zip file, and put it into the folder called ".ssh".\
The .ssh folder can be found in the following locations for different systems.
* Linux: "/home/<your username>/.ssh"
* Windows: "C:\User\<first 5 char of your windows user>\.ssh"
* Mac: "/Users/<your username>/.ssh"
If the config file already exists you can paste the contents of the provided config file at the bottom of the existing config file.

## Ssh config.
The config file is structured by hosts denoted by the keyword "Host". The name that comes after said keyword is the name that should be used when connecting to the virtual machine.\
The config contains all the settings needed to allow easy access to the virtual machine, as well as the quality of life feature of having pre-configured local port forwards.\
<Inser Image of config>

[[Documentation/Wiki-Images/MyMachines-Image-Of-Config.png]]


### Local port forwarding
A local port forward, in this case, means that the port specified leads from the port locally to the port on the virtual machine. This is the only way to access ports on the virtual machines, given that they are behind a restrictive firewall.\
To add another port for forwarding, or in the case where no ports have been forwarded the following syntax can be used:\
"LocalForward \<local-port\> 127.0.0.1:\<remote-port\>"
In this syntax, the \<local-port\> is replaced with a port number on your local machine that you want to use to connect to the virtual machine. And the <remote-port> is replaced with the port on the remote machine.\
An example could be "LocalForward 8080 127.0.0.1:80" which would forward port 8080 on your machine to port 80 on the virtual machine.\
This allows you to connect to localhost:\<local-port\> in your browser or program, and in reality, be connected to your VM on the \<remote-port\>.

