# 🗺️ Roadmap SNA en Gephi

## 1️⃣ Nuevo Proyecto
- Abrir Gephi
- Click en **Nuevo Proyecto**

---

## 2️⃣ Importar Datos

### 📂 Archivo
- Importar hoja de cálculo
- Seleccionar `archivo.csv`

### ⚙️ Opciones Generales de CSV
- **Separador:** Coma
- **Importar como:** Tabla de aristas
- Click en **Siguiente**

### 🔧 Parámetros de Importación
- **Representación temporal:** Intervalo
- **Relation:** String
- **Weight:** Double
- Click en **Terminar**

### 📊 Informe de Importación
- **Tipo de grafo:** No dirigido
- **Estrategia para combinar aristas:** Suma
- Click en **Aceptar**

---

## 3️⃣ Ejecutar Estadísticas
Ir a **Estadísticas** y ejecutar:
- Grado medio
- Diámetro de la red

---

## 4️⃣ Distribución (Layout)

Ir a **Layout → ForceAtlas2** y habilitar:
- Evitar solapamiento
- Modo LinLog
- Disuadir Hubs

Ejecutar hasta estabilización visual.

---

## 5️⃣ Apariencia

### 🔵 Tamaño de Nodos
Ir a **Apariencia → Nodos → Tamaño → Ranking**

- **Atributo:** Grado
- **Tamaño mínimo:** 5
- **Tamaño máximo:** 20
- Aplicar

Repetir el proceso usando:
- **Atributo:** Betweenness

---

## 6️⃣ Etiquetas

Ir a **Etiquetas → Configurar**
- Habilitar **ID**
- Activar **Ocultar no seleccionado**

---

