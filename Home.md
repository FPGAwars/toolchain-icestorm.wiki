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
$ bash build-toolchain.sh .
```

It will apt-get-install the packages needed, clone the github repositories, compile the tools statically and package them into a tarball

When it is finished, the file xxxxxx.tar.gz will be created

# Installing the Icestorm package

# Authors
* Jesús Arroyo
* Juan González (Obijuan)  


# License
![](https://github.com/bqlabs/toolchain-icestorm/raw/master/doc/bq-logo-cc-sa-small-150px.png)

Licensed under a GPL v2 and [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)