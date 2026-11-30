# Cómo hacer una web con IA sin saber programar

La IA es como un **compañero que maneja muy bien la máquina pero no conoce la pieza**. Tú eres quien lee el plano: dices qué hay que hacer, compruebas las cotas y decides si la pieza vale.

## Las 6 reglas
1. **Una cosa cada vez.** Igual que no se mecaniza una pieza entera de una pasada.
2. **Explica bien lo que quieres**: en qué página, qué debe aparecer y cómo debe verse.
3. **Comprueba siempre** en la vista previa. Si no lo has visto funcionar, no está hecho.
4. **Commit cuando algo funcione.** Es tu «punto de guardado».
5. **Si hay un error**, copia el mensaje exacto (`F12` → *Console*) y pégalo.
6. **Pregunta lo que no entiendas**: *«Explícame este código como si fuera un plano»*.

## Plantilla para pedir cosas
```
Página: [cuál]
Quiero: [qué tiene que aparecer o pasar]
Cómo: [colores, tamaño, móvil...]
Al acabar: dime cómo lo compruebo y el mensaje de commit.
```

**Ejemplo:**
```
Página: index.html
Quiero: una sección "Nuestras máquinas" con una tarjeta por cada máquina de datos/maquinas.csv
(código, nombre y año), escrita a mano en el HTML.
Cómo: 2 tarjetas por fila en el móvil y 4 en el ordenador, con un icono de engranaje.
Al acabar: dime cómo lo compruebo y el mensaje de commit.
```

## Si la IA lo ha roto todo
- **Antes de hacer commit:** en *Source Control*, botón ↩️ (*Discard changes*) sobre el archivo.
- **Después de hacer commit:** pregunta a Copilot *«Quiero volver a como estaba en el commit "[mensaje]". ¿Cómo lo hago?»*.

## La IA también se equivoca
- Se inventa datos, empresas y enlaces que no existen (lo llamamos **alucinación**). Comprueba siempre las fuentes.
- A veces dice que algo funciona y no es verdad. **La vista previa manda.**
