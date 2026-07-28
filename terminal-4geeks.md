# Machete de Terminal (CLI) — 4Geeks Academy

La **terminal** (o CLI: *Command Line Interface*) es una interfaz basada en texto que te permite interactuar directamente con el sistema operativo sin usar el ratón ni la interfaz gráfica. Como desarrollador, usar la terminal te dará mayor velocidad, control sobre entornos de servidor y acceso directo a herramientas de desarrollo.

---

## 🚀 Los 20 Comandos de Uso Diario

### 📍 Navegación y Ubicación
| Comando | Descripción | Ejemplo de Uso |
| :--- | :--- | :--- |
| `pwd` | Muestra la ruta absoluta del directorio actual (*Print Working Directory*). | `pwd` |
| `ls` | Lista los archivos y carpetas del directorio actual. | `ls -la` (muestra ocultos y detalles) |
| `cd` | Cambia de directorio. | `cd ..` (sube un nivel) \| `cd ~` (carpeta personal) |

### 📁 Gestión de Archivos y Directorios
| Comando | Descripción | Ejemplo de Uso |
| :--- | :--- | :--- |
| `mkdir` | Crea un nuevo directorio. | `mkdir -p proyecto/src` (crea la ruta completa) |
| `touch` | Crea un archivo vacío o actualiza la fecha de modificación. | `touch index.js .env` |
| `cp` | Copia archivos o directorios. | `cp -r carpeta_origen carpeta_destino` |
| `mv` | Mueve o renombra un archivo o directorio. | `mv app.js server.js` |
| `rm` | Elimina archivos o directorios. | `rm -rf nodo_modules` (fuerza eliminación recursiva) |

### 👁️ Visualización y Edición de Archivos
| Comando | Descripción | Ejemplo de Uso |
| :--- | :--- | :--- |
| `cat` | Muestra todo el contenido de un archivo en pantalla. | `cat package.json` |
| `less` | Visualiza archivos extensos con navegación paginada (`q` para salir). | `less access.log` |
| `head` / `tail` | Muestra las primeras (`head`) o últimas (`tail`) líneas de un archivo. | `tail -f server.log` (monitorea logs en vivo) |
| `nano` | Editor de texto rápido dentro de la terminal. | `nano .env` |

### 🔍 Búsqueda y Filtrado
| Comando | Descripción | Ejemplo de Uso |
| :--- | :--- | :--- |
| `grep` | Busca texto o patrones específicos dentro de un archivo. | `grep "PORT" .env` |
| `find` | Busca archivos por nombre dentro del sistema. | `find . -name "*.js"` |

### 🔑 Permisos y Variables de Entorno
| Comando | Descripción | Ejemplo de Uso |
| :--- | :--- | :--- |
| `chmod` | Cambia los permisos de lectura, escritura o ejecución. | `chmod +x build.sh` |
| `sudo` | Ejecuta un comando con privilegios de administrador (*root*). | `sudo apt update` |
| `export` / `echo` | Define e imprime variables de entorno en la terminal. | `export PORT=3000` \| `echo $PORT` |

### ⚙️ Procesos y Historial
| Comando | Descripción | Ejemplo de Uso |
| :--- | :--- | :--- |
| `ps aux` / `top` | Visualiza la lista de procesos activos y el consumo de recursos. | `ps aux \| grep node` |
| `kill` | Detiene un proceso en ejecución mediante su PID. | `kill -9 1234` |
| `clear` / `history` | Limpia la pantalla / Muestra el historial de comandos usados. | `history \| grep git` |

---

## 💡 Atajos de Teclado Imprescindibles
- `Tab`: Autocompleta nombres de archivos y rutas.
- `Ctrl + C`: Interrumpe y detiene el proceso actual.
- `Ctrl + L`: Limpia la pantalla (equivalente a `clear`).
- `Flecha Arriba / Abajo`: Navega por el historial de comandos anteriores.
