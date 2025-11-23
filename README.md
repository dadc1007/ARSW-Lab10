### Escuela Colombiana de Ingeniería

### Arquitecturas de Software - ARSW

## Escalamiento en Azure con Maquinas Virtuales, Sacale Sets y Service Plans

**Estudiantes:**

- Daniel Diaz.
- Vicente Garzon.

---

### Dependencias

- Cree una cuenta gratuita dentro de Azure. Para hacerlo puede guiarse de esta [documentación](https://azure.microsoft.com/es-es/free/students/). Al hacerlo usted contará con $100 USD para gastar durante 12 meses.
  Antes de iniciar con el laboratorio, revise la siguiente documentación sobre las [Azure Functions](https://www.c-sharpcorner.com/article/an-overview-of-azure-functions/)

### Parte 0 - Entendiendo el escenario de calidad

Adjunto a este laboratorio usted podrá encontrar una aplicación totalmente desarrollada que tiene como objetivo calcular el enésimo valor de la secuencia de Fibonnaci.

**Escalabilidad**
Cuando un conjunto de usuarios consulta un enésimo número (superior a 1000000) de la secuencia de Fibonacci de forma concurrente y el sistema se encuentra bajo condiciones normales de operación, todas las peticiones deben ser respondidas y el consumo de CPU del sistema no puede superar el 70%.

### Escalabilidad Serverless (Functions)

1. Cree una Function App tal cual como se muestra en las imagenes.

![](images/part3/part3-function-config.png)

![](images/part3/part3-function-configii.png)

**Desarrollo:**

![alt text](images/solution/image.png)

2. Instale la extensión de **Azure Functions** para Visual Studio Code.

![](images/part3/part3-install-extension.png)

**Desarrollo:**

![alt text](<images/solution/image copy.png>)

3. Despliegue la Function de Fibonacci a Azure usando Visual Studio Code. La primera vez que lo haga se le va a pedir autenticarse, siga las instrucciones.

![](images/part3/part3-deploy-function-1.png)

![](images/part3/part3-deploy-function-2.png)

**Desarrollo:**

![alt text](<images/solution/image copy 2.png>)

4. Dirijase al portal de Azure y pruebe la function.

![](images/part3/part3-test-function.png)

**Desarrollo:**

![alt text](image.png)

5. Modifique la coleción de POSTMAN con NEWMAN de tal forma que pueda enviar 10 peticiones concurrentes. Verifique los resultados y presente un informe.

Se realizo la coleccion POSTMAN [postman_collection.json](postman/postman_collection.json) para asi realizar las 10 peticiones usando NEWMAN

![alt text](image-1.png)

6. Cree una nueva Function que resuleva el problema de Fibonacci pero esta vez utilice un enfoque recursivo con memoization. Pruebe la función varias veces, después no haga nada por al menos 5 minutos. Pruebe la función de nuevo con los valores anteriores. ¿Cuál es el comportamiento?.

Las pruebas se realizaron con los siguientes números: 1000, 1000000, 50000

1000

![alt text](<images/solution/image copy 3.png>)

1000000

![alt text](image-2.png)

50000

![alt text](image-3.png)

Podemos ver que a diferencia del punto anterior, las respuestas son muchos mas rápidas y el consumo de memoria es menor.

![alt text](image-4.png)

**Preguntas**

- ¿Qué es un Azure Function?

Un Azure Function es un fragmento de código que se ejecuta en la nube en respuesta a un evento o solicitud específica. Permite ejecutar lógica sin necesidad de administrar servidores ni infraestructura.

- ¿Qué es serverless?

Serverless es un modelo de computación en el cual la administración de servidores, escalado y mantenimiento es gestionada completamente por el proveedor en la nube. El usuario solo debe suministrar el código y paga únicamente por los recursos consumidos durante la ejecución.

- ¿Qué es el runtime y que implica seleccionarlo al momento de crear el Function App?

El runtime es el entorno de ejecución que define el lenguaje y la versión en la que se correrán las funciones (como .NET, Node.js o Python). Seleccionarlo implica establecer la plataforma técnica compatible con el código que se desplegará y determinar el comportamiento del Function App durante las ejecuciones.

- ¿Por qué es necesario crear un Storage Account de la mano de un Function App?

Es necesario porque Azure Functions utiliza el Storage Account para almacenar información interna indispensable para su operación: logs, control de ejecuciones, archivos temporales y datos administrativos. Sin este recurso, la Function App no puede funcionar.

- ¿Cuáles son los tipos de planes para un Function App?, ¿En qué se diferencias?, mencione ventajas y desventajas de cada uno de ellos.

### Plan de Consumo (Consumption)

- **Funcionamiento:** Cobra por ejecución y por tiempo real de uso.
- **Ventajas:** Bajo costo, escalado automático, ideal para cargas variables.
- **Desventajas:** Puede presentar cold start y tiene límites de tiempo y recursos.

### Plan Premium

- **Funcionamiento:** Proporciona instancias más potentes y elimina el cold start.
- **Ventajas:** Mayor capacidad, sin arranque lento, permite configuraciones avanzadas como redes privadas.
- **Desventajas:** Mayor costo en comparación con el plan de Consumo.

### Plan App Service

- **Funcionamiento:** Opera sobre máquinas dedicadas con disponibilidad constante.
- **Ventajas:** Control completo del entorno, sin límites de ejecución, adecuado para cargas constantes.
- **Desventajas:** Es el plan más costoso porque se paga aunque no existan ejecuciones.

- ¿Por qué la memoization falla o no funciona de forma correcta?

La memoization falla porque el escalado automático crea múltiples instancias independientes, cada una con su propia memoria interna. Los datos almacenados como caché no se comparten entre instancias, lo que provoca inconsistencias cuando la función se ejecuta de manera distribuida.

- ¿Cómo funciona el sistema de facturación de las Function App?

La facturación varía según el plan seleccionado:

- En el **plan de Consumo**, se cobra por cantidad de ejecuciones y tiempo de procesamiento.
- En el **plan Premium**, se cobra por el tiempo en que las instancias están activas y por su consumo.
- En el **plan App Service**, se cobra una tarifa fija mensual por la máquina asignada, independientemente del número de ejecuciones.

En general, el costo depende del uso, la cantidad de recursos consumidos y el tipo de plan configurado.
