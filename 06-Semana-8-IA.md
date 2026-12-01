---
layout: default
title: "Semana 8: Inteligencia Artificial"
nav_order: 7
---

# Semana 8 Inteligencia Artificial

Esta semana vimos tanto los usos que le podemos dar a la inteligencia artificial como la manera responsable de usarla. A continuación está un videojuego hecho con ia bajo ciertos prompts que hice (fueron varios y por eso solo enexe uno que englobo todo), use ChatGPT y le pedí que fuera en html.

El prompt resumido fue:
```yml

proyecto:
  nombre: "El Eco del Dragón"
  tipo: "Minijuego web"
  descripcion: >
    Desarrollo de un minijuego funcional de aventura y exploración,
    protagonizado por un pequeño dragón llamado Nox. El jugador debe
    explorar un bosque, recolectar cinco llamas mágicas y llegar a un
    santuario antiguo para completar el desafío.

  objetivo:
    principal: >
      Crear una experiencia interactiva y jugable directamente desde
      un navegador web, utilizando HTML, CSS y JavaScript.
    academico: >
      Demostrar la aplicación de tecnologías web en el desarrollo
      de un videojuego sencillo, funcional y organizado.

  prompt:
    rol: >
      Actúa como desarrollador web especializado en videojuegos
      sencillos con HTML, CSS y JavaScript. Desarrolla un minijuego
      funcional, con código organizado, comprensible y fácil de mantener.

    concepto:
      protagonista:
        nombre: "Nox"
        tipo: "Dragón"
        apariencia:
          - "Escamas negras"
          - "Ojos verdes"
          - "Cuatro patas"
          - "Dos alas"
          - "Cola"
        descripcion: >
          Pequeño dragón que el jugador controla durante la aventura.
          Su diseño debe ser sencillo, reconocible y coherente con
          una ambientación de fantasía.

      escenario:
        nombre: "Bosque misterioso"
        ambientacion: "Fantasía y aventura"
        elementos:
          - "Árboles"
          - "Vegetación"
          - "Suelo de bosque"
          - "Caminos transitables"
          - "Santuario antiguo"
          - "Cinco llamas mágicas"

      mision: >
        Explorar el bosque, encontrar y recolectar las cinco llamas
        mágicas distribuidas por el escenario y llegar al santuario
        antiguo para completar el desafío.

    mecanicas:
      movimiento:
        descripcion: >
          Permitir que el jugador controle a Nox mediante el teclado.
        controles:
          - "Flechas de dirección"
          - "WASD"
        requisitos:
          - "Movimiento fluido"
          - "Detección de entradas del teclado"
          - "Límites de desplazamiento dentro del escenario"
          - "Evitar que el personaje salga del mapa"

      recoleccion:
        objeto: "Llamas mágicas"
        cantidad: 5
        requisitos:
          - "Distribuir cinco llamas por el escenario"
          - "Detectar colisiones entre Nox y las llamas"
          - "Eliminar visualmente las llamas recolectadas"
          - "Actualizar el contador de objetos obtenidos"

      santuario:
        nombre: "Santuario antiguo"
        requisitos:
          - "Ubicar el santuario dentro del escenario"
          - "Detectar cuando Nox se aproxima"
          - "Comprobar que se hayan recolectado las cinco llamas"
          - "Mostrar un mensaje si todavía faltan objetos"

      victoria:
        condicion: >
          El jugador debe recolectar las cinco llamas mágicas
          y llegar al santuario antiguo.
        resultado: >
          Mostrar un mensaje o pantalla de victoria que indique
          que el minijuego ha sido completado.

    interfaz:
      elementos:
        - "Título del minijuego"
        - "Contador de llamas recolectadas"
        - "Indicaciones de los controles"
        - "Mensajes de interacción"
        - "Aviso de victoria"
      requisitos:
        - "Diseño sencillo"
        - "Información fácil de comprender"
        - "No obstaculizar la visualización del escenario"

    diseno_visual:
      estilo: "Fantasía y aventura"
      inspiracion: "Videojuegos clásicos de exploración"
      caracteristicas:
        - "Colores oscuros y naturales para el bosque"
        - "Elementos visuales fácilmente reconocibles"
        - "Llamas mágicas que destaquen sobre el escenario"
        - "Santuario visualmente identificable"
        - "Interfaz ordenada y sencilla"
      restricciones:
        - "No utilizar gráficos tridimensionales"
        - "Priorizar la claridad visual"
        - "Mantener coherencia entre los elementos gráficos"

    tecnologias:
      html:
        funcion: "Estructura del videojuego"
      css:
        funcion: "Estilos, distribución y presentación visual"
      javascript:
        funcion: "Movimiento, colisiones, recolección y lógica del juego"

    estructura_archivos:
      - "juego.html"
      - "juego.css"
      - "juego.js"

    requisitos_tecnicos:
      - "Mantener separados HTML, CSS y JavaScript"
      - "Organizar el código de manera comprensible"
      - "Utilizar funciones claras y reutilizables cuando sea conveniente"
      - "Permitir la ejecución desde un navegador web moderno"
      - "No requerir bases de datos ni servicios externos"

    pruebas_funcionales:
      - "El juego carga correctamente"
      - "Nox puede desplazarse mediante el teclado"
      - "El personaje permanece dentro de los límites del escenario"
      - "Las cinco llamas pueden recolectarse"
      - "El contador se actualiza correctamente"
      - "Las llamas desaparecen al ser recolectadas"
      - "El santuario comprueba los objetos obtenidos"
      - "La condición de victoria funciona correctamente"

    alcance:
      tipo: "Prototipo introductorio"
      incluye:
        - "Exploración de un bosque"
        - "Movimiento del protagonista"
        - "Recolección de objetos"
        - "Contador de progreso"
        - "Interacción con un santuario"
        - "Condición de victoria"
      excluye:
        - "Historia completa del videojuego"
        - "Múltiples regiones"
        - "Sistema de capítulos"
        - "Enemigos avanzados"
        - "Transformaciones de Nox"
        - "Sistema de progresión avanzado"

    resultado_esperado: >
      Un minijuego web funcional en el que el jugador controle a Nox,
      explore un bosque, recolecte cinco llamas mágicas y llegue a un
      santuario antiguo para completar la aventura. El proyecto debe
      ser sencillo, jugable, visualmente coherente y estar desarrollado
      mediante HTML, CSS y JavaScript.

  aclaracion:
    estado: >
      Este documento describe el alcance y las características
      solicitadas para el prototipo funcional, no el videojuego completo.
    finalidad: "Documentación académica del uso de inteligencia artificial."

```


<section id="el-eco-del-dragon">

  <h2>El Eco del Dragón: La Última Llama</h2>

  <p>
    Un videojuego de fantasía oscura desarrollado
    con HTML, CSS y JavaScript.
  </p>

  <iframe
    src="{{ '/juegos/el-eco-del-dragon/juego.html' | relative_url }}"
    width="100%"
    height="600"
    style="border: 2px solid #303a2c; border-radius: 8px;"
    title="El Eco del Dragón: La Última Llama"
    loading="lazy">
  </iframe>

</section>

El juego trata de un dragón llamado Nox, el cual busca restaurar el equilibrio del bosque, busca las cinco llamas antiguas en el bosque y regresalas al santurio. Con algo de suerte el snautrio podría despertar y restaurar a su vieja gloria el bosque que era antes. 

