

**Operaciones principales del sistema.**
1. Buscar un producto.
2. Agregar un producto a la despensa.
3. Consumir una cantidad de un producto
4. Consultar próximos vencimientos de productos.
5. Actualizar preferencias del usuario.
6. Administrar despensa.

<img width="1478" height="800" alt="image" src="https://github.com/user-attachments/assets/3f08ded5-90c0-4d0a-b8d6-4068523c08f0" />

Version editable: https://www.plantuml.com/plantuml/uml/dLLHJjj04FttAKRveQ06qLyBHPZ4ZIo5E4f2f7vEl1DtmTwDTjS8Md6A_lK6FGSNwsn2Z5CSeHGX6--ysNrlviroPHqQLvL5OE-bMgF14h82hOsSCt9PEKeohMRo1y55uFGQd8QbTawN8AIXp4cjWk04kjqkHCFXD1v6ytW6WtW4W_Gc6IUf3mN16hDxp0awjxP28pL4UMueHqST-1a0mFPKs8KlBsl0L6lNwtdKwqyNf0XXM4dHM5AwN1fQI2kN1OKmO_OgRyIfH5cqh1kzl_eSDDXC3At8aCeaHeKiIJacXqmkLawwfuzPyQw6XEH4IgE2J4vAjv10hkC3Xd2jTK6eNeayDyesCLfKcJjOjpf-TE4oBMIkhz4Oj2tKjdLj2PHeCgpNMoNpVYDftUKMqsiAVgr56s9V-83icfJ5Gy8JHsMDELeyiVs53Y7UlFrUiQhA1c15sNTSU0UKNX931xpvUwVqaHqXK3251HOLfSixoluby825DY5yBJIwndAbVEPX5uwrEyPpcLQEUCiMestbz0rXndExrJ9dNxVKFH8FP9mNVh3qJSZHbIzzm-vQ9zKkoCYLp90dkPw91i39DMkRyxF1mFUjJKObfDFci8WfvMn0e_jQsQfm63ywCkf_hAJ4MalbMXI9ocmAViDsJvHh9ZqokvQvhw_KMTfFedwIZlbI_GOtjwDvCXab_MGG3LgksHFuzF9RSULAFtx03qDlmkrds7X8aeKdsDWKjZwrfq6mktaxNpfmnaTtBixFppg7hi0GrjeIGMylhqxR7yiGK9HI-JeZPpHZExpFv0tgQoo4jtFXNLBDaT_rv8NU-InEKGkyASdFqmVe6jmqEUVaZFSQwWRDukaYuVxuNa3aMyFTUlarvcPDuqawI-RfbAExxioa0jp-OzNS3ikVvSiVfuNsBV6VgyAFg0L1_Ck4nEReq-2A_wpAuYy0


**Invariantes:**
* Una cantidad no puede ser negativa
* Sólo el propietario puede modificar su despensa
* Un ítem activo no se duplica dentro
de la misma despensa.
* El código de barras de un producto no puede estar repetido en el sistema.
* La fecha de vencimiento de un ítem no puede ser anterior a su fecha de registro.