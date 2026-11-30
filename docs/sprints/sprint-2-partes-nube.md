# Sprint 2 · Partes de trabajo en la nube
**Semanas 4–5** · Bloque de evaluación: **Servicios cloud (20 %)**

## 🎯 Objetivo
Sustituir el parte de papel por un **formulario en la nube**. El operario lo rellena desde la tablet escaneando un QR, y la web muestra los datos automáticamente.

## 📚 Conceptos
- **Almacenamiento en la nube** y **trabajo colaborativo**: varias personas trabajando sobre el mismo archivo.
- **Sincronización**: lo que escribe el operario en la tablet aparece al momento en la hoja de cálculo y en la web.
- **Permisos**: lector, comentador y editor. Compartir con personas concretas no es lo mismo que «cualquiera con el enlace».
- **Seguridad en la nube**: contraseñas robustas, verificación en dos pasos, copias de seguridad e historial de versiones.
- **Datos públicos y datos personales**: lo que se publica en Internet lo puede ver cualquiera.

## ✅ Tareas
1. **Formulario de Google** «Parte de trabajo TXIRBIL» con estos campos:
   - Código de operario (lista OP-01 … OP-06)
   - Turno
   - Máquina (lista)
   - Pieza (lista)
   - Piezas buenas y piezas defectuosas (número, sin negativos)
   - ¿Ha habido incidencia? (Sí/No)
   - Descripción de la incidencia (si la hay)
2. Vincular el formulario a una **hoja de cálculo**. Importa en ella los datos de `datos/partes_ejemplo.csv` para tener historial: *Archivo → Importar → Insertar filas nuevas*.
3. Rellenar el formulario **5 veces desde el móvil** como si fueras un operario.
4. **Publicar la hoja como CSV**: *Archivo → Compartir → Publicar en la web* → la hoja de respuestas → *Valores separados por comas (.csv)* → copia el enlace.
5. Página **`partes.html`**:
   - **Código QR** que abre el formulario. Así se coloca en cada máquina.
   - **Tarjetas** con los totales: piezas buenas, piezas defectuosas, % defectuosas y número de incidencias.
   - **Tabla con los últimos 20 partes**, leída del enlace CSV publicado. Las incidencias se resaltan.
   - Botón **«Actualizar»**.
6. **Seguridad en la nube** (sección en `nube.html`): explica qué permisos has dado al formulario y a la hoja y por qué; qué datos son públicos y por qué usamos códigos y no nombres; cómo recuperar una versión anterior de la hoja (pruébalo); y por qué activaste la verificación en dos pasos.

### Prompts sugeridos
```
En partes.html lee este CSV publicado de Google Sheets con PapaParse: [enlace].
Muestra 4 tarjetas (piezas buenas, defectuosas, % defectuosas e incidencias) y una tabla
con los 20 partes más recientes. Las filas con incidencia, en naranja.
Si no se puede cargar el CSV, muestra un mensaje de error en español.
```
```
Añade en partes.html un código QR con qrcodejs que abra este formulario: [enlace].
Debajo, el texto "Escanea para rellenar tu parte". Que se pueda imprimir en tamaño grande.
```

## 📦 Entregables
- [ ] Formulario y hoja funcionando, con al menos 5 partes tuyos
- [ ] `partes.html` con QR, tarjetas y tabla con datos reales de tu hoja
- [ ] Sección «Seguridad en la nube»
- [ ] Captura del historial de versiones en `img/`
- [ ] Diario actualizado

## 🏁 Terminado cuando…
Un compañero escanea tu QR con su móvil, rellena un parte y, al pulsar «Actualizar», aparece en tu web.

## 📊 Rúbrica (20 puntos)
| Criterio | Insuficiente (0–1) | Suficiente (2) | Notable (3) | Excelente (4) |
|---|---|---|---|---|
| **Formulario** | No existe | Faltan campos | Completo | Además, con validaciones (números, obligatorios, listas) |
| **Hoja y publicación** | No conectada | Conectada sin publicar | Publicada como CSV | Además, con historial importado y bien organizada |
| **Página de partes** | No muestra datos | Solo tabla | Tabla y tarjetas | Además, QR, botón «Actualizar» y mensaje de error |
| **Sincronización real** | No funciona | Funciona a veces | Funciona | Probado con compañeros desde el móvil |
| **Seguridad en la nube** | No se trabaja | Explicación genérica | Permisos y datos públicos bien explicados | Además, historial de versiones probado y verificación en dos pasos justificada |
