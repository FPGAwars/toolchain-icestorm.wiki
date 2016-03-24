# Testing in Ubuntu phone

* Enter into the phone with phablet-shell:

```
$ phablet-shell
```

* Download the package [toolchain-icestorm-armhf-7.tar.gz](https://github.com/bqlabs/toolchain-icestorm/releases/download/0.7/toolchain-icestorm-armhf-7.tar.gz) with the icestorm tools compiled for the ubuntu phone

```
phablet@ubuntu-phablet:~$ wget https://github.com/bqlabs/toolchain-icestorm/releases/download/0.7/toolchain-icestorm-armhf-7.tar.gz
```

* Extract the files:

```
phablet@ubuntu-phablet:~$ tar vzxf toolchain-icestorm-armhf-7.tar.gz
```

* Install the files in the system:

```
phablet@ubuntu-phablet:~$ cd toolchain-icestorm
[...]
phablet@ubuntu-phablet:~/toolchain-icestorm$ sudo cp bin/* /usr/bin
[...]
phablet@ubuntu-phablet:~/toolchain-icestorm$ sudo cp -r share/* /usr/share/
```

* Test the t1 example:

```
phablet@ubuntu-phablet:~/toolchain-icestorm$ cd examples/icestick/t1

```

## Links

* [Trasteando con el BQ Aquaris 4.5 Ubuntu Phone](http://www.iearobotics.com/wiki/index.php?title=Videoblog#5_Trasteando_con_el_BQ_Aquaris_E4.5_Ubuntu_Edition)

* [Configurando el BQ Aquaris 4.5 Ubuntu phone para frikear](http://www.iearobotics.com/wiki/index.php?title=Videoblog#6_Configurando_el_BQ_Aquaris_E4.5_Ubuntu_Edition_para_frikear)

* [Instalando las herramientas para Frikear con el BQ Aquaris 4.5 Ubuntu phone](http://www.iearobotics.com/wiki/index.php?title=Videoblog#7_Instalacion_y_configuraci.C3.B3n_de_herramientas_del_escritorio_para_frikear_con_el_BQ_Aquaris_E4.5_Ubuntu_Edition)

* [Instalando Ubuntu desde 0 en tu BQ Aquaris 4.5 Ubuntu Edition](http://www.iearobotics.com/wiki/index.php?title=Videoblog#8_Instalando_ubuntu_desde_0_en_tu_BQ_Aquaris_E4.5_Ubuntu_Edition)

