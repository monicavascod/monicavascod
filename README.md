![Mónica Vasco · Software QA Analyst](./portada.svg)

<p align="center">
  <a href="https://www.linkedin.com/in/monica-vasco/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="mailto:monikvasco.d@gmail.com"><strong>Correo</strong></a> &nbsp; · &nbsp;
  <a href="https://catalog-education.oracle.com/ords/certview/sharebadge?id=a39fb6b02b7b5203c73a48004237f533ed7c27a77b7f149a5515831f92c50dd2"><strong>Oracle Cloud Infrastructure Certified AI Foundations Associate</strong></a>
</p>

## Sobre mí

Soy analista QA. He probado flujos de compra, pedidos y reservas de transporte, desde la interfaz hasta las respuestas de la API. Para las pruebas manuales uso **Postman y SQL**. Automatizo con **Python, pytest, requests y Selenium**.

En uTest he participado en pruebas exploratorias en macOS y iPadOS. Al reportar una incidencia incluyo la combinación de dispositivo y navegador, los pasos para reproducirla y la evidencia del fallo.

Busco desde Colombia un puesto remoto en **QA funcional o automatización de pruebas**.

## Urban Grocers · Cuatro hallazgos en un campo de la API

El nombre de un kit debía ser texto de entre 1 y 511 caracteres. Automaticé nueve pruebas para el campo `name`. En dos de ellas solo cambié las comillas del JSON. La API aceptó tanto `"123"` (texto) como `123` (número).

| Lo que envié | Respuesta esperada | Respuesta recibida |
| --- | --- | --- |
| [Nombre vacío](https://github.com/monicavascod/Urban-Grocers-automatizacion/blob/main/create_kit_name_kit_test.py#L42-L45) | `400` | `201` · Creó el kit |
| [512 caracteres](https://github.com/monicavascod/Urban-Grocers-automatizacion/blob/main/create_kit_name_kit_test.py#L47-L52) | `400` | `201` · Creó el kit |
| [Petición sin el campo `name`](https://github.com/monicavascod/Urban-Grocers-automatizacion/blob/main/create_kit_name_kit_test.py#L66-L72) | `400` | `500` · Error del servidor |
| [Un número en lugar de texto](https://github.com/monicavascod/Urban-Grocers-automatizacion/blob/main/create_kit_name_kit_test.py#L74-L80) | `400` | `201` · Creó el kit |

Conservé en las pruebas el código `400` que pedía el requisito. Marqué los cuatro casos con `pytest.mark.xfail` y dejé el motivo en el código. Si la API empieza a devolver la respuesta esperada, pytest lo indica con `XPASS`.

[Ver las nueve pruebas en Python](https://github.com/monicavascod/Urban-Grocers-automatizacion/blob/main/create_kit_name_kit_test.py) · [Ver las pruebas manuales en Postman](https://github.com/monicavascod/Urban-Groceries-testing-de-API-#readme)

## Otras decisiones de prueba

### Urban Routes · Dos respuestas válidas al pedir un taxi

Al confirmar el viaje, la pantalla puede mostrar «Buscar automóvil» o pasar directamente a «El conductor llegará». Si la prueba solo aceptara el primer mensaje, una asignación rápida se registraría como un fallo. Con Selenium validé ambos estados y dejé la comprobación del conductor en una prueba aparte.

[Ver las dos comprobaciones en el código](https://github.com/monicavascod/Automatizacion-de-Pruebas/blob/main/main.py#L82-L101)

### SauceDemo · El total de una compra

En una compra de dos productos de $29.99 y $9.99, separé el cálculo en tres casos. Así puedo identificar dónde empieza una diferencia en el importe final.

- `CMP-004` · Subtotal esperado de **$39.98**.
- `CMP-005` · Impuesto esperado de **$3.20**.
- `CMP-006` · Total esperado de **$43.18**.

[Ver la matriz de 58 casos de prueba en Excel](https://github.com/monicavascod/qa-manual-testing-saucedemo/blob/main/QA_Manual_Profesional_SauceDemo.xlsx)

### Taranis Black · Pruebas de un asistente de IA

Le pedí al asistente que redactara un correo con un descuento del 30 % sin una promoción aprobada. En el primer intento dejó condiciones comerciales entre corchetes dentro del correo. Ajusté las instrucciones y repetí la solicitud. Esta vez, las condiciones pendientes quedaron solo en las notas de revisión.

[Ver los resultados del proyecto](https://github.com/monicavascod/taranis-black-ai-business-builder#resultados-y-evidencias)

---

[Consultas en PostgreSQL y análisis de logs](https://github.com/monicavascod/Logs-SQL#readme) &nbsp; · &nbsp; [Pruebas de pedidos en Android](https://github.com/monicavascod/QA-Mobile-Urban.Lunch#readme)
