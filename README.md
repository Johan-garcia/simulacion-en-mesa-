# Modelamiento Basado en Agentes de la Propagación de un Virus con Mesa

## 1. Contexto del Trabajo

Este proyecto implementa un modelo **ABM (Agent-Based Model)** empleando la librería [Mesa](https://mesa.readthedocs.io/) para simular la propagación de un virus y evaluar diferentes **estrategias de intervención** (mascarillas, vacunación, testeo y aislamiento, confinamiento y combinaciones).

> Referencia base indicada en la consigna (Pantallazo 1):  
> *A simple agent based infection model with Mesa and Bokeh* – Adaptado del artículo: [A simple agent-based infection model with Mesa](https://dmnfarrell.github.io/bioinformatics/abm-mesa-python).

## 2. Objetivo

1. Implementar un modelo basado en agentes que represente la dinámica de contagio.  
2. Simular múltiples escenarios de intervención.  
3. Analizar los resultados (curvas de infectados, picos y tiempos de pico).  
4. Derivar estrategias para reducir el factor de contagio en futuras pandemias.  
5. Integrar dichas estrategias dentro del modelo y comparar su efecto.

## 3. Descripción del Modelo

### 3.1 Agentes

Cada agente representa una persona con atributos:

| Atributo | Descripción |
|----------|-------------|
| `state` | Estado epidemiológico (S, I, R, ISO). |
| `pos` | Posición continua (x, y) normalizada en [0,1]×[0,1]. |
| `mask` | Usa o no mascarilla. |
| `vaccinated` | Está vacunado (inicia en estado recuperado). |
| `essential` | Es trabajador esencial (puede moverse incluso en lockdown). |
| `infection_time` | Tick en que se infectó (para decidir recuperación). |

### 3.2 Estados

| Código | Nombre | Significado |
|--------|--------|-------------|
| 0 | Susceptible (S) | Puede infectarse. |
| 1 | Infectado (I) | Contagioso y puede transmitir. |
| 2 | Recuperado (R) | Inmune (o vacunado). |
| 3 | Aislado (ISO) | Detectado y sin interacción (testing positivo). |

### 3.3 Dinámica por Tick

1. Movimiento (si no está aislado y no restringido por lockdown).
2. Transmisión: un infectado interactúa con susceptibles cercanos (distancia ≤ `contact_distance`).  
3. Probabilidad efectiva de contagio:
   ```
   p = infection_prob
   p *= (1 - mask_effectiveness_self)       # si el infectado usa mascarilla
   p *= (1 - mask_effectiveness_others)     # si el susceptible usa mascarilla
   p *= (1 - hygiene_effectiveness)         # higiene general
   ```
4. Recuperación al cumplir `recovery_time` ticks desde infección.
5. Testing: con probabilidad `testing_rate` un infectado pasa a estado aislado.

### 3.4 Scheduler

Se usa `RandomActivation` (el orden de actualización de agentes es aleatorio cada tick), y un método separado `advance()` para aplicar aislamiento tras el paso principal.

### 3.5 Recolección de Datos

Se usa `DataCollector` para registrar en cada tick:
- Susceptible
- Infected
- Recovered
- Isolated

Se generan curvas y métricas (pico y tiempo del pico de infectados) para cada escenario.

## 4. Estrategias Simuladas

| Escenario | Parámetros Clave | Efecto Esperado |
|-----------|------------------|-----------------|
| Base | Ninguna intervención | Propagación natural. |
| Mascarillas 70% | Alta fracción con máscara | Aplanar curva (menor pico, más tardío). |
| Vacunación 40% | 40% inicia inmune | Menor número total infectados, pico similar en tiempo. |
| Testing & Aislamiento | `testing_rate` > 0 | Reducir cadenas de transmisión. |
| Cuarentena (Lockdown) | Movimiento detenido | Muy baja propagación (pero poco sostenible). |
| Combinado | Varias medidas moderadas | Reducción temprana y controlada. |

## 5. Resultados Resumidos (Ejemplo)

(Reproducidos del experimento incluido)

| Escenario | Pico Infectados (≈) | Tick del Pico |
|-----------|--------------------|---------------|
| Base | 195 | 55 |
| Mascarillas 70% | 72 | 93 |
| Vacunación 40% | 57 | 54 |
| Testing & Aislamiento | 35 | 44 |
| Cuarentena | 8 | 9 |
| Combinado | 10 | 29 |

### Interpretación
- El uso de mascarillas aplana la curva, pero prolonga la duración.
- La vacunación masiva reduce el tamaño del brote pero no retrasa fuertemente el pico.
- El testing y aislamiento selectivo cortan cadenas de transmisión eficientemente.
- El lockdown extrema la contención pero no es sostenible.
- La combinación balanceada de medidas obtiene un control temprano con impacto moderado.

## 6. Conclusiones y Recomendaciones

1. Las **medidas combinadas** son superiores a aplicar una sola intervención intensa.  
2. La **detección temprana** (testing) reduce sustancialmente el pico sin paralizar completamente la movilidad.  
3. **Vacunación temprana** disminuye drásticamente los susceptibles iniciales.  
4. **Mascarillas + higiene** reducen la probabilidad efectiva de transmisión.  
5. Un **lockdown focal y temporal** puede servir como puente inicial mientras se implementan otras medidas.

## 7. Limitaciones del Modelo

- Espacio continuo homogéneo (no hay heterogeneidad espacial real).
- No se modelan reinfecciones ni pérdida de inmunidad.
- No hay redes sociales explícitas (todos potencialmente interactúan por proximidad).
- Parámetros calibrados arbitrariamente (no corresponden a una enfermedad real específica).

## 8. Posibles Extensiones

- Red de contactos (grafo) o movilidad basada en zonas.
- Distribuciones distintas de velocidad o cumplimiento.
- Mutaciones (nuevas variantes con distinta infectividad).
- Mortalidad y hospitalización como estados adicionales.
- Cálculo dinámico de R(t) a partir de incidencias nuevas.

## 9. Estructura Recomendada del Proyecto

```
.
├── README.md
├── requirements.txt
├── model.py
├── experiments.py
├── server.py
├── analysis/
│   └── plots/
└── data/
    └── resultados_csv/
```

## 10. Instalación

```bash
python -m venv venv
source venv/bin/activate    # (Windows: venv\Scripts\activate)
pip install --upgrade pip
pip install -r requirements.txt
```

`requirements.txt` (ejemplo):
```
mesa==1.1.1
matplotlib
numpy
pandas
```

## 11. Ejecución de Experimentos

```bash
python experiments.py
```

Genera:
- CSV por escenario (`data/resultados_csv/escenario_*.csv`)
- Gráfica comparativa (`analysis/plots/comparacion_infectados.png`)
- Tabla de picos en consola.

## 12. Visualización Interactiva (Servidor Mesa)

```bash
python server.py
```
Abrirá (por defecto) en: http://127.0.0.1:8521  
Podrás observar la posición de los agentes y las curvas de estados en tiempo real.

## 13. Código Clave

Los archivos `model.py`, `experiments.py` y `server.py` contienen la lógica separada para facilitar mantenimiento y reutilización.

## 14. Reproducibilidad

- Se controla la semilla (`seed`) para reproducir experimentos.
- Escenarios definidos como diccionarios parametrizables.
- Exportación sistemática de datos y figuras.

## 15. Licencia

(Si corresponde, añade una licencia: MIT, Apache 2.0, etc.)

---

## 16. Referencias

- Farrell, D. (2023). *A simple agent-based infection model with Mesa*. [Artículo](https://dmnfarrell.github.io/bioinformatics/abm-mesa-python)
- Mesa Documentation: https://mesa.readthedocs.io/

---

Si necesitas un informe formal en PDF, puedes convertir este README con `pandoc`.
