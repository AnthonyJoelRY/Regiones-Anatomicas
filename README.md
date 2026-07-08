# Subir un proyecto de Unity a un repositorio de GitHub YA EXISTENTE

Guía para el caso típico de XRLab: tienes una carpeta de proyecto Unity en tu PC y ya existe el repositorio vacío (o con README) en GitHub. Aquí lo conectas y subes todo el contenido.

## Paso 1: Ubícate en la carpeta del proyecto Unity

```bash
cd ruta/a/tu/ProyectoUnity
```

## Paso 2: Inicializa Git (si esta carpeta local aún no es un repo)

```bash
git init
```

## Paso 3: Configura Git LFS antes de agregar archivos

Los proyectos Unity suelen tener archivos grandes (.fbx, .obj, texturas, escenas). Configura LFS **antes** del primer `add`, o esos archivos quedarán mal versionados:

```bash
git lfs install
git lfs track "*.fbx" "*.obj" "*.psd" "*.png" "*.wav" "*.mp4" "*.unitypackage"
git add .gitattributes
```

## Paso 4: Agrega un .gitignore para Unity (si no lo tienes)

Evita subir carpetas generadas automáticamente:

```bash
echo "Library/
Temp/
Obj/
Build/
Builds/
Logs/
UserSettings/
.vs/
*.csproj
*.sln" > .gitignore
git add .gitignore
```

## Paso 5: Conecta con el repositorio existente en GitHub

```bash
git remote add origin https://github.com/USUARIO/NOMBRE_REPO.git
```

## Paso 6: Agrega, comitea y sube todo

```bash
git add .
git commit -m "Subida inicial del proyecto Unity"
git branch -M main
git push -u origin main
```

## Flujo normal para subidas posteriores (una vez ya conectado)

```bash
git add .
git commit -m "mensaje descriptivo del cambio"
git push
```
## Comandos útiles adicionales

### Verificar el remoto configurado
```bash
git remote -v
```

### Cambiar la URL del remoto (si ya existe "origin")
```bash
git remote set-url origin https://github.com/USUARIO/NOMBRE_REPO.git
```

### Ver el estado actual del repositorio
```bash
git status
```

### Ver el historial de commits
```bash
git log --oneline
```

## Notas

- Reemplaza `USUARIO` por tu usuario de GitHub (ej. `AnthonyJoelRY`) y `NOMBRE_REPO` por el nombre real del repositorio.
- Si el repositorio en GitHub ya tiene archivos (README, LICENSE, .gitignore) y tu carpeta local también tiene commits, puede que necesites:
  ```bash
  git pull origin main --allow-unrelated-histories
  ```
  antes de hacer `push`, para fusionar los historiales.
- Si usas SSH en lugar de HTTPS, la URL del remoto sería del tipo:
  ```
  git@github.com:USUARIO/NOMBRE_REPO.git
  ```
- Para proyectos con archivos grandes (.obj, .fbx, point clouds, etc.), recuerda configurar Git LFS antes de hacer el primer commit:
  ```bash
  git lfs install
  git lfs track "*.fbx" "*.obj"
  git add .gitattributes
  ```
