---
layout: default
title: "Semana 1: Portafolio web"
nav_order: 2
---

# Semana 1: Portafolio web

## 1) Crear la cuenta

Primero nos vamos a la página principal de github en la cual tendrás que poner tu correo y contraseña junto con otros pasos para veirficar tu ceunta

## 2) Crear el archivo

1.- Primero tuve que abrir el siguiente enlace e iniciar sesión en mi cuenta para poder cear el archivo

https://github.com/HuberGiron/portafolio-just-the-docs

2.- Después nos vamos al apartado que dice **<>Code**, luego le damos click en donde dice **fork** donde tendrás que introducir tu isuario (el owner) y el nombre del respositorio, ambos datos son importantes que los sepas bien para futuros pasos, y por último le das click en **create fork**.

## 3) Abrir el Codespace 

- Ir a la página principal
- Abir el menu de la derecha y seleccionar tu usuario (la opción de hasta abajo)
- Asegurarte que en la barra superior estes en el apartado de <>Code
- Dar lcick en el botón verde de <>Code (uno esta en la barra superior y este está un poco mas al centro de la pantalla)
- Te abrirá un mini menu desplegable el cual en la parte superior tiene dos apartados, que son local y codespaces, seleccionas codespaces, y luego le das al botón de create codespace 

## 4) Configurar el Codespace

Este paso es muy imortante ya que de realizarse mal tendrás que borrar el archivo y teneer que hacer todo el rpoceso de crear el archivo nuevamente, para eso tiene que abrir el buscador e introducir "_config.yml" y vas a ver una parte del códigp de la página en la cual se vera de la siguiente manera.

```yml
url: "https://TU_USUARIO.github.io"
baseurl: "/TU_REPO"
```

- En esta parte tienes que poner exactamente tu nombre de usuario sin boorar nada antes de la doble barra, y tampoco borrando lo que hay a partir del .github
- en donde dice "TU_REPO" solo borra esa parte y ramplázalo por el nombre del repositorio que le pusiste antes, para estos dos pasos era importante lo que te mencioné antes 

## 5) Guardar Tus Cambios 

1.- Para esto primero tendrás que hacer un cambio al archivo, intenta bque sea algo muy sencillo como crear una nueva carpeta o borrar un comnetario en el código 
2:- Después te vas al ícono que son tres círculos huecos unids por un palito
3.- Una vez ahí tienes que ponerle un comentario para identificar que cambios hiciste en ese momento ya que si llegas a necesitar retroceder a una versión más antigua de tu página podrás saber hasta que cambios queires llegar y poder corregir cualquier cosa que necesites o simplemnete para "retroceder en el tiempo".
4.- Una vez que pones tu comnetario le das al botón de color que dice **Confirmación o Summit**, una vez hehco esto tendrás que esperar un poco a que se guarden los cambios, un aproximadamnete un minuto para que los cambios se vean reflejados en tu página web

## 6) obtener la URL

- Cierra tu codespace y regresa a la página principal, selecciona nuevamnete en el menú tu usuario.
- Una vez ahí, en la barra superior selecciona **settings**.
- Aparecerá un menú a la derecha con varias opciones, una de las de hasta abajo será **Pages**, selecciona esa.
- Una vez ahí busca el apartadp de **Build and deployment**, ahí tendras que configurar unas cosas-
- En el apartado "source" selecciona la opción "Deploy from a branch"
- Luego en el ícono rato que se parece a una h al revés, selecciona la opción **main**
- A continuación en el ícono del folder selecciona la opción de **/(root)**
- Después a la derecha de esos dos apartados selecciona **save***
- Por último vuelve al partado de tu barra supeior y selecciona el partado de <>Code nuevamente, busca el engrane de la pantalla a la derecha y rellena la casilla que dice **Use yoyurb GitHub Pages website** y dale al botón de color que dice **Save changes**. 