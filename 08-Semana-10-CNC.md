---
layout: default
title: "Semana 10: CNC"
nav_order: 9
---

# Semana 10: CNC

## Objetivo

En este apartado se vera el proceso para que seguimos para armar nuestro proyecto final de PI que es la CNC.

## Estructura

**Materiales Estructura:**

- Perfiles de Aluminio de 20X20 que tuvimos que cortar con las medidas de 40cm por 25cm (la imagen es de sobrante): 

![perfilaluminio](assets/img/CNC/perfilaluminio.jpeg)

- Esquinas para los perfiles de aluminio (10 pzs).

![fotoesquinas](assets/img/CNC/esquina.jpeg)

- Tornillos de y tuercas de.

![fototornilloytuerca](assets/img/CNC/tornillostuercas.jpeg)

- Chumaceras Kp08 (de piso) para husillo de 8mm.

![fotochumacera](assets/img/CNC/chumacerapared.jpeg)

- Varillas milimetreicas de 8mm.

![varillamilimetrica](assets/img/CNC/varillanilinetrica.jpeg)

- Soportes Sk8uu para las guías lienales de 8mm.

![soporteguias](assets/img/CNC/soporteguialineal.jpeg)


## Electrónica

**Materiales Electrónica:**

- Arduino UNO (la placa azul de abajo).

- CNC Shield V3 (la placa roja).

- Drivers A988 (los morados pequeños).

![electronica](assets/img/CNC/electronicacomponentes.jpeg)

## Ejes

- **Eje Y**:Será por husillo y moverá la mesa que está unida a sus guías lineales.

- **Eje X**:También será por husillo en la parte de arriba y movera la estrcutura del ejeZ (parte planca). Importante decir que la guía lineal será la pieza que diseñamos (luego detallo más de esa pieza).

- **Eje Z**:El último será con piñón-cremallera ya que el motor tendrá un engrane que moverá el porta-lápiz que cuenta con su cremallera.

![ejes](assets/img/CNC/fotogeneralcnc.jpeg)

**Materiales Ejes:**

- Motores a paso Nema 17.

![motores](assets/img/CNC/motorapasos.jpeg)

- Tornillo y husillo de 8mm.

![husillo](assets/img/CNC/husillo.jpeg)

- Cople flexible nema 8mm.

![cople](assets/img/CNC/cople.jpeg)


## Diseños 3D

- La primera pieza que diseñamos fue una placa para unirla a los perfiles de 20X20, para que contenga la arduino, los drivers, la CNC Shield, cables y en general la parte electrónica.

![baseelectronica](assets/img/CNC/baseelectronica.png)

![baseelectronica](assets/img/CNC/baseelectronica.jpeg)

- La mesa donde va a dibujar nuestra CNC con las medidas para que entre el tornillo del husillo y las guías.

![mesadiseño](assets/img/CNC/mesadibujodiseño.png)

![mesa](assets/img/CNC/mesadibujo.jpeg)

- Una pieza para afianzar en motor al eje X (el que mueve la mesa) y se pueda poner los tornillos y las tuercas para unirlo a los perfiles de aluminio.

![basemotorx](assets/img/CNC/basemotorabajo.jpeg)

- Debido a complicaciones para comprar el material diseñamos una pieza no previamente pensada que es para poner una chumacera de pared en los perfiles de aluminio pero con los huecos para que pase el husillo y los tornillos y tuercas tanto para unir la chumacera con la pieza 3d, tanto como para unir la pieza 3d con los perfiles de aluminio.

![basechumacerax](assets/img/CNC/basechumacerabajo.jpeg)

- Diseñamos otra pieza para unir al motor con los perfiles de aluminio (eso también incluye espacios para tornillos, tuercas y que se pueda deslizar por el perfil de aluminio), esto tanbién sirve para que al deslizarse por el perfil de aluminio sirva de guía para el movimiento del eje Y y no tengamos que poner los soportes, la varillas y una pieza que sirvan de guía lineal.

![basemotory](assets/img/CNC/basemotroarriba.jpeg)

- Para acabar con las piezas para los motores también esta la pieza que hicimos para que el motor se moviera a lo largo del perfil y que sirviera para el eje Z, es decir, que se pueda mover la pieza del porta-lápiz, este motor tendrá el engrane para el sistema piñón-cremallera.

![diseñoejez](assets/img/CNC/estruicturaejezdiseño.png

![motorejez](assets/img/CNC/estructuraejez.jpeg)

- El engrane para el eje Z de tipo piñón-cremallera, que está unido al motor y que con ayuda de la cremallera del porta-láiz hará el eje Z.

![engrane](assets/img/CNC/engrane.jpeg)

- Otra pieza importante es el porta-lápiz que en la parte posterior cuenta con el sistema de cremallera para que pase el engrane, y tmabién cuenta con el espacio para poner el lápiz.

![portalapiz](assets/img/CNC/portalapizenfrente.jpeg)

![portalapiz](assets/img/CNC/portalapizatras.jpeg)

- Al ser doble sistema de husillo también necesitábamos diseñar una pieza para poner la chumacera de pared en el perfil de aluminio de arriba.

![diseñochumaceraarriba](assets/img/CNC/basemotorarribadiseño.png)

![basechumaceraarriba](assets/img/CNC/basechumaceraarriba.jpeg)


## Galería

![fotogeneralcnc2](assets/img/CNC/fotogeneralcnc2.jpeg)
