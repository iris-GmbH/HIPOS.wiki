This page describes the test framework. It allows for automatic remote control operations on a device. It is
used by the integration tests to e.g. connect to a device, to switch it on or off, to install packages, or to run generic commands.

# Prerequisites
The framework uses **Python**. All scripts haven been developed using Python 2.3.7.

# Architecture
The framework includes the [[following classes|https://github.com/DFE/HidaV/blob/master/hidav-testing/integration/doc/classes_TestFramework.png]]:

![Class diagram of the test framework](https://github.com/DFE/HidaV/blob/master/hidav-testing/integration/doc/classes_TestFramework.png)

# Source Code
All sources are available from the [[repository|https://github.com/DFE/HidaV/tree/master/hidav-testing/integration]]. The framework is free software under the terms of he GNU General Public License as published by the Free Software Foundation; either version 2 of the License, or (at your option) any later version.

# Documentation
The full documentation is created semi-automatically by Sphinx. Details can be found in the [[documentation directory|https://github.com/DFE/HidaV/tree/master/hidav-testing/integration/doc]].

# Coverage
The tests that are currently available or being developed are listed below.

* Device Firmware Update Integration Tests (TODO)
* Network Attached Storage Integration Tests
    * HTTP
    * iSCSI (TODO)
    * NFS
    * SMB
    * WebDav
* Root FS Overlay Integration Tests (TODO)