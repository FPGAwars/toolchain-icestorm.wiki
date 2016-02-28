# Introduction

Binaries for the **Icestorm** tools (*yosys*, *arachne* and *icetools*). They have been
compiled statically and packaged for [Platformio](http://platformio.org/) and [Apio](https://github.com/bqlabs/apio)

# Building a new release

Follow this steps for building a **new release** of the **Icestorm tools**: 

* Clone the **Toolchain-icestorm** repo and enter into the directory:

```
$ git clone https://github.com/bqlabs/toolchain-icestorm.git
$ cd toolchain-icestorm/
```

* Execute the **build-toolchain.sh** script:

```
$ bash build-toolchain.sh
```

It will apt-get-install the packages needed, clone the github repositories, compile the tools statically and package them into a tarball

When it is finished, the **toolchain-icestorm-x86_64-X.tar.gz** fill will be created, were X is the package version

# Upload a new release with travis

Increment version number X in build script

```
$ git commit -a -m 'Version updated'
$ git push upstream master
```

```
$ git tag 0.X
$ git push upstream 0.X
```

# Installing the Icestorm package

You can install the **latest icestorm package** using [Apio](https://github.com/bqlabs/apio). Follow these steps:

* **Install apio**:
```
$ pip install apio
```
* **Install the icestorm tools with**:

```
$ apio install
Install tool-scons
Download scons-2.4.1.tar.gz
Downloading  [####################################]  100%             
Unpacking  [####################################]  100%
Install toolchain-icestorm
Download toolchain-icestorm-x86_64-4.tar.gz
Downloading  [####################################]  100%             
Unpacking  [####################################]  100%
```

# Testing in windows

**These instructions are temporal**. When the whole icestorm tools are cross-compiled and integrated into apio, the installation and tests will be done in a different manner

But in the meanwhile, the instructions for testing the different packages are the following:

## Testing iceprog
TODO



# Authors
* Jesús Arroyo
* Juan González (Obijuan)  

# Credits
* **Cristóbal Bueno**: Thanks for all the bug reported!

# License
![](https://github.com/bqlabs/toolchain-icestorm/raw/master/doc/bq-logo-cc-sa-small-150px.png)

Licensed under a GPL v2 and [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)