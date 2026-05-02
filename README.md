# Where Cats Wait - Proyecto Unity 3D (URP)

---

# 1. Guía de Configuración Inicial del Entorno de Trabajo

Antes de comenzar a trabajar en el proyecto, es imprescindible configurar correctamente el entorno. Esto incluye tanto la configuración del editor de Unity como la instalación y uso de Git LFS.

---

## 1.1. Configuración Unity (OBLIGATORIO)

Antes de realizar cualquier cambio en el proyecto, configura el editor de Unity correctamente.

### 🔧 Ajustes necesarios

En Unity asegúrate de que tienes bien esta configuración (normalmente viene de caja en versiones 6000.3.6f1):

**Edit → Project Settings → Editor**

Configurar:

- **Asset Serialization → Force Text**

---

### 📦 ¿Por qué es importante?

#### ✔️ Force Text

Hace que los archivos del proyecto (escenas, prefabs, etc.) se guarden en formato texto en lugar de binario.

**Ventajas:**
- Permite a Git detectar cambios (diffs)
- Facilita merges entre ramas
- Reduce conflictos difíciles de resolver

**Problemas si NO se activa:**
- Archivos binarios imposibles de comparar
- Conflictos que obligan a sobrescribir trabajo de otros

---

## 1.2. Uso de Git LFS (Large File Storage)

Este proyecto utiliza Git LFS para gestionar archivos grandes (modelos, texturas, audio, etc.).

---

### 🚀 Instalación

#### 1.2.1. Instalar Git LFS

Descargar desde:  
https://git-lfs.com/

O usar terminal:

```bash
git lfs install
```

---

#### 1.2.2. Contenido de .gitattributes para Git LFS y CRLF/LF

Los ficheros configurados para el uso de Git LFS se encuentran definidos en `.gitattributes`

```bash
$ cat .gitattributes
*.png filter=lfs diff=lfs merge=lfs -text
*.jpg filter=lfs diff=lfs merge=lfs -text
*.jpeg filter=lfs diff=lfs merge=lfs -text
*.fbx filter=lfs diff=lfs merge=lfs -text
*.wav filter=lfs diff=lfs merge=lfs -text
*.mp3 filter=lfs diff=lfs merge=lfs -text
*.psd filter=lfs diff=lfs merge=lfs -text
*.tga filter=lfs diff=lfs merge=lfs -text
*.tif filter=lfs diff=lfs merge=lfs -text
*.tiff filter=lfs diff=lfs merge=lfs -text
*.exr filter=lfs diff=lfs merge=lfs -text
*.hdr filter=lfs diff=lfs merge=lfs -text
*.blend filter=lfs diff=lfs merge=lfs -text
*.obj filter=lfs diff=lfs merge=lfs -text
*.ogg filter=lfs diff=lfs merge=lfs -text
*.mp4 filter=lfs diff=lfs merge=lfs -text
*.mov filter=lfs diff=lfs merge=lfs -text
*.ttf filter=lfs diff=lfs merge=lfs -text
*.otf filter=lfs diff=lfs merge=lfs -text
*.unitypackage filter=lfs diff=lfs merge=lfs -text
*.zip filter=lfs diff=lfs merge=lfs -text
*.rar filter=lfs diff=lfs merge=lfs -text
*.7z filter=lfs diff=lfs merge=lfs -text
*.glb filter=lfs diff=lfs merge=lfs -text
*.gltf filter=lfs diff=lfs merge=lfs -text
*.aac filter=lfs diff=lfs merge=lfs -text

* text=auto
```

#### 📌 ¿Qué significa `* text=auto`?

Esta configuración indica a Git que gestione automáticamente los finales de línea de los archivos de texto.

- En el repositorio: se guardan en formato **LF** (Unix)
- En cada sistema local:
  - Windows → **CRLF**
  - Linux/macOS → **LF**

---

##### ✅ Ventajas

- Evita cambios falsos en archivos (diffs innecesarios)
- Reduce conflictos entre miembros del equipo con distintos sistemas operativos
- Mantiene el repositorio consistente y limpio
- Es el comportamiento recomendado en proyectos colaborativos

---

##### ⚠️ Importante

- No afecta a archivos binarios (como imágenes, modelos 3D, audio, etc.)
- Funciona junto con Git LFS sin interferencias
- No requiere configuración adicional si ya está definido en `.gitattributes`

---

##### 🧠 Resumen

Esta línea asegura que todos los miembros del equipo trabajen con los archivos correctamente, independientemente del sistema operativo que utilicen.
