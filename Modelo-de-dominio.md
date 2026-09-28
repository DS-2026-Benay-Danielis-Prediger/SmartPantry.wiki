

**Operaciones principales del sistema.**
1. Buscar un producto.
2. Agregar un producto a la despensa.
3. Consumir una cantidad de un producto
4. Consultar próximos vencimientos de productos.
5. Actualizar preferencias del usuario.
6. Administrar despensa.

<img width="1478" height="800" alt="image" src="https://github.com/user-attachments/assets/3f08ded5-90c0-4d0a-b8d6-4068523c08f0" />

Version editable: https://www.plantuml.com/plantuml/png/dLNTRkf64BxtKuouEJr79KflKOJYW8ii4Oo08FLoy0xk9lOksXr7IQiyHU_w1dsEl5Xd8JXEOnHHX6nsvvlTRxxvuTepEgwhCl8FskpGOGLvYTx7p4vlQgOqjsQf_o2uZDZkW2riBBEjG6b7EMjhekWRzFjzY2UJHJA9LyaIniaKnjbjEakpO8gY7UOFM13qxdoDJbk8Yy9HWKmz-3C2WCEjS3HVNJM0XRKy70RKswSFMWrWKclLsZAssZXQQwyt9GrWAUnDqR9JXRhis7Vsu-vBr68pTxGbHoRN69Uw8iD23eLSObZpyzUiv5H7IeiZPN59hY1ZEqYWwFY80xYnjYGqRqHUMhBDdLLrpYTrQ-nd2vTRfGjxWywXxw1sqBN3KA7BiTdl35dEcshFLmVCi1tmcnRTY4OIqMeZadJeCIQ_8-Fnb1ufKzLWpjQ4FAEIovFzEvoLcBfg0RQK_uxhK1XLY5IWOsJwN40ZDAmLAg6mnhAcR7DF-Ny9F69ftG1-BIroQxismVDqSSuidrEAkJLCScH7_Ht26Jd2N5jpY6MbA-hGFLQFv3W4VbBwDkHivQkGiFlE1lPhSdghSvG6Rrgb1M2zazXMycmn27dh2gDMcgqx7SI22ktPsP4rlYuPaoScP_vFAHcrizfmHqIgTdl1RwKBKiDjfoTXrp4Ecacxp4PfF4gpcSpQt-3sRhfAvzDqb8xZSSVq_GO_lVvjH3bHbmdauUWzSFypx6j8auTds9Sf7EhKVu-Yuq3k_TA37t9rx_BYuaVlr6GSmCvw8XX-y6lSscqPmAWgROBEA1vjsn4ldd90Czt4vVrU-EJKS9Htqtc3VULhCjGDRxY5Vle2tO3RHIu-XU1334s2bibYdKf-GYuW3gcHRBt-DPDaBP9vjanNsKAin-mijG4y_DzQIOUNPVNw3rjbGqh2Sbk65lMWIBv2IEsl_XvToy-wAly5


**Invariantes:**
* Una cantidad no puede ser negativa
* Sólo el propietario puede modificar su despensa
* Un ítem activo no se duplica dentro
de la misma despensa.
* El código de barras de un producto no puede estar repetido en el sistema.
* La fecha de vencimiento de un ítem no puede ser anterior a su fecha de registro.