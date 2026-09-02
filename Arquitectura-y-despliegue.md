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

Link de version editable: https://www.plantuml.com/plantuml/duml/LL7HhX8n47tlLqnu4Hx0HD-CCHUukm5p1RpBZG_6cA4xaagtiscx235-bP_WZpdj1LptOTFEd3FdzCnTYEXZrrWL3iQrwB41pKtBZboiujaIIFELYjn2PDXnZDn0RJpfQDWfrQ8-u9vWCBT6A0GlOOL7scFDVW0_5SZtUUhsdKKFmwSbVABTw0jWW4jH_UeDcSc1N0tJQZDP5LkOioSOVc37reZyTBOPtOOkOcodhH711OUOHkR3HR5jhT6OFC83diddlbJpvHbppmsQVlkvq4CKBffuBYKK-i7-aDpqu4MP2ic_jjpLCAXCYDIapYcITnpW31lo8PMTDdYrNcF47GOIniS7gCWVoG-oWLdktnO0WtLB3ahc6ahKKLwmMSBnTGQlo_AhN9F-2nYFnp0Npid8JtJbOd777hNvyzk1pF84y-jS2ecWr7Klaycxd1syWSLskv587ujg2yFtrNerKhaZa5jy0fip-zeu18s10zG4NM1r0mYwdwOGYk-akuZWQMyn4npjMHjM_x4keGhXAN12FLBBmKJsXeFukj_9AoETekgFVpkP_2CkczPIGqx4Z43zDzIK1MjkZ4k25sWsEHD6VqUGLZ8iIaYGKGzwpJi_teNEHWmvhPoLkYDNTutz2m00

**Diagrama de despliegue**
<img width="1531" height="317" alt="image" src="https://github.com/user-attachments/assets/175cfe70-02bc-47b0-8530-ebc726b2afa7" />

Link de version editable: https://www.plantuml.com/plantuml/uml/VL7DRjGm4BxxAKQvK0vBxvoQP7S54Yo1176UnaEmwdWYUnArGdqg7e4NmywF6h427vBOtyzyNtmN1BsClLNXmRW1FVRWM5CjJvR0KoleEalAqdS1OV2c-o6WJK8CEwKI6RAZ2GC78sPYk8KBJjIXPW-QB7mD8th36M20qXfoGfSa-gaWhaN_elX6zrc2rjLoFx2B6iZomPeMM_Fxbqiio5qtMlIpxzbpj7Kw7uPP-goUjsWr-SaiMM1lSLDW-n0bhsU3A4n4ybVHJaxOEuQyhjvSJWsKx2bsp8lg7pa_icDhX9UGrVlPVnqMj__BLs2Wz3wYS9Xrn-8gbaR1Umn9-la3BF32NO4NxyhpH9JCJuz2gSLDQNbSEy-VE-DTXqy3EJWpQpXZAs6hiTgWZViqvHKS3WSee-ZHn4U09uWZXLks75AHBwGJHQdT1SM3tU-0j_2kQQfQxOuYOUiIuSK-NLdgUmjDMVr5tbBjxTHTnCVU_W40

