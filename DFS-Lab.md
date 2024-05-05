Start by changing the network devices to the LAN rather than WAN for each VM.

Configure the Machines:

dfs01-riley: 10.0.5.20
dfs02-riley: 10.0.5.21

Use sconfig to change the settings:

Netmask: 255.255.255.0
Gateway: 10.0.5.2
DNS: 10.0.5.5

Make sure to add each machine to the forward and reverse lookup zones before joining to domain.

After joining both systems to the domain, add them into the server manager.

Once added to the server manager, install the file server role on both DFS1 and DFS2 using the Add Roles and Features Wizard.

Once installed, connect to computer management on dfs01-riley.

(Ignore the error and cancel, Computer Management will come up!)

Create a shared folder for each dfs server with their respective names:

Go to Shared folders, New Share.
Path: C:\dfs01
share name: dfs01
share path: \\dfs01-riley.riley.local\dfs01

Make sure to give Domain Admins full control on the shared folders, and other users only read.

Use the following commands to test the folders (The one command fail is my own typo)
![image](https://github.com/RileyBashaw/SYS265/assets/112733012/7265447b-9fd3-4e28-a5b7-e0777c258f9f)

On mgmt-riley, install DFS Management Tools using Add Roles and Features Wizard.

Under Roles: DFS Namespaces and DFS Replication

Under Features: Remote Server Admin Tools,File Services Tools, then install - DFS Management Tools, and Services for Network File System Management

Install DFS Replication Server Roles for both DFS01 and DFS02.



# Configuring DFS Namespace

Create a new DFS namespace on mgmt01-riley, and make your way to DFS Managment under Server Tools.

Name the namespace "dfsshare"


Make sure the local path for the namespace is C:\DFSRoots\dfsshare

Should be good!

# Creating the Folder in DFS Namespace

Create a folder and name it SYS265.

Add your folder targets: \\dfs01-riley\dfs01   and  \\dfs02-riley\dfs02


Say "Yes" to replication!

Make sure the DFS folder targets are in Replication Eligibility.

Set your Primary Member as DFS01-riley

Choose Full Mesh Topology.

Once complete, you should have the following screen:
![image](https://github.com/RileyBashaw/SYS265/assets/112733012/fed810db-c78b-40dc-bd70-836e3e90f789)

# Access to DFS Namespace Folder

Type in the following commands on WKS01-riley

![image](https://github.com/RileyBashaw/SYS265/assets/112733012/f7e31205-fc5f-4f7b-a8ea-3a20c105d2e3)


Test the new DFS share by creating dfs-share1.txt on \\riley.local\dfsshare\SYS265\

![image](https://github.com/RileyBashaw/SYS265/assets/112733012/28259d47-4363-4594-8d23-93d55df720bb)


# Break Stuff

Disable dfs01-riley network adapter. Try the same 3 shares again.
![image](https://github.com/RileyBashaw/SYS265/assets/112733012/55c24aca-5bdb-4860-afb8-74849ca7f406)

Deliverable 5:
DFS1's local share is down because the machine DFS1 hosts it. DFS2 and the DFS Share are online because the DFS Share is combined files from both machines, and DFS2 is on it's own machine. The point of this is to have redundancy. Considering that DFS01 was selected as the main server, that's the one it would copy to DFS02. Since the initial test file for DFS02 was there prior to setting up the redundancy, it was overwritten in the process. When the server comes back online, the new test file should stay there.

Deliverable 6:
![image](https://github.com/RileyBashaw/SYS265/assets/112733012/148ff870-abc0-4e31-be8b-7fc01a0157c3)















