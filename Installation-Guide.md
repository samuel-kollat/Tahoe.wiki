## Requirements

* VirtualBox (https://www.virtualbox.org/)
* GNS3 (http://www.gns3.com/)
* Linux (e.g. http://www.linuxmint.com/)
* Cisco OnePK C language SDK 64-bit (https://developer.cisco.com/site/onepk/)
* MySQL database
* MySQL driver for C language (libmysqlclient-dev)
* Cisco router with IOS containing OnePK support

## VirtualBox

1. Install linux on a new machine
2. (Optional) Create multiple machines running linux/any other OS, so you can simulate network and test OMS
3. First network adapter of each machine must have its cable set to "enabled" and set to "not attached"

## GNS3

Link: https://github.com/samuel-kollat/Nevada/tree/master/GNS3

Open project in GNS3. Probably you will not have same network adapters set, so please just adjust your adapter settings.

## Router configuration

Link: https://github.com/samuel-kollat/Nevada/tree/master/Cisco

You will probably need own keys:
* https://communities.cisco.com/docs/DOC-50769
* https://communities.cisco.com/docs/DOC-51962 (bottom of the article - disable remote validation)

Please use this certificate (key) generator: https://github.com/samuel-kollat/Nevada/tree/master/Cert

## Database

Create two MySQL databases from schema in [Nevada](https://github.com/samuel-kollat/Nevada). First database is for Tahoe configuration and second is for Colorado models and its purpose is to store results of network traffic analysis. 

### Tahoe

Link: https://github.com/samuel-kollat/Nevada/tree/master/Database

### Colorado

Link: https://github.com/samuel-kollat/Nevada/tree/master/Database

## Cisco OnePK

Install Cisco OnePK C SDK, 64bit version (link in Requirements section). It should install to _/opt/cisco/onep/c64/sdk-c64-1.3.0.181/c/_ or similar path.

Set global variable to this path:

```
export ONEP_SDK="/opt/cisco/onep/c64/sdk-c64-1.3.0.181/"
```

## Configuration

### DPSS

Navigate to Cisco OnePK C SDK folder and go to _bin_ subdirectory. Edit dpss.conf by setting at least:

* LOCAL_IP
* GROUP_NAME
* USER_NAME
* TRANSPORT (set it to _raw_)
* SENDER_ID (set it to value _2_ or above)

### Tahoe

Edit https://github.com/samuel-kollat/Tahoe/blob/master/src/config.dat according to your database settings.

Section

```
[APPLICATION]
id=
```

should contain id of an application you configured in your database and you would like to run.


### Colorado

Edit https://github.com/samuel-kollat/Colorado/blob/master/Colorado/Web.config#L14 according to your database settings.

## Run

Start DPSS

```
${ONEP_SDK}c/bin/dpss_mp -c ${ONEP_SDK}c/bin/dpss.conf --fg &
```

Simply build Tahoe

```
make
```

and run it

```
./bin/tahoe config.dat
```

Colorado can be run from Visual Studio by simple Build & Run (F5) or you can deploy it to any server able to run ASP.NET MVC 5.

## Solution without virtualization

It is also possible to leave out any virtualization and run OMS in real environment. You need Cisco router with IOS support for OnePK, linux server (or UCS) able to run Tahoe and MySQL database and hosting for Colorado. The database could be anywhere, in UCS, linux server, hosting, cloud. 