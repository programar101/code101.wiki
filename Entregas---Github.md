Las entregas van a ser todas en repositorios de GitHub, dentro de nuestra [organization](https://github.com/programar101).

## Crear y Clonar un repositorio

1. Creá un nuevo repositorio remoto en GitHub, dentro de la organization [(instrucciones)]((https://docs.github.com/en/get-started/quickstart/create-a-repo#create-a-repository)). Esto genera el repositorio en el servidor y hace que otrxs personas puedan acceder al mismo.
2. Clonar el repo a tu compu [(instrucciones)](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository-from-github/cloning-a-repository). Clonarlo significa copiar el contenido del repositorio remoto a tu computadora, y además linkearlos, para que cuando hagas cambios, `git` (el programa que corre en tu compu y que registra los cambios) sepa a dónde subirlos. En este caso el repositorio está vacío porque acabás de crearlo, pero si clonas otro proyecto, te va a venir con todos los archivos, ramas, historial, etc.
3. El repositorio que clonaste tiene una url, tipo `github.com/tuPerfil/nombreDelRepo`. `git` le asigna un "nombre" para hacerte la vida más facil, el nombre por default es `origin`
4. Una vez que el repo esté clonado, podés seguir trabajando desde la terminal, o usar gitkraken

## Trabajar con un repositorio pre-existente

1. Clonar el repo a tu compu [(instrucciones)](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository-from-github/cloning-a-repository). Clonarlo significa copiar el contenido del repositorio remoto a tu computadora, y además linkearlos, para que cuando hagas cambios, `git` (el programa que corre en tu compu y que registra los cambios) sepa a dónde subirlos. En este caso el repositorio está vacío porque acabás de crearlo, pero si clonas otro proyecto, te va a venir con todos los archivos, ramas, historial, etc.
2. Una vez que el repo esté clonado, podés seguir trabajando desde la terminal, o usar gitkraken

## Avanzar con tu proyecto

1. Siempre asegurate de tener la versión más reciente de los archivos, cuando estás trabajando en equipo o en varios dispositivos. Para sincronizar tu repositorio local con el remoto, ejecutá

```bash
# acordate que "origin" es el nombre del repo remoto
git pull
```

2. Crear los archivos necesarios para tu página y editarlos usando *vsCode*. Tené en cuenta que podés abrir cualquier archivo `.html` en tu navegador favorito para ver cómo está quedando - después de cáda cambio que hagas en el código, tenés que darle `Refresh` o `F5`.
3. Mientras trabajes en tu proyecto, lo mejor es ir haciendo `commits` frecuentemente. Para hacer un `commit`:

```bash
# navegar hasta la carpeta de tu proyecto - tiene una carpeta oculta llamada .git
cd <CARPETA_DE_PROYECTO>

# agregar los archivos a staging (el punto significa "todos los archivos de la carpeta")
git add .

# hacer un commit
git commit -m "<EL_NOMBRE_DEL_COMMIT>"
```

Cáda `commit` debería ser atómico, es decir que tenga sentido en sí mismo, y que agregue una funcionalidad/mejora completa. Los nombres de los commits suelen ser *add navbar*, *fix broken link to website*, etc.

## Pushear tus cambios

Cuando estés listx para entregas, o cuando estés terminando la jornada de codeo y quieras subir tus cambios al repo remoto, `pushea` tus cambios así:

```bash
# navegar hasta la carpeta de tu proyecto - tiene una carpeta oculta llamada .git
cd <CARPETA_DE_PROYECTO>

# Asegurate de tener todos los cambios commiteados. 
git status 
# te va a mostrar la lista de cambios no incluidos en ningún commit. Si quedan cosas pendientes, hace un commit como en el paso anterior.

# subí tus cambios al repositorio remoto
git push
```



### Tutoriales GitKraken

https://www.gitkraken.com/learn/git/tutorials