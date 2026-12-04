---
layout: default
title: "Semana 9: Diseño 3D"
nav_order: 8
---

# Semana 9: Diseño 3D

En esta semana vimos el diseño de piezas en 3D. Aunque en Solid Works se puede diseñar en 3D solo lo habiamos utilizado para diseños 2D para la cortadora láser. En este clase vimos un poco de la variedad de immpresoras 3D y los filamentos que hay, aunque sin entrar en mucho detalle.

Para esta clase debemos imprimir 3 piezas, una que va a ser diseñada por nosotros en Solid Works, esta debe de contener mínimo una pieza móvil o que se pueda mover en general. Para que veamos la diferencia entre diferentes impresoras 3D esta pieza la debemos de imprimir en dos impresoras diferentes, de preferencia que tengan el amyor tiempo posible de diferencia que se crearon. 

En mi caso la pieza uqe diseñé yo (con mucha ayuda de Huber, gracias) fue una especie de rodamiento que contiene esferas en su interior capaces de moverse adentro de una especie de "dona" las cuales se empujan entre sí y de esa manera giran todas. A continuación fotos de los croquis:

![croquis1rodamiento](assets/img/diseño3d/croquis1.png)

![croquis2rodamiento](assets/img/diseño3d/croquis2.png)

![croquis3rodamiento](assets/img/diseño3d/croquis3.png)

![resfinaldiseño3d](assets/img/diseño3d/generaltrabajo3d.png)

En mi caso utilicé una Bambú X1-Carbon de hace aproximadamente un año que la compraron y dos desde que se creo ese modelo, por otro lado para la impresora vieja utlicé una Creality K2. Por último la tercera pieza solo tenía que ser una diseñada por IA. Dejo las fotos del trabajo y mis conclusiones.

- **1° Pieza**: La primera que fue en la Carbon X1 la verdad me impresionó, creo que tardó media hora más que la Creality pero la diferecia fue notable. La calidad de impresión y el detalle fueron altamente superiores. Tras quitar los soportes con cuidado funcionó y las bolitas se movieron.

![fotoimpresora1](assets/img/diseño3d/1impresoragit3d.jpeg)

![comparacion1](assets/img/diseño3d/fotorodamientoarriba.jpeg)

- **2° Pieza**: Aunque fue más rapida que la Carbon la principal diferencia es que con la Bambu mi diseño funcionó, en cambio con esta impresora fue muy dificil quitar los soportes, y no puso mucho grosor a la "dona" principal, lo que hizo que se rompiera. 

![fotoimpresora2](assets/img/diseño3d/2impresoragit3d.jpeg)

![comparacion2](assets/img/diseño3d/fotorodamientoslateral.jpeg)

- **3° Pieza**: Esta última pieza fue en mi opinión una decepción, ya que aunque le intenté dar todos los detalles posibles en el prompt a la IA aún así se quedó muy simple, considerando ejemplos que ví la verdad por eso considero que se quedo corto, pero tal vez lo limite demasiodo con el prompt. En mi caso utilicé Chat GPT, y aquí esta el prompt y las fotos del resultado.

```yml
Diseña una figura 3D imprimible de un **robot inspirado en la Reina (The Queen) del videojuego ARC Raiders**. Quiero que conserve su apariencia de máquina de combate futurista, con un cuerpo central robusto, blindaje mecánico, múltiples patas articuladas de apariencia arácnida y detalles tecnológicos en su estructura.

Simplifica el diseño para obtener una miniatura compacta, reconocible y visualmente atractiva. Utiliza relieves, paneles geométricos y diferentes niveles de profundidad para distinguir los componentes mecánicos, sin depender de pintura, texturas o cambios de filamento.

La figura completa debe medir como máximo **45 mm de ancho × 45 mm de fondo × 35 mm de alto**.

Considera los siguientes requisitos de fabricación:

- Modelar todo como un solo sólido, sin piezas móviles ni ensamblajes.
- Diseñar la figura para impresión FDM en PLA con boquilla de 0.4 mm.
- Mantener las patas suficientemente gruesas y resistentes.
- Asegurar que todas las patas estén en contacto con la superficie de impresión y tengan extremos planos.
- Reducir los voladizos y evitar elementos suspendidos que requieran soportes.
- Representar los componentes mecánicos mediante relieves y formas geométricas simplificadas.
- Evitar cables, antenas y elementos demasiado delgados o frágiles.
- Garantizar que la figura se vea atractiva al imprimirse en un solo color.
- Optimizar la geometría para reducir el tiempo de impresión y el consumo de material.
- Verificar que la malla sea cerrada y no presente errores geométricos.

Genera un **archivo STL listo para importar al laminador** y un archivo editable del modelo.

Documenta el diseño por etapas:

1. Cuerpo central y estructura principal.
2. Blindaje y paneles exteriores.
3. Patas y articulaciones mecánicas fijas.
4. Sensores y detalles tecnológicos.
5. Integración y figura completa.

Incluye una vista de cada etapa para que pueda poner en el portafolio **una explicación breve seguida de su imagen**.

Termina con una vista de tres cuartos del diseño final, reporta sus dimensiones exactas en milímetros y recomienda parámetros de laminación para conseguir una impresión rápida, resistente y de buena calidad visual. Prioriza la facilidad de fabricación sin perder la estética característica de la Reina de ARC Raiders.
```

![fotoaraña](assets/img/diseño3d/arañarobotica.jpeg)