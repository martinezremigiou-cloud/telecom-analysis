# ConnectaTel · Análisis de uso de llamadas y mensajes

Proyecto 6 del Data Analyst Bootcamp de TripleTen (Sprint 7: análisis estadístico, outliers y segmentación).

## Caso
ConnectaTel es una empresa de telecomunicaciones con operaciones en México y Colombia. El análisis responde cuatro preguntas de negocio:
1. ¿Qué segmentos de clientes usan más y menos llamadas y mensajes?
2. ¿Qué usuarios tienen valores atípicos (comportamiento inusual o errores de registro)?
3. ¿Cómo varía el uso según la edad y el plan?
4. ¿Qué patrones ayudan a mejorar los planes y la oferta comercial?

## Datos
| Archivo | Contenido | Filas |
|---|---|---|
| `plans.csv` | Planes Básico y Premium: precio, mensajes, GB y minutos incluidos, costo por extra | 2 |
| `users_latam.csv` | Clientes: edad, ciudad, fecha de registro, plan y fecha de baja | 4,000 |
| `usage.csv` | Eventos de uso: llamadas (duración) y mensajes (longitud), de enero a junio de 2024 | 40,000 |

Los datos son del curso y no se incluyen en este repositorio.

## Contenido
- `S7 Version-Estudiante-Project-ConnectaTel.ipynb`: análisis completo, con sus salidas y gráficas.
- `README.md`: este archivo.

## Cómo reproducirlo
1. Abre el notebook en Jupyter o en Google Colab.
2. Pon los tres CSV en una carpeta `datasets/` y cambia las rutas `/datasets/...` del Paso 1 por `datasets/...`.
3. Versiones usadas en el curso: Python 3.9, pandas 1.2, numpy 1.21, matplotlib 3.3 y seaborn 0.11.
4. Ejecuta todas las celdas en orden.

## Flujo del análisis
1. Carga y exploración de los tres datasets.
2. Problemas de calidad: nulos, valores centinela (-999, «?») y fechas fuera de rango.
3. Limpieza básica.
4. Perfil por usuario (mensajes, llamadas y minutos de llamada) y unión con `users`.
5. Histogramas y boxplots; outliers con IQR.
6. Segmentación por edad y por nivel de uso.
7. Análisis ejecutivo.

## Decisiones de limpieza y de análisis
- `age = -999` (55 usuarios) se reemplaza por la mediana de las edades válidas (48).
- En `city`, «?» (96) pasa a nulo; los 565 clientes sin ciudad (14.1 %) se dejan nulos.
- `reg_date` en 2026 (40 usuarios, todas 2026-05-10) pasa a nulo: la base llega hasta 2024.
- Los nulos de `duration` y `length` dependen del tipo de evento (llamada o texto): no se imputan.
- Minutos de llamada por usuario: solo eventos de tipo llamada.
- Outliers de uso (IQR, solo por arriba): se mantienen. Las 14 llamadas de exactamente 120 min se señalan para validarlas con la fuente.
- El único usuario sin actividad se conserva con 0 mensajes, 0 llamadas y 0 minutos.

## Resultados principales
- El uso es parejo: por usuario, en seis meses, 5.5 mensajes, 4.5 llamadas y 22.8 minutos en promedio, casi igual por edad y por plan.
- Nivel de uso: Uso medio 73.6 %, Bajo uso 19.5 %, Alto uso 7.0 %.
- Edad: Adulto (30-59) 50.5 %, Adulto Mayor (60 o más) 30.6 %, Joven (menos de 30) 19.0 %.
- Outliers solo por arriba: 1.15 % de los usuarios en mensajes, 0.75 % en llamadas y 2.4 % en minutos.
- Premium (35.1 % de la base) cuesta 2.1 veces Básico (USD 25 frente a 12), pero su uso de llamadas y mensajes es casi igual al de Básico.

## Límites y siguientes pasos
- Falta el consumo de datos móviles (GB) para juzgar la ventaja real de Premium.
- Cruzar los grupos de uso con la baja de clientes (`churn_date`, que llega como texto en notación científica).
- Confirmar con la fuente las llamadas de 120 min y los valores repetidos 120.0 y 1490.0.
- Confirmar que `usage.csv` es el registro completo (≈10 eventos por usuario en seis meses).

## Autor
Uriel Olaf Martínez Remigio · GitHub: martinezremigiou-cloud
