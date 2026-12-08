# Guia de comandos Git

## Configuracion inicial
- `git config --global user.name "Nombre"`: configura el nombre del usuario.
- `git config --global user.email "correo"`: configura el correo electronico.
- `git config --global --list`: muestra la configuracion.

## Crear y consultar repositorios
- `git init`: inicia un repositorio.
- `git status`: muestra el estado de los archivos.
- `git log`: muestra el historial de cambios.
- `git log --oneline`: muestra el historial de forma resumida.

## Guardar cambios
- `git add .`: prepara todos los archivos modificados.
- `git add archivo`: prepara un archivo especifico.
- `git commit -m "mensaje"`: guarda los cambios en el historial.

## Trabajar con ramas
- `git branch`: muestra las ramas.
- `git switch nombre-rama`: cambia de rama.
- `git switch -c nombre-rama`: crea una rama y cambia a ella.
- `git merge nombre-rama`: integra los cambios de una rama.

## Conectar con GitHub
- `git remote add origin URL`: conecta el repositorio local con GitHub.
- `git remote -v`: muestra el repositorio remoto.
- `git push origin main`: envia los cambios a GitHub.
- `git pull origin main`: descarga e integra los cambios de GitHub.
- `git clone URL`: copia un repositorio remoto a la computadora.

## Importancia de Git
Git permite registrar los cambios realizados en un proyecto, mantener un historial de versiones y trabajar de manera organizada. GitHub permite alojar esos repositorios en internet y facilitar la colaboracion.