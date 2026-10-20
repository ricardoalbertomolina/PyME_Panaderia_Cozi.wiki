# Minuta de Reunión - 19/10/2026

**Fecha y Hora:** 19 de Octubre de 2026, 19:00 hs  
**Modalidad:** Virtual (Plataforma ISPC)  
**Participantes:**  
*   Docente Florencia Maria Garcia Zavia  
*   Docente Enzo Eduardo Bruno  
*   Equipo: Panaderia_Cozi 
  

Coordinador: 
Modelo de datos:  Miranda Nicolas
Interfaz: Puntano Ezequiel
Acceso a datos: 
Validaciones: Tula Emiliano
Documentación y pruebas: Molina Ricardo

---

## 📌 Resumen de la Reunión
Se llevó a cabo la revisión del estado actual del software. Los docentes (en el rol de clientes/evaluadores) compartieron observaciones y sugirieron una serie de modificaciones, mejoras técnicas y de accesibilidad. Las solicitudes se han ordenado de mayor a menor prioridad para su posterior planificación y desarrollo.

## 📋 Lista de Cambios y Mejoras Solicitadas

### 🔴 Prioridad Alta (Técnico y Modelado)
1. **Tipo de dato en Stock:** Modificar el tipo de dato actual para el campo `stock` de modo que permita almacenar **números reales** (decimales), adaptándose a productos que no se contabilizan únicamente en unidades enteras.
2. **Entidad Categoría:** Diseñar, normalizar e implementar la nueva entidad `Categoria` en la base de datos y en la lógica del negocio para clasificar los registros adecuadamente.

### 🟡 Prioridad Media (Lógica y UX)
3. **Borrado Lógico (Llaves Foráneas):** Verificar el comportamiento del sistema al eliminar un registro con dependencias foráneas. Se solicitó implementar un **borrado lógico** (hacerlo invisible en la tabla de visualización/interfaz del usuario) en lugar de un borrado físico que pueda romper la integridad de los datos.
4. **Formato de Texto y Fechas:** Optimizar la legibilidad del sistema mejorando los formatos de visualización de las fechas y ajustando el tamaño del texto general.

### 🟢 Prioridad Baja (Ayuda y Accesibilidad)
5. **Módulo de Ayuda:** Proponer y diseñar una sección o guía de ayuda orientada al usuario final para explicar el correcto uso y funcionamiento del programa.
6. **Accesibilidad Visual:** Implementar características de accesibilidad que permitan al usuario cambiar la paleta de colores (o usar colores más agradables a la vista) y modificar el tamaño de la tipografía.

---

## 🚀 Próximos Pasos (Action Items)
- [ ] Crear los *Issues* individuales en GitHub para cada uno de los 6 puntos.
- [ ] Modificar el esquema de la base de datos para la entidad Categoría y el tipo de dato de Stock.
- [ ] Diseñar la lógica del borrado lógico en la vista correspondiente.
