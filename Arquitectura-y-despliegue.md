Arquitectura adoptada: monolito en capas basado en ABP Application (Layered).


Características principales
* Unificación de repositorio y despliegue: El sistema se organiza en un único repositorio de código, lo que simplifica la integración continua. Toda la lógica del servidor se compila y se despliega como una única unidad ejecutable (backend), manteniendo un único pipeline de despliegue automatizado.

* Separación lógica de responsabilidades: Aunque el backend se despliega como un solo bloque, el código está estructurado en cuatro capas con responsabilidades claramente delimitadas:

  * Presentación (HttpApi / Host y Angular): La interfaz de usuario desarrollada en Angular consume la API. En el backend, la capa HttpApi/Host expone los endpoints RESTful e interfaces de controladores.

  * Aplicación (Application): Funciona como orquestadora de los casos de uso. Recibe las peticiones, valida los permisos, coordina los servicios y transforma las entidades en DTOs para la respuesta.

  * Dominio (Domain): Es el corazón del sistema. Contiene las entidades principales, los agregados, las interfaces de repositorios y todas las reglas de negocio e invariantes del dominio sin dependencias externas.

  * Infraestructura (EntityFrameworkCore): Implementa la persistencia de datos mediante Entity Framework Core, resolviendo las consultas a la base de datos relacional y concretando las interfaces definidas en el dominio.

* Diseño monolítico centralizado: No se emplean microservicios ni módulos que se desplieguen o escalen de forma independiente. Todo el backend corre dentro del mismo proceso.

* Ventaja principal: La estructura monolítica reduce significativamente la complejidad operativa, facilitando el desarrollo local, las pruebas entre capas y el proceso de despliegue continuo durante la cursada.

* Riesgo principal: Existe el riesgo de generar acoplamiento interno indeseado si los desarrolladores no respetan estrictamente los límites y las dependencias entre las capas (por ejemplo, salteando la capa de aplicación o mezclando reglas de negocio dentro de la infraestructura).


**Diagrama de componentes:**
<img width="430" height="725" alt="image" src="https://github.com/user-attachments/assets/aff0290d-70c7-403e-9c8c-2f4fe57f8f74" />

