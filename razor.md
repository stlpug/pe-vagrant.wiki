# razor

This wiki will document and explain the razor repo, and how to get started using it to play around with razor.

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
