### A) Before starting ...

**1)** Make sure you have all the software requirements satisfied. In this tutorial, we use:

* Ubuntu 14.04 (64 bits)
* GCC 4.9.2
* GNU Make 3.81
* bison (GNU Bison) 3.0.2
* flex 2.5.35
* libtool 2.4.2
* autoreconf (GNU Autoconf) 2.69

You will also need to install other packages depending on which tool you are planning to use, explained below. We assume you reserve a folder called "quickstart-archc" to ease the package organization:

```bash
$ mkdir quickstart-archc
$ cd quickstart-archc
```

**2)** Get the SystemC library:

The interpreted simulators require the software SystemC to be installed. Please download the systemc-2.3.1.tgz from [SystemC website](http://www.accellera.org/downloads/standards/systemc). After downloading it, you can install the package