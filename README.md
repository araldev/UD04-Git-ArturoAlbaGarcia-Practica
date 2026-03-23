# Actividad Práctica 4.1 - Primer Repositorio Git

Este repositorio contiene la resolución de la práctica de introducción a Git y GitHub, donde se demuestra el flujo de trabajo básico: inicialización, commits, vinculación remota y sincronización.

## 📋 Información del Alumno

- **Nombre:** Arturo Alba García
- **Centro:** CESUR
- **Módulo:** Entornos de Desarrollo

---

## 🛠️ Pasos Realizados

### 1. Configuración Inicial

Se ha creado una cuenta en GitHub y se ha configurado el repositorio remoto con el nombre: `UD04-git-ArturoAlbaGarcia`.

### 2. Flujo de Trabajo Local

En el entorno local, se ejecutaron los siguientes comandos para iniciar el proyecto:

- `git init`: Para inicializar el repositorio.
- `git add .`: Para preparar los archivos `README.md` y `registro.txt`.
- `git commit -m "Commit 1: inicio"`: Para registrar la primera versión.

### 3. Sincronización Remota

Para vincular el repositorio local con GitHub y subir los cambios:

1.  Vincular: `git remote add origin https://github.com/araldev/UD04-Git-ArturoAlbaGarcia-Practica.git`
2.  Subir: `git push -u origin main`

### 4. Pruebas de Simulación

- **Cambio Externo:** Se editó el archivo `registro.txt` directamente en GitHub para simular el trabajo de un tercero.
- **Sincronización:** Se utilizó `git pull` para traer esos cambios al PC local.
- **Limpieza:** Se probó el comando `git clean -f` para eliminar archivos "untracked" (no rastreados), como el archivo de prueba `basura.txt`.

---

## 🔍 Comandos de Verificación Utilizados

Para asegurar la integridad del historial, se emplearon:

- `git status`: Para ver el estado de los archivos.
- `git log --oneline`: Para visualizar el historial de commits de forma resumida.

---

© 2026 - Ciclo Formativo de Grado Superior
