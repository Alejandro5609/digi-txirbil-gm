# Sprint 3 · Máquina conectada (IoT)
**Semanas 6–7** · Bloque de evaluación: **IoT y datos de máquina (20 %)**

## 🎯 Objetivo
Mostrar los datos de los sensores del TC-02 y del CM-02 y responder a la gran pregunta de Amaia: **¿se podía haber evitado la avería del TC-02?**

## 📚 Conceptos
- **IoT (Internet de las Cosas)**: máquinas con sensores que envían datos por Internet.
- Las 4 piezas de un sistema IoT: **sensor → conectividad → plataforma en la nube → aplicación**. Busca cuál es cada una en TXIRBIL.
- **Sensores de una máquina-herramienta**: vibración (acelerómetro), temperatura, consumo eléctrico, contador de piezas.
- **Edge computing**: procesar los datos en la propia máquina antes de enviarlos a la nube.
- **Tipos de mantenimiento**:
  - **Correctivo**: se arregla cuando se rompe.
  - **Preventivo**: se revisa cada cierto tiempo.
  - **Predictivo**: se revisa cuando los datos avisan.

## ✅ Tareas
**Semana 6: la página**
1. Página **`maquina-conectada.html`**, que lee `datos/sensores_maquinas.csv`:
   - **Selector de máquina** (TC-02 / CM-02) y de **fechas**.
   - **Gráfico de líneas de la vibración**, con las líneas del semáforo (2,8 y 7,1 mm/s) marcadas.
   - **Gráfico de la temperatura del husillo**, con el aviso a 45 °C marcado.
   - **Semáforo** del último dato: 🟢 🟡 🔴.
   - **Tarjetas**: horas trabajando, horas paradas, piezas fabricadas en el periodo y vibración máxima.
2. Un **esquema del sistema IoT de TXIRBIL** (dibujo o imagen) con sensor, conectividad, nube y aplicación.

**Semana 7: el análisis**

3. Sección **«Análisis de la avería del TC-02»** en la misma página. Responde con datos y capturas de tus gráficos:
   - ¿Qué día pasó la vibración a **amarillo** por primera vez? ¿Y a **rojo**?
   - ¿Cuántos días antes de la avería se podía haber avisado?
   - ¿Qué le pasó a la temperatura? ¿Por qué crees que sube a la vez que la vibración?
   - Compara con el **CM-02**: ¿se comporta igual?
   - ¿Qué tipo de mantenimiento hacía TXIRBIL y cuál propones? ¿Cuánto se habría ahorrado?
4. **Propuesta de alerta**: describe cómo debería avisar el sistema (a quién, cómo y con qué umbral). Ejemplo: un mensaje al jefe de taller cuando la vibración supere 2,8 mm/s durante más de una hora.
5. **(Ampliación opcional)** Con el profesor y los EPI adecuados, mide la vibración de una máquina del taller del centro con el móvil (app *phyphox*, sensor «Aceleración») y compara.

### Prompts sugeridos
```
En maquina-conectada.html lee datos/sensores_maquinas.csv con PapaParse.
Añade un selector de máquina y un gráfico de líneas de Chart.js con vibracion_mm_s en el tiempo,
y dos líneas horizontales en 2,8 (amarillo) y 7,1 (rojo).
Para que no vaya lento, muestra la media de cada hora.
```
```
Añade un semáforo grande que muestre el color según la última vibración de la máquina elegida:
verde < 2,8, amarillo 2,8–7,1, rojo > 7,1. Debajo, el valor y la fecha.
```
```
Ayúdame a encontrar en los datos del TC-02 el primer día en que la vibración media pasó de 2,8
y de 7,1. Muéstralo en una tabla con la vibración media por día.
```

## 📦 Entregables
- [ ] Página con selector, 2 gráficos, semáforo y tarjetas
- [ ] Esquema del sistema IoT
- [ ] Análisis de la avería respondido con datos y capturas
- [ ] Propuesta de alerta
- [ ] Diario actualizado

## 🏁 Terminado cuando…
Amaia abre la página, elige el TC-02 entre el 19/10 y el 03/11 y **ve claramente cómo se acercaba la avería**.

## 📊 Rúbrica (20 puntos)
| Criterio | Insuficiente (0–1) | Suficiente (2) | Notable (3) | Excelente (4) |
|---|---|---|---|---|
| **Gráficos** | No hay | Un gráfico sin selector | Vibración y temperatura con selector | Además, umbrales marcados, fechas y unidades claros |
| **Semáforo y tarjetas** | No hay | Solo uno de los dos | Ambos funcionando | Además, cambian bien con la máquina y las fechas |
| **Conceptos IoT** | No se explican | Definición copiada | Esquema correcto de TXIRBIL | Además, sensores y edge explicados con ejemplos del taller |
| **Análisis de la avería** | Sin respuesta | Respuestas sin datos | Respuestas con fechas y datos correctos | Además, comparación con el CM-02 y conclusiones razonadas |
| **Mantenimiento y alerta** | No se trabaja | Tipos de mantenimiento definidos | Propuesta de predictivo para TXIRBIL | Además, alerta bien diseñada (umbral, a quién, cómo) |
