Configure MantisBT
******************
To ensure the proper functionality of the reporter-mantisbt it is need to configure MantisBT. It is necessary to have the latest version of the MantisBT with SOAP API methods which allows searching within issues. The next step is to define two custom fields. 

Installing the required MantisBT
================================
Download the developer version of the MantisBT:
http://sourceforge.net/projects/mantisbt/files/mantis-development/1.3.0-beta.1/

Apply patch which ships the SOAP API searching methods:
https://github.com/mantisbt/mantisbt/pull/560

How to install mantis is described in the following link:
https://github.com/abrt/libreport/wiki/Installing-MantisBT

The latest version with searching SOAP API methods is available on MantisBT github repository:
https://github.com/mantisbt/mantisbt

Add the custom fields
=============================
Another thing that needs to be done is adding two custom fields ('abrt_hash' and 'URL'). Custom field can be defined in Manage section in the MantisBT (Manage->Manage Custom Field). Both of the fields are string type.

For more details why the fields need to be added, their meaning etc. see https://github.com/abrt/libreport/wiki/MantisBT#how-the-reporter-bugzilla-works 

abrt-centos
===========
The latest version of the ABRT CentOS reporting plugin (for CentOS-7) is available in the following repo:
https://copr.fedoraproject.org/coprs/mhabrnal/abrt-centos/repo/epel-7/mhabrnal-abrt-centos-epel-7.repo


**Note:**
It's necessary to define following in /etc/os-release:
```
CENTOS_MANTISBT_PROJECT="CentOS-7"
CENTOS_MANTISBT_PROJECT_VERSION="7"
REDHAT_SUPPORT_PRODUCT="centos"
REDHAT_SUPPORT_PRODUCT_VERSION="7"
```
`CENTOS_MANTISBT_PROJECT` and `CENTOS_MANTISBT_PROJECT_VERSION` specifies project and project version in MantisBT. It can be defined in `/etc/libreport/plugins/mantisbt.conf` (configuration options: `Project`, `ProjectVersion`).

`REDHAT_SUPPORT_PRODUCT` and `REDHAT_SUPPORT_PRODUCT_VERSION` says to retrace server which OS and OS version your box is. (for more details about retrace server see https://fedorahosted.org/abrt/wiki/AbrtRetraceServer)

How to test reporting
=====================
* The first step is set URL to the MantisBT (in gnome-abrt: Prefereces -> CentOS Bug Tracker -> Configure -> Advanced -> CentOS Bug Tracker URL).

* make a problem
```
(package will-crash)
$ will_segfault

or

$ sleep 1000 &
$ kill -SIGSEGV %%
```

* report the problem via gnome-abrt