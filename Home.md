### Impresoras 3D en el TEC
Vamos a ver cómo imprimir con las impresoras 3D que hay en el TEC de Mty.

# Para sistema Operativo Windows

## Cura Software

Bajar [cura software](https://ultimaker.com/en/products/cura-software/list) para saber los metros usados.

Vamos a usar la versión `15.04.03` que si soporta impresoras redondas. Más info [aquí](https://ultimaker.com/en/community/21355-am-i-wrong-or-this-new-cura-212-doesnt-support-delta-printers)
Versión `2.3` no soporta dichas impresoras. Por lo visto `2.4` las volverá a soportar.

Dicho programa nos va a permitir exportar a un tipo de fichero que acepte la impresora 3D.

## Configuración Impresora Deltamax del TEC

Esta impresora se caracteriza por ser redonda. Tenemos que usar un Sofware que acepte dicho tipo de impresoras.

En la configuración tendremos que usar:

```
X (ancho) 240 mm
Y (profundidad) 240 mm
Z (alto) 360 mm

[x] Heated Bed
[x] Machine Center is Zero

GCode Flavor RepRap Marlin/Sprinter

Noodle Size 0.5 mm

Build Area Shape : Circular

```

## Material

PLA - Tradicional.

```
Printing Temp. 195 Grados
Bed Temp. 60 Grados
```


## Importar Perfil PLA.ini
https://3dfactory.mx/descargas/

Importar PERFIL PLA.ini

## Para Imprimir

 - exportrar desde cura a gcode
 - meter en sd el fichero

### Desde la impresora

 - hacer preheat PLA
 - seleccionar fichero
 - esperar
