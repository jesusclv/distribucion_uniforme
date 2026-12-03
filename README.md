# ¿Qué tan parejos son los dígitos de *e*?
 
Este proyecto nació de una pregunta sencilla para la clase de Probabilidad: si tomamos miles de dígitos del número *e* (2.71828...) y contamos cuántas veces aparece cada uno, ¿todos salen más o menos el mismo número de veces?
 
Si la respuesta es sí, esos dígitos se comportan como una **distribución uniforme discreta**, que es el tema que estamos estudiando.
 
## La idea detrás
 
Una distribución uniforme describe situaciones donde todos los resultados tienen la misma oportunidad de salir. El ejemplo clásico es un dado justo: ninguna cara tiene ventaja sobre las demás, y si lo lanzas muchas veces, cada cara termina apareciendo aproximadamente una sexta parte de las veces.
 
Con los dígitos pasa algo parecido, solo que hay diez resultados posibles (del 0 al 9). Si los dígitos de *e* fueran uniformes, cada uno debería aparecer cerca de una décima parte de las veces. En 20,000 dígitos, eso significa unas 2,000 apariciones por dígito.
 
Lo curioso es que *e* no tiene nada de aleatorio. Es un número perfectamente definido y siempre tiene los mismos dígitos. Aun así, sus dígitos parecen repartirse como si alguien los hubiera sacado al azar.
 
## Qué hace el cuaderno
 
El cuaderno sigue cinco pasos sencillos:
 
1. Prepara las herramientas que va a usar.
2. Define cuántos dígitos vamos a revisar (20,000).
3. Calcula esos dígitos de *e*, sumando poco a poco la serie 1/0! + 1/1! + 1/2! + 1/3! + ..., que se va acercando cada vez más al valor exacto.
4. Cuenta cuántas veces aparece cada dígito del 0 al 9.
5. Dibuja un histograma donde se ven las barras de lo que realmente salió, junto a una línea que marca lo que esperaríamos si el reparto fuera perfectamente parejo.
 
## Lo que encontramos
 
Las diez barras quedaron muy cerca de la línea de 2,000. El dígito que menos apareció fue el 0, con 1,949 veces, y el que más apareció fue el 3, con 2,080. Ningún dígito se alejó más de un 4% de lo esperado.
 
| Dígito | Veces que apareció |
|:------:|:------------------:|
| 0 | 1,949 |
| 1 | 2,010 |
| 2 | 2,020 |
| 3 | 2,080 |
| 4 | 1,989 |
| 5 | 1,979 |
| 6 | 2,057 |
| 7 | 1,977 |
| 8 | 1,965 |
| 9 | 1,974 |
 
Que no salgan exactamente 2,000 en cada uno es normal. Lo mismo pasa con el dado: si lo lanzas 600 veces, no esperas exactamente 100 de cada cara, sino números cercanos. Lo importante es que no hay ningún dígito favorito ni ninguno olvidado.
 
## Una aclaración honesta
 
Que los dígitos de *e* estén repartidos de forma pareja *para siempre* es algo que los matemáticos sospechan, pero que nadie ha logrado demostrar. Este trabajo no lo demuestra. Lo que hace es observar los primeros 20,000 dígitos y comprobar que son compatibles con esa idea.
 
## Cómo verlo por tu cuenta
 
No necesitas instalar nada. Abre el archivo `digitos_euler.ipynb` en este repositorio y haz clic en el botón **Open in Colab**. Ya en Google Colab, ve a *Entorno de ejecución → Ejecutar todas* y en unos segundos verás el conteo y la gráfica.
 
Si te da curiosidad, cambia el valor de `N` en la segunda celda (por ejemplo, a 1,000 o a 50,000) y vuelve a ejecutar todo. Con pocos dígitos las barras se ven más desiguales, y conforme agregas más se van emparejando. Esa es justamente la gracia de la probabilidad: el patrón aparece cuando miramos muchos datos.
 
---
 
Trabajo realizado para la materia de Probabilidad.
Autor: Jesús Leonardo Calva Trejo
 
