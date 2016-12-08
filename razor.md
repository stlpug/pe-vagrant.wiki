# razor
This wiki will document and explain the [razor repo](https://github.com/stlpug/pe-vagrant/tree/razor), and how to get started using it to play around with razor.

### branch content
* `files`
 * `.bashrc`
   * Standard `.bashrc` from /etc/skel that includes additional export variables to support the [razor client](https://docs.puppet.com/pe/latest/razor_install.html#installing-razor)
     * `RAZOR_HOSTNAME`
      * `HTTP_PORT`
      * `HTTPS_PORT`
 * `banner_add_hosts`
   * By default, dnsmasq will query local `/etc/hosts` file for name resolution.  When using vagrant to up a machine, vagrant injects the specified hostname declared in the Vagrantfile into `/etc/hosts` of the guest OS on the localhost entry.  Because of this, any name resolution request for the razor server itself would return `127.0.0.1` and break stuff.
 * `bootstrap.sh`
   * This is a script to be run manually post installation of razor via the `pe_razor` class.  This script will complete the setup of the razor server by creating the required repositories, brokers, tags, and policies needed to support use of the razor branch to demo razor's functionality to deploy CentOS, ESXi, and Windows.
    * Something worth pointing out is the need to extract the contents of the Windows iso "by hand".  Read about it [here](https://github.com/puppetlabs/razor-server/wiki/Installing-windows#create-repo).
 * `razor`
   * [Enables PXE Boot](https://docs.puppet.com/pe/latest/razor_prereqs.html#edit-the-dnsmasq-configuration-file-to-enable-pxe-boot)
 * `removeNode.sh`
   * bash script to easily **purge** nodes from your puppet master.  This has nothing to do with razor itself, but it simply more of a convenience thing for cleaning up nodes on a 10 license limit PE deployment.
* `Vagrantfile`
 * Deploys a monolithic 2016.2.1 PE puppet master named `puppetmaster.stlpug.com`
 * Deploys a CentOS 6 host named `razor.stlpug.com`
 * Includes 3 shell vagrant boxes for linux, windows, and esxi
   * Each shell box can be deployed using vagrant to mimic hitting a vSphere API (for example) to create a machine, power it on, and set the boot order.
    * Other attributes of the hardware profile for the machines are tailored for the requirements of the builds they represent.  Further information concerning this is below.
* `dummy-esxi.box`, `dummy-linux.box`, `dummy-win.box`
 * empty shell virtualbox boxes that can be deployed via vagrant.  These are the boxes that pxe boot and get imaged by Razor.

# Getting Started
This project has only been tested on a MacBook.  It should work all the same on Windows, but know that it hasn't been vetted by the STLPUG.

#### Requirements
This project is known to work with:
* VirtualBox Version 5.0.20 r106931
* Vagrant 1.8.0

Clone stlpug/pe-vagrant

```
$ git clone https://github.com/stlpug/pe-vagrant.git
$ git checkout razor
```

`vagrant status` will quickly show systems ready for build

```
➜  pe-vagrant git:(razor) vagrant status
Current machine states:

puppetmaster              not created (virtualbox)
razor                     not created (virtualbox)
razornode-linux           not created (virtualbox)
razornode-win             not created (virtualbox)
razornode-esxi            not created (virtualbox)
```

Build the puppetmaster

`$ vagrant up puppetmaster`

Give the machine time to start all of the pe services.  You'll know it's done when you're able to hit the [puppet console](https://localhost:1443).  To get the credentials for logging into the console, `vagrant ssh puppetmaster` and they'll be displayed as part of the motd.

```
➜  pe-vagrant git:(razor) vagrant ssh puppetmaster
Last login: Wed Dec  7 16:30:06 2016 from 10.0.2.2
      _   _                   
     | | | |                  
  ___| |_| |_ __  _   _  __ _ 
 / __| __| | '_ \| | | |/ _` |
 \__ \ |_| | |_) | |_| | (_| |
 |___/\__|_| .__/ \__,_|\__, |
           | |           __/ |
           |_|          |___/ 

Console Access:
  https://localhost:1443
  username: admin
  password: plstlpug

STLPUG vagrant@puppetmaster ~ $ 
```


This puppetmaster is tied to the [stlpug/stlpug-puppet-control](https://github.com/stlpug/stlpug-puppet-control).  This may be changed if you want to control module deployment elsewhere by changing `/etc/puppetlabs/r10k/r10k.yaml`.  Of course this can be done by other means such as the pe_r10k classification, so do whatever you're most familiar with in controlling these types of configurations.

Once the puppetmaster is up and all pe services are started:

```
$ vagrant up razor
```

This will simply deploy a CentOS 6 linux OS.  To make it a razor server, you'll need to create a Node Group and classify with pe_razor.  Navigate to the [puppet console](https://localhost:1443) and login.  Again, credentials may be obtained by `vagrant ssh puppetmaster` and seeing the credentials in the displayed motd output. Once logged in:

1. Click Nodes
1. Click Classification
1. Click the `Add group...` hyperlink
1. Set the `Parent name` to `Production environment`
1. Set the `Group name` to `Razor` (or whatever name you want to give it)
1. Set the `Environment` to `production`
1. Leave the `Environment group` checkbox un-selected
1. Add option Description if your heart desires
1. Click the `Add` button

![](http://www.kristianreese.com/stlpug/wiki/screen01.png)
![](http://www.kristianreese.com/stlpug/wiki/screen02.png)

Click on the newly created Razor Node Group, and setup a rule to match the newly deployed razor server, and assign the pe_razor class as follows:

1. Rules tab.  Fact `fqdn` = `razor.stlpug.com`
1. Classes tab. Type `pe_razor` and click the `Add class` button
1. Set the `enable_windows_smb` = `true` and `protect_new_nodes` = `false`
1. Click the Commit button at the bottom right of the console screen

![](http://www.kristianreese.com/stlpug/wiki/screen03.png)
![](http://www.kristianreese.com/stlpug/wiki/screen04.png)

#### OPTIONAL
---
To see an end to end demo of deploying a CentOS Linux server that deploys apache, follow the same steps as above to create an apache Node Group:

1. Click Nodes
1. Click Classification
1. Click the `Add group...` hyperlink
1. Set the `Parent name` to `Production environment`
1. Set the `Group name` to `Apache` (or whatever name you want to give it)
1. Set the `Environment` to `production`
1. Leave the `Environment group` checkbox un-selected
1. Add option Description if your heart desires
1. Click the `Add` button

Click on the newly created Apache Node Group, and setup a rule to match `fqdn ~ apache`:

1. Rules tab.  Fact `fqdn` ~ `apache`
1. Classes tab. Type `profile::apache` and click the `Add class` button
1. Click the Commit button at the bottom right of the console screen
![](http://www.kristianreese.com/stlpug/wiki/apache_node_group.png)

---
#### END OPTIONAL


### Deploy Razor Server
Now puppet is ready to deploy the razor server!  vagrant ssh into razor and conduct a puppet run.

```
$ vagrant ssh razor
STLPUG razor ~ # puppet agent -t
```

Once puppet has completed the installation of razor, run `puppet agent -t` one more time to complete the setup.

Once the 2nd puppet run completes, run the bootstrap to complete the setup of the razor server.

```
$ vagrant ssh razor
STLPUG razor ~ # /vagrant/files/bootstrap.sh
```

# PXE Boot / DEMO Time

Now that the puppetmaster has built the razor server, and the bootstrap has kicked off, it's time to deploy / demo the installation of Linux, Windows, and ESXi.

**Side Note**: Be aware that the ESXi and Windows deployments may result in the following message when PXE booting

`FATAL: INT18: BOOT FAILURE`

This is a known issue that has to do with the 'Enable I/O APIC' Extended Feature option.
![](http://www.kristianreese.com/stlpug/wiki/ioapic.png)

Simply power off the VM, and turn it back on.  It will proceed normally.

This issue will not occur for the linux demo as this 'Enable I/O APIC' feature is disabled for that particular deployment.

While booting the raznornode-linux box, note that the timeout is expected as this is just a shell box.  We won't be able to vagrant ssh into this machine, we are simply leveraging vagrant to create the box, set the boot order, and turn it on to mimic the automated process of creating a virtual machine.  Do not fear the red output! 😄 

```
➜  pe-vagrant git:(razor) vagrant up razornode-linux
Bringing machine 'razornode-linux' up with 'virtualbox' provider...
==> razornode-linux: Importing base box 'stlpug/dummy-linux'...
==> razornode-linux: Matching MAC address for NAT networking...
==> razornode-linux: Setting the name of the VM: razornode-linux
==> razornode-linux: Fixed port collision for 22 => 2222. Now on port 2201.
==> razornode-linux: Clearing any previously set network interfaces...
==> razornode-linux: Preparing network interfaces based on configuration...
    razornode-linux: Adapter 1: nat
==> razornode-linux: Forwarding ports...
    razornode-linux: 22 (guest) => 2201 (host) (adapter 1)
==> razornode-linux: Running 'pre-boot' VM customizations...
==> razornode-linux: Booting VM...
==> razornode-linux: Waiting for machine to boot. This may take a few minutes...
    razornode-linux: SSH address: 127.0.0.1:22
    razornode-linux: SSH username: vagrant
    razornode-linux: SSH auth method: private key
    razornode-linux: Warning: Authentication failure. Retrying...
Timed out while waiting for the machine to boot. This means that
Vagrant was unable to communicate with the guest machine within
the configured ("config.vm.boot_timeout" value) time period.

If you look above, you should be able to see the error(s) that
Vagrant had when attempting to connect to the machine. These errors
are usually good hints as to what may be wrong.

If you're using a custom box, make sure that networking is properly
working and you're able to connect to the machine. It is a common
problem that networking isn't setup properly in these boxes.
Verify that authentication configurations are also setup properly,
as well.

If the box appears to be booting properly, you may want to increase
the timeout ("config.vm.boot_timeout") value.
➜  pe-vagrant git:(razor) 
```

The box should pxe boot and obtain an IP via DHCP from the razor server.  The razor server will detect this machine as new, and boot the microkernel:
![](http://www.kristianreese.com/stlpug/wiki/screen05.png)
![](http://www.kristianreese.com/stlpug/wiki/screen06.png)

The machine will sit at the microkernel for up to 15 seconds while it runs facter, and sends facts about the hardware back to the razor server.  The razor server will match a policy based on these facts and image accordingly.  In this example, it matches the centos policy thus razor kickstarts this machine to be a CentOS 6 box.
![](http://www.kristianreese.com/stlpug/wiki/screen07.png)
![](http://www.kristianreese.com/stlpug/wiki/screen08.png)

If you created an Apache node group, launch a browser and hit the web page!  You can obtain the IP of the apache machine by using the razor cli to query the facts of the node!

```
STLPUG razor ~ # razor nodes
From https://razor.stlpug.com:8151/api/collections/nodes:

+-------+-------------------+---------+---------+----------------+
| name  | dhcp_mac          | tags    | policy  | metadata count |
+-------+-------------------+---------+---------+----------------+
| node5 | 08:00:27:41:1f:6f | centos6 | centos6 | 1              |
+-------+-------------------+---------+---------+----------------+

Query an entry by including its name, e.g. `razor nodes node5`

STLPUG razor ~ # razor nodes node5
From https://razor.stlpug.com:8151/api/collections/nodes/node5:

          name: node5
      dhcp_mac: 08:00:27:41:1f:6f
         state: 
                     installed: centos6
                  installed_at: 2016-12-07T16:47:15-06:00
                         stage: boot_local
        policy: centos6
  last_checkin: 2016-12-07T16:40:33-06:00
      metadata: 
                  ip: 10.10.10.227
          tags: centos6

Query additional details via: `razor nodes node5 [facts, hw_info, log, metadata, policy, state, tags]`

STLPUG razor ~ # 
```

![](http://www.kristianreese.com/stlpug/wiki/deployed.png)
