# Actividad 2 -Reporte de Buenas Prácticas y Documentación de Código
**Alummno:** Raziel Osmar Sánchez Ruiz.

**Grupo** 2DSM-G3

**Fecha** 14-01-2026

**Unidad**1

## 1. Objetivo del reporte

- Analizar y aplicar buenas prácticas de codificación para mejorar la legibilidad, mantenimiento y calidad del código.
- Investigar estándares y herramientas de documentación que permitan explicar correctamente el funcionamiento del software.

---
## 2. Buenas prácticas de codificación

### 2.1 Nombres de variables

- **Reglas:**
  - Usar nombres claros y descriptivos que indiquen la función de la variable.
  - Evitar abreviaturas ambiguas o sin significado.
  - Mantener un estilo de nombrado consistente en todo el proyecto.

- **Ejemplo:**
  - Incorrecto: `x`, `a1`, `tmp`
  - Correcto: `totalVentas`, `contadorUsuarios`, `precioUnitario`

---
### 2.2 Comentarios

- **Cuándo comentar:**
  - Al explicar funciones, métodos o procesos complejos.
  - Cuando el código realiza operaciones no evidentes.
  - Para documentar parámetros y valores de retorno.

- **Qué evitar:**
  - Comentarios redundantes que repiten lo que el código ya dice.
  - Comentarios desactualizados.
  - Uso excesivo de comentarios innecesarios.

---
### 2.3 Estructura del código

- **Indentación:**  
  Mantener una sangría consistente para facilitar la lectura del código.

- **Modularidad:**  
  Dividir el programa en funciones o módulos reutilizables.

- **Evitar duplicidad:**  
  No repetir bloques de código; reutilizar funciones para mejorar el mantenimiento.

---
## 3. Documentación del código

### 3.1 Estándares

- **Estándar elegido:** Docstring (Python).
- **Elementos recomendados:**
  - Descripción general de la función.
  - Parámetros de entrada.
  - Tipo de datos.
  - Valor de retorno.

---
### 3.2 Herramientas / enfoque

- **README / generadores / extensiones:**
  - README.md para documentación general.
  - Docstring para funciones.
  - Sphinx para generación automática de documentación.

- **Ventajas:**
  - Facilitan la comprensión del código.
  - Permiten mantener la documentación actualizada.
  - Mejoran el trabajo colaborativo.

---
## 4. Ejemplos prácticos

### 4.1 Antes / Después (Ejemplo 1)

**Antes:**
```python
def f(a, b):
    return a + b
 
```
**Despue:**
```python
def sumar_numeros(numero_uno, numero_dos):
    """
    Suma dos números y devuelve el resultado.
    """
    return numero_uno + numero_dos
```

### 4.2 Antes / Después (Ejemplo 2)
**Antes:**
```python
x = 10
y = 5
z = x * y
print(z)
```
**Despues:**
```python
precio_unitario = 10
cantidad = 5
total = precio_unitario * cantidad

print(total)
```

### 4.3 Ejemplo de documentación
```python
def calcular_promedio(calificaciones):
    """
    Calcula el promedio de una lista de calificaciones.

    Parámetros:
    calificaciones (list): Lista de valores numéricos.

    Retorna:
    float: Promedio de las calificaciones.
    """
    return sum(calificaciones) / len(calificaciones)
```

   ### 5. Recomendaciones finales
- Aplicar buenas prácticas desde el inicio de cada proyecto.
- Documentar correctamente las funciones principales.
- Mantener consistencia en nombres, estructura y formato.
- Revisar el código antes de entregarlo.

## 6. Fuentes consultadas
- Martin, R. C. Clean Code.
- https://www.python.org/dev/peps/pep-0257/
- https://jsdoc.app/







