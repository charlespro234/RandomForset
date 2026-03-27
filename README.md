# 🎓 Dataset Sintético – Deserción Estudiantil
**Actividad I – Supervised vs Unsupervised Learning**
Universidad de la Costa | Data Mining

---

## 📋 Descripción
Dataset sintético con **600 registros** generado en Python para simular
el problema de predicción de deserción estudiantil en el primer año académico.

---

## 📊 Variables

| Variable | Tipo | Rango / Categorías | Descripción |
|---|---|---|---|
| edad | Numérico | 16 – 30 | Edad del estudiante |
| genero | Categórico | Masculino, Femenino, Otro | Género |
| ciudad_origen | Categórico | Barranquilla, Bogotá, Medellín, Cartagena, Otra | Ciudad de procedencia |
| promedio_bachillerato | Numérico | 0.0 – 5.0 | Promedio de bachillerato |
| puntaje_admision | Numérico | 10 – 100 (outliers hasta 120) | Puntaje prueba de admisión |
| promedio_primer_sem | Numérico | 0.0 – 5.0 (outliers hasta 0.5) | Promedio primer semestre |
| nivel_socioeconomico | Categórico | Estrato 1 – 5 | Nivel socioeconómico |
| beca | Categórico | Sí, No | ¿Tiene beca? |
| prestamo | Categórico | Sí, No | ¿Tiene préstamo educativo? |
| apoyo_financiero | Categórico | Ninguno, Parcial, Completo | Tipo de apoyo financiero |
| **desercion** | **Categórico** | **Sí, No** | **Variable objetivo** |

---

## ⚠️ Introducción de Nulos y Outliers

**Valores nulos (~8% por variable numérica):**
Se seleccionaron índices aleatorios en las columnas `edad`,
`promedio_bachillerato`, `puntaje_admision` y `promedio_primer_sem`
y se asignó `NaN` para simular datos faltantes reales.

**Outliers (~3% del dataset):**
- *Outliers bajos*: `promedio_primer_sem` entre 0.0 y 0.5
  (errores de registro o casos extremos).
- *Outliers altos*: `puntaje_admision` entre 95 y 120
  (valores fuera del rango esperado 10-100).

---

## 🤖 Modelo seleccionado: Random Forest
Clasificación supervisada — predice si un estudiante desertará (Sí/No).
