El siguiente apéndice explica en detalle la lógica detrás del experimento base. El mismo es el experimento que crea por default al crear un nuevo experimento en el MLC. El experimento base también es conocido como toy_problem, debido al nombre que Thomas siempre le ha puesto a los programas de ejemplo que ha generado. Antes de analizar el código, se procede a explicar la interfaz debe respetar un script de evaluación sumadas algunas recomendaciones.

## Formato del Script de un Experimento
En el Code Snippet N°5 se exhibe un archivo de evaluación de experimentos que posee 3 funciones. Las mismas se detallan a continuación:

```python
1  # Helper method
2  def individual_data(indiv):
3      # TODO: Implement experiment evaluation
4      ...
5      return x, y, b
6
7
8  def cost(indiv):
9      # Evaluate individual
10     x, y, b = individual_data(indiv)
11     
12     # TODO: Calculate cost as a function of y and b
13     ...
14     return cost
15
16
17 def show_best(index, generation, indiv, cost, block=True):
18     # Evaluate individual
19     x, y, b = individual_data(indiv)
20
21     # TODO: Create a graphic with Matplotlib or Qt showing 
22     # how good the individual is
```


* **Individual_data (Opcional):** Método que posee la responsabilidad de evaluar al individuo recibido por parámetro.  El cálculo del costo del Individuo no se realiza en esta función. Se recomienda separar el costo de la evaluación del Individuo dado que la evaluación debe ser realizada tanto en la función de costo como en la función de visualización del mejor individuo (show_best). Tanto el input como el output de esta función pueden ser elegidos por el usuario, siempre que se reciba un Individuo y se devuelva un costo para poder implementar de forma correcta las funciones obligatorias.
* **Cost (Obligatorio):** Método que recibe un Individuo y retorna el costo de evaluación asociado al mismo. Esta función es la que es llamada por el MLC para obtener el costo del Individuo, por lo cual no sólo se debe implementar sino que también se debe respetar la firma del método.
* **Show_best (Obligatorio):** Método que recibe al Individuo con mejor performance en la generación y procede a realizar un gráfico que de información al usuario sobre la clase de Individuo encontrado. Debido a que los experimentos a realizar no son conocidos, no se puede de antemano realizar un gráfico que permita visualizar el rendimiento del Individuo evaluado. Por esta razón, queda como responsabilidad del usuario implementar este método. En caso de no ser implementado, el botón Best Individual en la pestaña de resultados no generará ningún gráfico.