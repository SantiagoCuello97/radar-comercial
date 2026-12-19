# Radar de Oportunidades Comerciales

Herramienta de inteligencia comercial para el análisis de productos, tendencias de búsqueda y oportunidades de mercado en Argentina.

El radar permite comparar el puesto de un producto en dos semanas y revisar las búsquedas de su categoría. El objetivo es identificar qué artículos conviene investigar antes de comprar mercadería.

**Estado del proyecto** · Demostración interactiva con datos ficticios. Funciona en el navegador sin iniciar sesión ni conectarse a la API de Mercado Libre.

## Cómo probar la demostración

1. Descargá [index.html](./index.html) y abrilo en un navegador.
2. Elegí **Mascotas** o **Cortinas** para ver los puestos de cada semana y las búsquedas de ejemplo.
3. Seleccioná **Descargar ejemplo CSV** para abrir los datos de la categoría en Excel.

En el ejemplo de Mascotas, el cepillo autolimpiante pasa del puesto 6 al 2. Subió cuatro posiciones. Ese cambio describe su posición frente a otros productos, pero no permite calcular cuántas unidades vendió.

## Integración prevista

La aplicación de uso interno consultará los rankings de productos más vendidos y las tendencias de búsqueda mediante la API de Mercado Libre Argentina. Cada consulta guardará la fecha y la categoría para comparar períodos en Excel.

El alcance previsto es de solo lectura. La aplicación no modificará publicaciones, precios ni pedidos. La demostración pública solo incluye datos ficticios y no solicita credenciales.
