Wiki del Repositorio: Integración Numérica con Funciones de Orden Superior

Este proyecto implementa la Regla de Simpson 1/3 para aproximar integrales definidas, aplicando el concepto de Funciones de Orden Superior (Higher Order Functions) mediante el uso de una función como parámetro.

 Objetivos del Proyecto

    Aplicar los conocimientos sobre funciones de orden superior (H.O.F.).

    Implementar una función que reciba otra función como parámetro para realizar cálculos.

    Resolver la aproximación de integrales definidas utilizando el método de Simpson 1/3.

    Calcular el error absoluto de la aproximación para cada integral.

1. Implementación de la Función integracion (Simpson 1/3 Simple)

La función integracion está diseñada como una Función de Orden Superior, ya que acepta otra función (f(x)) como uno de sus parámetros. Su propósito es aproximar el valor de una integral definida ∫ab​f(x)dx utilizando la regla de Simpson 1/3 simple.

📝 Fórmula de Simpson 1/3 Simple

La aproximación se calcula mediante la siguiente fórmula:

![Sin título](https://github.com/user-attachments/assets/36e06ede-d16f-40dc-bce4-7dd0f23e79f4)


 Diseño de la Función integracion

    Nombre de la Función: integracion

    Tipo de Dato que Devuelve: Un valor numérico de punto flotante (float/double) que representa el valor aproximado de la integral.

    Parámetros que Recibe: La función recibe tres parámetros:

        f (función): La función a integrar, f(x) (el integrando).

        a (numérico): El límite inferior de integración.

        b (numérico): El límite superior de integración.

2. Aproximación de Integrales Definidas

Utilizando la función integracion implementada, se aproximan los valores de las siguientes integrales definidas, tomando los límites a y b y la función f(x) de cada caso:

![Sin título](https://github.com/user-attachments/assets/1e098d24-87cd-427b-b65e-b25d342c95e4)

3. Cálculo del Error de Aproximación

Para evaluar la precisión del método de Simpson 1/3 aplicado, se calcula el Error Absoluto en cada caso.

 Diseño de la Función para el Error

Se implementa una función dedicada al cálculo del error.

    Nombre de la Función: (Sugerido: calcular_error o similar).

    Fórmula del Error: El error absoluto se calcula como el valor absoluto de la diferencia entre el valor esperado (exacto) y el valor obtenido por la aproximación:
  
![Sin título](https://github.com/user-attachments/assets/ecda9b43-8ce5-46c9-8897-eebb1102dfd4)


    Parámetros que Recibe: La función recibe dos parámetros:

        valorEsperado (numérico): El valor exacto de la integral (mostrado en la tabla anterior).

        valorObtenido (numérico): El resultado de la función integracion.

Referencias Bibliográficas

Chapra, S. C., & Canale, R. P. (2015). Métodos Numéricos para Ingenieros (7ma Edición). McGraw-Hill.

Stewart, J. (2018). Cálculo de varias variables. Trascendentes tempranas (7ma Edición). Cengage Learning.

freeCodeCamp. (2021). La regla de Simpson: la fórmula y cómo funciona.

Catedra Metodos Numericos I. Regla de Simpson de 1/3. (WordPress).

 
