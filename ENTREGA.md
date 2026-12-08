# ENTREGA - Trabajo Practico Integrador

## Datos de la participante
- Nombre y apellido: Julieta Ferreyra
- Curso: INTRODUCCION A GIT Y GITHUB PARA LA GESTION DE PROYECTOS VIRTUAL 
- Fecha: 07/12/2026
- Institucion: NODO tecnologico 
## Proyecto
Guia basica de Git, GitHub y Desarrollo de Software.

## Repositorio de GitHub
https://github.com/fjulieta616/tp-integrador-git-ferreyra-julieta

## Issue
https://github.com/fjulieta616/tp-integrador-git-ferreyra-julieta/issues/1

## Pull Request
https://github.com/fjulieta616/tp-integrador-git-ferreyra-julieta/pull/2


## Comandos utilizados

Durante el trabajo se utilizaron los siguientes comandos:

- `pwd`: muestra la ubicacion actual.
- `ls`: muestra los archivos y carpetas.
- `cd`: permite cambiar de directorio.
- `mkdir`: crea carpetas.
- `touch`: crea archivos.
- `git init`: inicia un repositorio Git.
- `git status`: muestra el estado de los archivos.
- `git add`: prepara los archivos para guardar los cambios.
- `git commit`: registra los cambios en el historial.
- `git log` y `git log --oneline`: muestran el historial de commits.
- `git reset`: permite quitar archivos del area de preparacion sin borrar sus modificaciones.
- `git branch`: permite consultar las ramas.
- `git switch`: permite cambiar de rama.
- `git checkout`: tambien permite cambiar de rama y, segun su uso, recuperar versiones de archivos.
- `git remote add origin`: conecta el repositorio local con GitHub.
- `git remote -v`: muestra las direcciones remotas.
- `git push`: envia los cambios a GitHub.
- `git pull`: descarga e integra los cambios del repositorio remoto.
- `git clone`: crea una copia local de un repositorio remoto.
- `git merge`: integra los cambios de una rama en otra.

## Descripcion del proceso

Primero se creo una carpeta para el proyecto en la computadora y se inicio un repositorio local utilizando Git. Luego se configuraron los datos de la participante y se crearon los archivos y carpetas necesarios.

Se desarrollo una guia introductoria sobre Git, GitHub y desarrollo de software. Se realizaron diferentes commits para registrar los avances del proyecto.

Tambien se creo la rama `mejora-readme`, donde se amplio la informacion del archivo README.md. Posteriormente se creo un Pull Request para solicitar la integracion de esos cambios a la rama principal `main`. El Pull Request fue revisado y fusionado correctamente.

Se creo un Issue para registrar las tareas de mejora de la documentacion.

Ademas, se conecto el repositorio local con GitHub, se realizaron operaciones de push y pull y se clono el repositorio en otra carpeta de la computadora. Finalmente, se comprobo su estado utilizando `git status`.

La integracion de los cambios se realizo mediante un Pull Request en GitHub. Una vez revisado, se fusiono la rama `mejora-readme` con la rama principal `main`. Esta operacion quedo registrada en el historial mediante un commit de merge. No se ejecuto el comando `git merge` directamente desde la terminal.

## Uso de git reset, git switch y git checkout

Se utilizo `git reset README.md` para quitar el archivo README.md del area de preparacion, sin eliminar sus modificaciones.

Se utilizo `git switch` para cambiar entre la rama principal `main` y la rama de trabajo `mejora-readme`.

El comando `git checkout` tambien permite cambiar de rama y puede utilizarse para recuperar versiones anteriores de archivos.

## Problemas encontrados y soluciones

Durante el trabajo se cometieron algunos errores al escribir comandos, como escribir incorrectamente el nombre del repositorio remoto. Se solucionaron corrigiendo la escritura del comando.

Tambien se comprobo el estado del repositorio varias veces con `git status` para verificar que los cambios estuvieran correctamente guardados y sincronizados.

## Reflexion final

Este trabajo me permitio aprender a utilizar Git y GitHub para organizar proyectos, registrar modificaciones y trabajar con diferentes ramas.

Tambien pude practicar la creacion de repositorios, commits, Issues, Pull Requests y la clonacion de proyectos.

Comprendi la importancia del control de versiones para mantener un historial de trabajo ordenado y facilitar el desarrollo de software.