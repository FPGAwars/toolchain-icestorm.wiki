![](https://github.com/FPGAwars/toolchain-icestorm/raw/master/doc/ubuntu-phone-icezum-alhambra-1.jpg)

# Testing and installing the icestorm toolchain

* Enter into the phone with phablet-shell:

```
$ phablet-shell
```

* **Download the package** [toolchain-icestorm-armhf-7.tar.gz](https://github.com/FPGAwars/toolchain-icestorm/releases/download/0.7/toolchain-icestorm-armhf-7.tar.gz) with the icestorm tools compiled for the ubuntu phone

```
phablet@ubuntu-phablet:~$ wget https://github.com/FPGAwars/toolchain-icestorm/releases/download/0.7/toolchain-icestorm-armhf-7.tar.gz
```

* **Extract the files**:

```
phablet@ubuntu-phablet:~$ tar vzxf toolchain-icestorm-armhf-7.tar.gz
```

* **Install the files in the Ubuntu phone system**:

```
phablet@ubuntu-phablet:~$ cd toolchain-icestorm
[...]
phablet@ubuntu-phablet:~/toolchain-icestorm$ sudo cp bin/* /usr/bin
[...]
phablet@ubuntu-phablet:~/toolchain-icestorm$ sudo cp -r share/* /usr/share/
```

* **Generate the bitstream for the t1 example**:

```
phablet@ubuntu-phablet:~/toolchain-icestorm$ cd examples/icestick/t1
phablet@ubuntu-phablet:~/toolchain-icestorm/examples/icestick/t1$ yosys -p "synth_ice40 -blif test.blif" t1.v
[...]
phablet@ubuntu-phablet:~/toolchain-icestorm/examples/icestick/t1$ arachne-pnr -d 1k -p t1.pcf test.blif -o test.asc
[...]
phablet@ubuntu-phablet:~/toolchain-icestorm/examples/icestick/t1$ icepack test.asc t1.bin
```

* **Connect the FPGA board to the ubuntu phone by means of an OTG cable**

![](https://github.com/FPGAwars/toolchain-icestorm/raw/master/doc/ubuntu-phone-icezum-alhambra-1.jpg)

* **Open the Terminal app**:

and cd into the examples/icestick/t1 folder

```
phablet@ubuntu-phablet:~$ cd examples/icestick/t1
```

![](https://github.com/FPGAwars/toolchain-icestorm/raw/master/doc/ubuntu-phone-terminal-1.png)

* **Upload the t1.bin bitstream**:

Type this command:

```
phablet@ubuntu-phablet:~/toolchain-icestorm/examples/icestick/t1$ iceprog t1.bin
```

and the bitstream will be uploaded into the FPGA board:

![](https://github.com/FPGAwars/toolchain-icestorm/raw/master/doc/ubuntu-phone-iceprog-1.png)

# Video

The whole process of **generating a bitstream** and **uploading into the IceZUM Alhambra FPGA board** can be seen on this youtube video:

[![Click to see the youtube video](http://img.youtube.com/vi/gyDDh6DRrR0/0.jpg)](https://www.youtube.com/watch?v=gyDDh6DRrR0&list=PLmnz0JqIMEzX_SxjqFGRcvNZhgstKXkij&index=8)

Instead of typing all the commands for generating the bitstream, a shell script is used

## Links

* [Gitbook: BQ Aquaris E 4.5 Ubuntu phone](https://www.gitbook.com/book/gurucubano/bq-aquaris-e-4-5-ubuntu-phone/details). A book for UNIX/FreeBSD/Linux minded people about a mobile phone — gurucubano

* [Gitbook: The user interface of Ubuntu Phone ](https://www.gitbook.com/book/mimecar/ubuntu-phone-ui/details)

* [Trasteando con el BQ Aquaris 4.5 Ubuntu Phone](http://www.iearobotics.com/wiki/index.php?title=Videoblog#5_Trasteando_con_el_BQ_Aquaris_E4.5_Ubuntu_Edition)

* [Configurando el BQ Aquaris 4.5 Ubuntu phone para frikear](http://www.iearobotics.com/wiki/index.php?title=Videoblog#6_Configurando_el_BQ_Aquaris_E4.5_Ubuntu_Edition_para_frikear)

* [Instalando las herramientas para Frikear con el BQ Aquaris 4.5 Ubuntu phone](http://www.iearobotics.com/wiki/index.php?title=Videoblog#7_Instalacion_y_configuraci.C3.B3n_de_herramientas_del_escritorio_para_frikear_con_el_BQ_Aquaris_E4.5_Ubuntu_Edition)

* [Instalando Ubuntu desde 0 en tu BQ Aquaris 4.5 Ubuntu Edition](http://www.iearobotics.com/wiki/index.php?title=Videoblog#8_Instalando_ubuntu_desde_0_en_tu_BQ_Aquaris_E4.5_Ubuntu_Edition)

