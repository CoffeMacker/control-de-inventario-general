# Control de Inventario con Python

Aplicación de escritorio desarrollada en **Python** utilizando **Tkinter** para la gestión básica de inventario. Permite agregar, modificar y eliminar productos, almacenando la información de forma persistente en un archivo JSON. Además, muestra el inventario actual en la terminal para facilitar su seguimiento. 

---

## 🚀 Características

- ✅ Agregar nuevos productos al inventario. 
- ✅ Modificar productos existentes mediante su ID. 
- ✅ Eliminar productos del inventario con confirmación previa. 
- ✅ Almacenamiento persistente mediante un archivo `inventario.json`. 
- ✅ Visualización del inventario actual en la terminal. 
- ✅ Interfaz gráfica sencilla e intuitiva desarrollada con Tkinter. 

---

## 🛠️ Tecnologías Utilizadas

- Python 3.x
- Tkinter
- JSON
- OS

Todas las dependencias utilizadas pertenecen a la biblioteca estándar de Python, por lo que no es necesario instalar paquetes adicionales. 

---

## 📂 Estructura del Proyecto

```text
├── main.py
├── inventario.json
└── README.md
```

---

## ⚙️ Instalación y Ejecución

1. Clona este repositorio:

```bash
git clone https://github.com/usuario/control-inventario.git
```

2. Accede al directorio del proyecto:

```bash
cd control-inventario
```

3. Ejecuta la aplicación:

```bash
python main.py
```

Al iniciar, el programa mostrará el inventario actual en la terminal y abrirá la interfaz gráfica para la gestión de productos. 

---

## 📋 Uso de la Aplicación

### Agregar un producto

1. Ingresa el nombre del producto.
2. Ingresa la cantidad.
3. Ingresa un ID único.
4. Haz clic en **Agregar**.

El producto se almacenará automáticamente en el inventario. 

### Modificar un producto

1. Introduce el ID del producto existente.
2. Especifica los nuevos datos.
3. Haz clic en **Modificar**.

Los cambios se guardarán inmediatamente en el archivo JSON. 

### Eliminar un producto

1. Introduce el ID del producto.
2. Haz clic en **Eliminar**.
3. Confirma la acción cuando se solicite.

El producto será eliminado del inventario. 

### Limpiar campos

Utiliza el botón **Limpiar campos** para borrar rápidamente los datos ingresados en el formulario. 

---

## 💾 Formato de Almacenamiento

Los datos se guardan en un archivo llamado `inventario.json` con una estructura similar a la siguiente:

```json
[
    {
        "nombre": "Teclado",
        "cantidad": "10",
        "id": "001"
    },
    {
        "nombre": "Mouse",
        "cantidad": "15",
        "id": "002"
    }
]
```

Cada producto cuenta con:

- **nombre**: nombre del artículo.
- **cantidad**: cantidad disponible.
- **id**: identificador único. 

---

## 🔧 Funciones Principales

| Función | Descripción |
|----------|-------------|
| `cargar_inventario()` | Carga el inventario desde el archivo JSON. |
| `guardar_inventario()` | Guarda los cambios en el archivo JSON. |
| `agregar_inventario()` | Agrega productos al inventario. |
| `modificar_inventario()` | Modifica productos existentes. |
| `eliminar_inventario()` | Elimina productos del inventario. |
| `mostrar_inventario_terminal()` | Muestra el inventario actual en la consola. |



---

## 🚧 Mejoras Futuras

- Implementar una tabla visual para visualizar el inventario.
- Agregar búsqueda por nombre o ID.
- Validar que la cantidad sea numérica.
- Exportar inventario a Excel o CSV.
- Incorporar categorías de productos.
- Generar reportes de inventario.

---

## 👨‍💻 Autor

**Gabriel Alarcón Pereira**. 

---

## 📄 Licencia MIT

MIT License

Copyright (c) 2025 Gabriel Alarcón Pereira

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
