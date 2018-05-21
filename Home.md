### Introducción.
El siguiente tutorial muestra los pasos a seguir para realizar una reconfiguración parcial de un módulo HLS utilizando Petalinux e interconexión AXI Stream. El módulo HLS inicialmente se configurará como un sumador simple de dos arreglos de entrada y se podrá reconfigurar mientras la FPGA se mantiene encendida en un restador o un sumador. 


### Consideraciones.
* Este tutorial requiere la licencia para Reconfiguración Parcial de Vivado
* El módulo HLS reconfigurable siempre posee las mismas entradas y salidas para acoplarse con el resto del proyecto, por lo que las reconfiguraciones que se vayan a aplicar tienen que adaptarse a estas.
* Al realizar la reconfiguración el módulo HLS se debe de poner en alta impedancia o realizar un controlador que evite el procesamiento de datos erróneos mientras se termina la reconfiguración.
* Se debe crear un bitstream para realizar una configuración total de la FPGA (Boot) y otros parciales para las reconfiguraciones del módulo HLS 

### Resumen.
Para facilitar su comprención el tutorial se dividirá en 5 partes:

1-Crear los IP que se utilizarán como reconfiguraciones para el módulo con Vivado HLS (tener en cuenta que todos los IP deben de tener las mismas entradas y salidas), en el caso de este tutorial se creara un IP de un sumador simple de dos arreglos de entrada y un restador.

2-Construir el proyecto con Vivado, Generar un checkpoint de la lógica estática del mismo (lógica que no se reconfigurará) y realizar una partición reconfigurable para la lógica dinámica (Floorplaning)

3-Definición de las reconfiguraciones, enlazamiento de las lógicas (dinámica y estática)  y creación de los bitstreams parciales y total.

4-Driver

5-Petalinux



### Primera Parte: Vivado HLS.
Se deben de crear los IP que se utilizarán como reconfiguraciones para el módulo con Vivado HLS, para esto:

1.Utilice los archivos que se encuentran sobre la ruta:
```bash
Multi-FPGANeural/tutorial_codes/partial_reconfiguration/hls/ 
```

2.Corra el script sobre la ruta anterior, llamado **run_hls_script.tcl**, escribiendo en el shell:

```bash
vivado_hls run_hls_script.tcl
```

este scrip creara unas carpetas con los IP del sumador y restador, las cuales en el siguiente paso se debe de incluir como repositorio en el proyecto de Vivado para que pueda reconocer nuestro nuevo IP 


### Segunda Parte: Vivado.
Para crear nuestro proyecto inicial de Vivado:

1. Elabore un proyecto nuevo y agregue la Zedboard como placa objetivo.
2. Ingrese el IP-HLS del sumador (creado en el paso anterior) al repositorio de IPs de Vivado.
3. Para facilitar la creación del block design, copie el script en el directorio de su proyecto de Vivado, el cual se encuentra en la ruta: 
```bash
Multi-FPGANeural/tutorial_codes/partial_reconfiguration/viv/vivado.tcl 
```
4. En la entrada de comandos de tcl de Vivado, ingrese:
```tcl
source vivado.tcl
```
5. Se deberá haber creado el block design del proyecto, inicie el HDL-wrapper para el block design y ejecute la creación del bitstream del mismo. Finalmente exporte el hardware.

![Block design](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/hls_accel.png)

## Notas

* Verifique la conexión entre el AXI-DMA y el Zynq se realiza por el puerto HP.
* Se incluye el AXI-Timer para realizar las mediciones de timing
* Asegurese que el AXI-DMA se encuentra configurado de la siguiente manera: width of buffer length 23, memory map data width 32, stream data width 32, max burst size 256; scatter gather, micro dma y transferencias desalineadas deshabilitadas.


### Tercera Parte: Petalinux.
1. Cree un nuevo proyecto en Petalinux. 

2. Agregue el Hardware creado en la sección anterior usando el comando:
``` bash
petalinux-config --get-hw-description=<ruta proyecto vivado>.sdk/
```

3. Construya el device-tree de plantilla
``` bash
petalinux-build -c device-tree
```

4. Abra el device tree pl.dtsi que se encuentra en la ruta:
``` bash
components/plnx_workspace/device-tree-generation/pl.dtsi
```

5. El AXI-DMA debe ser incluido automáticamente en este archivo una vez se construye el device tree. Copie el contenido de este archivo y peguelo, reemplazando el contenido original de *system-top.dts* (Archivo ubicado en la ruta project-spec/meta-user/recipes-dt/device-tree/files/). El archivo *system-top.dts* debe quedar de la siguiente forma:
``` dts
/dts-v1/;
/include/ "system-conf.dtsi"
/ {
};

&amba_pl {
	#address-cells = <1>;
	#size-cells = <1>;
	compatible = "simple-bus";
	ranges ;
	HLS_accel_0: HLS_accel@43c00000 {
		compatible = "xlnx,HLS-accel-1.0";
		interrupt-parent = <&intc>;
		interrupts = <0 31 4>;
		reg = <0x43c00000 0x10000>;
		xlnx,s-axi-control-bus-addr-width = <0x4>;
		xlnx,s-axi-control-bus-data-width = <0x20>;
	};
	axi_dma_0: dma@40400000 {
		#dma-cells = <1>;
		clock-names = "s_axi_lite_aclk", "m_axi_sg_aclk", "m_axi_mm2s_aclk", "m_axi_s2mm_aclk";
		clocks = <&clkc 15>, <&clkc 15>, <&clkc 15>, <&clkc 15>;
		compatible = "xlnx,axi-dma-1.00.a";
		interrupt-parent = <&intc>;
		interrupts = <0 29 4 0 30 4>;
		xlnx,mm2s-burst-size = <0x100>;
		xlnx,s2mm-burst-size = <0x100>;
		reg = <0x40400000 0x10000>;
		xlnx,addrwidth = <0x20>;
		dma-channel@40400000 {
			compatible = "xlnx,axi-dma-mm2s-channel";
			dma-channels = <0x1>;
			interrupts = <0 29 4>;
			xlnx,datawidth = <0x20>;
			xlnx,device-id = <0x0>;
		};
		dma-channel@40400030 {
			compatible = "xlnx,axi-dma-s2mm-channel";
			dma-channels = <0x1>;
			interrupts = <0 30 4>;
			xlnx,datawidth = <0x20>;
			xlnx,device-id = <0x0>;
		};
	};
	axidmatest_0: axidmatest@0 {
		compatible ="xlnx,axi-dma-test-1.00.a";
		dmas = <&axi_dma_0 0
			&axi_dma_0 1>;
		dma-names = "dma0", "dma1";
	};
	timer@42800000 {
		clock-frequency = <100000000>;
		clock-names = "ref_clk";
		clocks = <&clkc 0>;
		compatible = "generic-uio";
		interrupt-parent = <&intc>;
		interrupts = <0 32 4>;
		reg = <0x42800000 0x10000>;
		xlnx,count-width = <0x20>;
		xlnx,gen0-assert = <0x1>;
		xlnx,gen1-assert = <0x1>;
		xlnx,one-timer-only = <0x1>;
		xlnx,trig0-assert = <0x1>;
		xlnx,trig1-assert = <0x1>;
	};
};
```
6. Ingrese el comando ```petalinux-config``` y configure la opción kernel bootargs de manera idéntica al [tutorial](https://github.com/cadriansalazarg/Multi-FPGANeural/wiki/Configurando-el-driver-de-un-hardware-IPCore) pasado. El contenido debe ser:
```
console=ttyPS0,115200 earlyprintk uio_pdrv_genirq.of_id=generic-uio
```
7. Cree el módulo driver con el comando  ```petalinux-create -t modules -n sum --enable```
8. Remplace el archivo sum.c que se encuentra en el directorio ```project-spec/meta-user/recipes-modules/sum/sum/sum.c``` con el código que se encuentra en el directorio del repositorio ```Multi-FPGANeural/tutorial_codes/dma_tutorial_2/lnx_code/sum.c```.

9. Cree el programa de aplicación con el comando ```petalinux-create -t apps -n sum-test --enable```

10. Remplace el archivo sum-test.c que se encuentra en el directorio ```project-spec/meta-user/recipes-apps/sum-test/sum-test/sum-test.c``` con el que se encuentra en el directorio del repositorio ```Multi-FPGANeural/tutorial_codes/dma_tutorial_2/lnx_code/sum-test.c```.

11. Agregue en el directorio ```project-spec/meta-user/recipes-apps/sum-test/sum-test/``` el archivo sum.h que se encuentra en el repositorio bajo la ruta ```Multi-FPGANeural/tutorial_codes/dma_tutorial_2/lnx_code/sum.h```

12. Sustituya al archivo ```project-spec/meta-user/recipes-apps/sum-test/sum-test.bb``` con el siguiente contenido: 

```
#
# This file is the sum-test recipe.
#

SUMMARY = "Simple sum-test application"
SECTION = "PETALINUX/apps"
LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/MIT;md5=0835ade698e0bcf8506ecda2f7b4f302"

SRC_URI = "file://sum-test.c \
           file://Makefile \
           file://sum.h \
                  "

S = "${WORKDIR}"

do_compile() {
             oe_runmake
}

do_install() {
             install -d ${D}${bindir}
             install -m 0755 sum-test ${D}${bindir}
}


```

13. Genere la imagen del proyecto con ```petalinux-build```

14. Siga los pasos usuales para bootear su ZedBoard de la misma forma como se muestra en el [tutorial](https://github.com/cadriansalazarg/Multi-FPGANeural/wiki/Pasos-para-construir-una-imagen-de-tama%C3%B1o-m%C3%ADnimo) pasado.

### Evaluación
1. Ingrese el comando ``` modprobe sum ``` y  luego ```modprobe uio_pdrv_genirq```
2. Verifique la existencia de los archivos ``` /dev/uio0 ``` y ```/dev/axidmachar```
3. De ser positivo ejecute el programa ```sum-test```.
4. Si el programa finaliza y no muestra ningún error, su ejecución fue exitosa y el resultado debe ser similar al de la imagen inferior:

![Resultado final correcto]( https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/resultadoHWcontimer.png)

### Nota
* El tiempo mostrado por el AXI-Timer incluye el tiempo de los prints.


