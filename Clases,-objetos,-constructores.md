# Clases, Objetos y Constructores
## Clases
### Definición y Estructura
Una clase en Python es una plantilla que define las propiedades (atributos) y comportamientos (métodos) que los objetos creados a partir de la clase tendrán. Es el componente principal en la programación orientada a objetos y actúa como un molde para crear objetos.
### Componentes de una Clase

1.Atributos: Variables que almacenan el estado del objeto.

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-ericktole2/assets/147664004/2aef50bc-dcc4-422d-8362-9afab7e77118)

2.Métodos: Funciones que definen el comportamiento del objeto.

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-ericktole2/assets/147664004/acec86bc-5bf5-4bb1-9f16-a9d8c49ba7e0)

3.Constructores: Métodos especiales que se utilizan para inicializar los objetos.

4. Encapsulamiento: Los atributos suelen ser privados y se accede a ellos mediante métodos públicos (getter y setter).

## Objetos
Un objeto es una instancia de una clase. Es una entidad concreta que se crea a partir de una clase y contiene su propia copia de los atributos definidos en la clase.

Creación de Objetos
Para crear un objeto en Python, se llama al constructor de la clase.

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-ericktole2/assets/147664004/500129ec-c947-4e42-9cf7-e0082ffb4503)

Uso de Objetos

Una vez creado el objeto, se pueden llamar sus métodos y acceder a sus atributos (si están accesibles).

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-ericktole2/assets/147664004/482a594e-a2ad-4a3b-beef-0c405107d2cf)

Ejemplo;

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-ericktole2/assets/147664004/2f5f3f39-619c-4a3b-a16d-564ae22068a5)

## Constructores

Un constructor es un método especial que se llama automáticamente cuando se crea un objeto de la clase. Su propósito principal es inicializar los atributos del objeto. En Python, el constructor es el método "__init__".

Características de los Constructores

1. Nombre: Siempre se llama __init__.
2. Parámetros: Puede aceptar parámetros para inicializar los atributos.
3. Automático: Se llama automáticamente cuando se crea un objeto.

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-ericktole2/assets/147664004/0795440c-3c51-443a-bf07-9b9570f86e18)

## Encapsulamiento

El encapsulamiento es una de las principales características de la programación orientada a objetos. Se refiere a la capacidad de ocultar los detalles internos de un objeto y exponer solo lo necesario a través de métodos públicos. En Python, esto se logra mediante:

1. Atributos Privados: Se prefijan con dos guiones bajos ("__").

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-ericktole2/assets/147664004/95f92a3f-9854-480c-86cb-5e7ef5231625)

2.Métodos getter y setter: **Permiten acceder y modificar los atributos privados de una clase.

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-ericktole2/assets/147664004/ccb50c65-68a5-4bbb-8cdd-c94c787c61fa)

## Puntos Clave
1. Clases: Definen la estructura y comportamiento de los objetos.
2. Objetos: Instancias de clases.
3. Constructores: Inicializan los atributos de los objetos. En Python, el constructor es el método __init__.
4. Encapsulamiento: Uso de métodos getter y setter (establecer y obtener) para acceder y modificar atributos privados. 

La implementación de clases, objetos y constructores en Python es esencial para la programación orientada a objetos. Las clases actúan como plantillas que definen los atributos y métodos de los objetos. Los constructores (__init__) inicializan estos atributos cuando se crea un objeto. El encapsulamiento protege los datos internos mediante atributos privados y métodos getter y setter.

Comprender estos conceptos permite crear estructuras de datos robustas y reutilizables, facilitando el desarrollo de aplicaciones más eficientes y mantenibles en Python.

## Conclusión
La implementación de clases, objetos y constructores en Python es fundamental en la programación orientada a objetos. Las clases sirven como plantillas que definen atributos y métodos para los objetos. Los constructores (__init__) permiten inicializar estos atributos al crear un objeto. El encapsulamiento protege los datos internos mediante atributos privados y métodos getter y setter.

Dominar estos conceptos es crucial para desarrollar estructuras de datos robustas y reutilizables, mejorando la eficiencia y mantenibilidad de las aplicaciones en Python.

Bibliografia
https://parzibyte.me/blog/2019/06/30/clases-constructores-python-poo/
https://aprendepython.es/core/modularity/oop/








