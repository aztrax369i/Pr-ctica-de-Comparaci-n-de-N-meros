# Pr-ctica-de-Comparaci-n-de-N-meros
# Lógica de Programación 1 - Ordenamiento de Números

Aplicación web desarrollada en JavaScript que solicita tres valores numéricos al usuario, analiza su relación de orden y muestra los resultados tanto en la consola del navegador como directamente en el DOM.

## Funcionalidades

- **Captura y validación de datos:** Solicita tres números mediante `prompt()`, verificando que las entradas no estén vacías, canceladas (`null`) o contengan caracteres no numéricos.
- **Detección de igualdad:** Identifica si los tres números ingresados son idénticos y despliega una notificación específica.
- **Análisis de jerarquía:** Determina cuál es el número mayor, el valor central y el número menor, soportando empates parciales entre dos valores.
- **Doble salida:** Imprime los arreglos ordenados de **mayor a menor** y de **menor a mayor** en la consola y en la interfaz HTML.

## Estructura del Proyecto

```text
logica-programacion-1/
├── index.html      # Estructura base y contenedor de salida en el DOM
├── script.js       # Lógica de validación, comparación y ordenamiento
└── README.md       # Documentación del proyecto
