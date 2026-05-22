Herramienta web local que calcula la dosis diaria de medicamentos a partir de una hoja Excel con presentación y posología.

⚠ Herramienta de soporte administrativo. No sustituye el criterio clínico.
El profesional debe validar los resultados.

## ▶ Cómo usar la herramienta

1. **Doble clic en `index.html`** — se abre en cualquier navegador moderno.
2. Espere un segundo: arriba aparecerá **"✓ Listo para procesar archivos"**.
3. Arrastra tu archivo `.xlsx`, `.xls` o `.csv` a la zona marcada, o haz clic
   para seleccionarlo.
4. La app procesa todas las filas y muestra:
   - Resumen con el número de filas en cada nivel de confianza.
   - Tabla con scroll virtual (rápida incluso con miles de filas).
   - Botón de descarga del Excel completo con los cálculos.

## 📋 Columnas que la app espera en su Excel

La app es tolerante con los nombres de columna. Reconoce automáticamente:

- **Presentación**: `Pres Presc`, `Prod Presc`, `Pres. Presc.`, `Presentacion` o `Presentación`
- **Posología**: `Posología_Tratamiento`, `Posologia_Tratamiento`, `Posología` o `Posologia`

Si su archivo usa otros nombres, la app le mostrará qué columnas detectó para
que pueda renombrarlas.

Formatos admitidos: **`.xlsx`**, **`.xls`** y **`.csv`**.

---

## 📊 Columnas que añade al Excel descargado

Las **columnas originales se mantienen tal cual** y al final se añaden:

| Columna | Significado |
|---|---|
| `Unidades/día` | Número de unidades (cápsulas/comp/amp/sobres…) al día |
| `Dosis/día` | Cantidad total (mg/g/mcg…) por día |
| `Unidad` | Unidad de la dosis (`MG`, `G`, `MCG`, `UI`, `%`) |
| `Confianza` | `alta` (cálculo seguro), `media` (revisar), `baja` (no calculable) |
| `Observaciones` | Explicación del cálculo o motivo de baja confianza |

Además, **la primera fila del Excel descargado contiene el disclaimer**
(además de en pantalla).

---

## 🧮 Reglas de cálculo aplicadas

| Tipo de pauta | Cálculo | Confianza |
|---|---|---|
| `1 cap cada día` | 1 unidad/día | alta |
| `1 cap cada 8 horas` | 3 unidades/día (24/8) | alta |
| `1 cap cada 4 días` | 0,25 unidades/día (promedio) | alta |
| `1 cap en caso de dolor, máximo 1 cap cada 12 h` | 2 unidades/día (sobre el techo) | alta |
| `1 desayuno, 2 comida, 1 cena` | Suma de tomas = 4 unidades/día | alta |
| `1 Envase cada 10 días` con envase de 30 cápsulas | 3 unidades/día | alta |
| `1 cap cada 12h durante 14d a continuación 1 cap cada día durante 14d` | Media ponderada por días | media |
| Pauta escalonada con último tramo indefinido | Se usa solo el último tramo | media |
| Suspensión líquida (`X MG EN Y ML`) | Solo unidades/día; dosis manual | media |
| Sin patrón reconocible | No calculable | baja |

**Fracciones en palabras** (MEDIO, TRES CUARTOS, etc.) se convierten
automáticamente a decimales.

---

## ⚖️ Sobre la regulación (SaMD)

Esta herramienta se diseñó para **NO ser un producto sanitario**:

- No emite diagnósticos.
- No recomienda tratamientos.
- No decide ajustes terapéuticos.
- Es un **asistente administrativo de cálculo** sobre datos que el
  profesional introduce.
- El disclaimer aparece **siempre visible en pantalla** y **estampado en la
  primera fila del Excel exportado**.
- Toda la responsabilidad clínica recae en el profesional sanitario.

---
