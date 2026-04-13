# 🏥 Análisis de Inasistencias a Citas Médicas

> Proyecto de Storytelling y Visualización de Datos — Dashboard interactivo en Power BI para identificar los factores asociados con la inasistencia de pacientes a citas médicas.

---

## 📋 Contexto del Proyecto

Una red de centros médicos ambulatorios enfrenta un problema operativo recurrente: **1 de cada 5 citas médicas programadas no se cumple**. Este fenómeno, conocido como *no-show*, genera pérdida de tiempo médico, disminución en la eficiencia del sistema de citas y aumento en los tiempos de espera para otros pacientes.

Este proyecto analiza más de **110,000 citas reales** para identificar los patrones que explican la inasistencia y proponer estrategias basadas en datos para reducirla.

---

## 🎯 Pregunta de Investigación

> ¿Qué factores están asociados con la inasistencia de pacientes a citas médicas?

### Preguntas específicas
- ¿El tiempo entre la programación y la cita influye en la probabilidad de inasistencia?
- ¿Los recordatorios por SMS están asociados con una mayor tasa de asistencia?
- ¿Qué características demográficas están asociadas con mayor probabilidad de faltar?
- ¿Existen zonas geográficas con mayores tasas de inasistencia?
- ¿Las condiciones médicas influyen en la asistencia?

---

## 📊 Dataset

| Campo | Detalle |
|-------|---------|
| **Fuente** | [Kaggle — Medical Appointment No Shows](https://www.kaggle.com/datasets/joniarroba/noshowappointments) |
| **Registros** | 110,521 citas médicas |
| **Período** | 2016 |
| **Ubicación** | Vitória, Brasil |
| **Variable objetivo** | `NoShow` — si el paciente asistió o no a su cita |

---

## 🔍 Hallazgos Principales

### 1. ⏳ El tiempo de espera es el factor más predictivo
| Tiempo de espera | Tasa de No-Show |
|-----------------|----------------|
| Mismo día | 4.7% |
| 1 a 7 días | 24.2% |
| 8 a 30 días | 31.7% |
| Más de 30 días | 33.0% |

> Las citas con más de 30 días de espera tienen **7 veces más** probabilidad de no cumplirse que las citas del mismo día.

### 2. 👥 Los adolescentes son el grupo de mayor riesgo
| Grupo etario | Tasa de No-Show |
|-------------|----------------|
| Adolescente (13-17) | 26.6% ⚠️ |
| Adulto Joven (18-35) | 23.8% |
| Niño (0-12) | 21.0% |
| Adulto (36-59) | 19.2% |
| Adulto Mayor (60+) | 15.3% ✅ |

### 3. 📱 La paradoja del SMS
A primera vista, los pacientes que reciben SMS faltan **más** (27.6% vs 16.7%). Sin embargo, esto se explica porque el SMS se envía principalmente a pacientes con citas lejanas en el tiempo — que ya de por sí tienen mayor riesgo de inasistencia. Cuando se controla por tiempo de espera, el SMS **sí reduce** el no-show dentro de cada grupo.

> Este es un ejemplo clásico de **variable de confusión** en análisis de datos.

### 4. 🗺️ Diferencias geográficas significativas
Existe una diferencia de hasta **14 puntos porcentuales** entre los barrios con mayor y menor tasa de no-show, lo que sugiere que factores de accesibilidad y contexto socioeconómico juegan un rol importante.

### 5. 🩺 Condiciones médicas
Los pacientes con enfermedades crónicas (hipertensión, diabetes) asisten **más** a sus citas que el promedio, posiblemente por mayor conciencia de su condición. En contraste, los pacientes con beca social presentan un **3.9% más** de no-show.

---

## 🛠️ Herramientas Utilizadas

| Herramienta | Uso |
|-------------|-----|
| **Python (pandas)** | Limpieza y análisis exploratorio de datos |
| **Power BI Desktop** | Dashboard interactivo |
| **DAX** | Medidas y KPIs calculados |
| **PowerPoint** | Presentación del proyecto |

---

## 📁 Estructura del Repositorio

```
noshow-medical-analysis/
│
├── appointments_clean.csv       # Dataset limpio listo para Power BI
├── dashboard_noshow.pbix        # Dashboard interactivo en Power BI
├── Presentacion_Apertura.pptx   # Presentación del proyecto
├── Guia_Dashboard_NoShow.docx   # Guía de análisis e insights
├── Guion_Video_NoShow.docx      # Guion del video de presentación
└── README.md                    # Este archivo
```

---

## 📈 Dashboard — Páginas

| Página | Contenido |
|--------|-----------|
| **Resumen Ejecutivo** | KPIs globales, distribución por edad y día de la semana |
| **Factores de Riesgo** | Tiempo de espera, geografía y condiciones médicas |
| **Paradoja SMS** | Análisis del efecto del recordatorio por SMS |

---

## 💡 Recomendaciones Estratégicas

1. **Reforzar recordatorios** para citas con más de 7 días de espera
2. **Programas de seguimiento especiales** para pacientes adolescentes y con beca social
3. **Priorizar citas de corto plazo** para pacientes con historial de inasistencia
4. **Intervenciones focalizadas** en los barrios con mayor tasa de no-show
5. **Optimizar agendas** reduciendo tiempos de espera en la medida de lo posible

---

## 👤 Autor

Proyecto desarrollado para la clase de **Storytelling y Visualización de Datos**.

---

*Dataset original: Kaggle — Medical Appointment No Shows | Análisis realizado con fines académicos*

