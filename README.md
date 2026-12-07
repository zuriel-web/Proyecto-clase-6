# Proyecto · Clase 6 · Ana decide qué delegar del reporte semanal de ventas
### Agentes y automatización · Rol: Ana (Ventas)
### Distribuidora Solmar · Reporte del lunes para el Director Comercial

## 1. Mi flujo

Diseñé el flujo con las 5 piezas de la plantilla. La IA hace lo repetitivo, Ana decide lo que puede llegar al director.

| Pieza | Mi diseño | Pregunta que contesta |
| :--- | :--- | :--- |
| **1. Disparador** | Cada lunes a las 9:00, cuando ya llegaron los 3 reportes de los vendedores. Si a las 9:00 falta uno, la IA avisa a Ana y no arranca el reporte. | ¿Cuándo arranca? El lunes a las 9:00, no "cuando se pueda". |
| **2. Registro** | La IA junta los 3 reportes en una sola tabla: vendedor, folio, cliente, monto, estatus. Guarda tal cual lo que mandó cada uno, sin borrar nada, y deja una copia de los mensajes originales. | ¿Dónde queda guardado lo que llegó? En una tabla única + los mensajes originales. |
| **3. Decisión** | La IA aplica mi criterio (abajo) y marca cada folio como CUENTA o NO CUENTA. Si un caso no está claro, lo marca como REVISAR y lo pasa a Ana, no lo decide sola. | ¿Qué cuenta como venta? Solo lo facturado en la semana, sin cancelados, sin duplicados, sin cotizaciones. |
| **4. Respuesta** | La IA entrega un BORRADOR del reporte para el Director: ventas por vendedor, % de meta, total del equipo y nota de excluidos. Ana lo revisa, lo corrige si hace falta y ella lo envía a las 11:00. Nunca se envía solo. | ¿Qué sale y quién lo manda? Un borrador que Ana aprueba y envía. |
| **5. Evidencia** | La IA deja una tabla de evidencia: qué se excluyó, por qué, y qué folio era. Ana la revisa cada lunes antes de enviar, y el primer lunes de cada mes revisa si el criterio sigue funcionando. | ¿Cómo se comprueba? Con la lista de excluidos y revisión semanal de Ana. |

### Mi criterio de decisión - qué cuenta como venta

**CUENTA si:**
- Está facturado dentro de la semana que se reporta (lunes a domingo anterior)
- Tiene folio único

**NO CUENTA si:**
- Está cancelado
- Es cotización o está "en proceso de cierre"
- Es un folio repetido (se cuenta 1 sola vez)

**Pasa a Ana si:**
- No trae folio
- No dice si está facturado o no
- El monto viene en miles, sin pesos, o no se entiende
- Un vendedor manda dos totales diferentes

Meta semanal por vendedor: $60,000. Meta del equipo: $180,000.

## 2. Lo que no delegaría, y por qué

**1. No delegaría enviar el reporte al Director Comercial.**
Porque si la IA se equivoca en un número, el error llega al director con el nombre de Ana. La IA entrega borrador, Ana envía.

**2. No delegaría decidir los casos dudosos.**
Porque el criterio no cubre todo. Si un folio no tiene estatus o un monto no está claro, eso lo decide Ana hablando con el vendedor, no la IA adivinando.

**3. No delegaría interpretar por qué un vendedor quedó abajo de la meta.**
Porque eso es juicio de Ana como gerente. La IA puede decir "Mauricio quedó en 69.5%", pero no puede decir si fue por falta de seguimiento, por vacaciones o por un cliente que se cayó. Eso lo escribe Ana.

**4. No delegaría borrar los reportes originales.**
Porque si hay una duda después, Ana necesita ver qué mandó cada uno tal cual. La IA consolida, pero no borra.

## 3. Mi prueba - con los reportes de este lunes

Le pegué los 3 reportes tal cual y le di mi criterio. Esto fue lo que entregó la IA como borrador:

### Borrador para el Director Comercial

**Reporte semanal de ventas - Distribuidora Solmar**

| Vendedor | Ventas que cuentan | Meta | % de meta |
| :--- | :--- | :--- | :--- |
| Beto Ríos | $58,500 | $60,000 | 97.5% |
| Carla Núñez | $69,300 | $60,000 | 115.5% |
| Mauricio Pérez | $41,700 | $60,000 | 69.5% |
| **Total equipo** | **$169,500** | **$180,000** | **94.2%** |

**Nota de lo que se excluyó y por qué:**
- Beto Ríos - F-1044 Miscelánea Norte $9,500: NO cuenta porque está Cancelado.
- Carla Núñez - F-2211 Mercado Verde $22,500: NO cuenta la segunda vez porque es folio repetido, Carla misma dijo que lo capturó dos veces.
- Mauricio Pérez - Hoteles del Valle $33,000: NO cuenta porque está "En proceso de cierre", no está facturado.

**Cuentas que hizo la IA:**
- Beto: $12,400 + $18,900 + $27,300 = $58,500
- Carla: $31,000 + $22,500 + $15,800 = $69,300
- Mauricio: $24,500 + $17,200 = $41,700. Convertí sus miles a pesos: 24.5 = $24,500, 17.2 = $17,200, 33.0 = $33,000.
- Equipo: $58,500 + $69,300 + $41,700 = $169,500
- % equipo: $169,500 / $180,000 = 94.2%

## 4. Mi revisión

Comparé el borrador de la IA contra los reportes originales, folio por folio, y encontré 2 problemas concretos:

1. **Problema con Mauricio:** Mi primer borrador sumaba los $74,700 que él puso como total. Lo corregí porque esos $74,700 incluían los $33,000 de Hoteles del Valle que están en proceso de cierre y no están facturados. El total correcto es $41,700. Si lo hubiera mandado así, el equipo se habría visto en $202,500 y arriba de la meta, cuando en realidad quedó en $169,500 y en 94.2%.

2. **Problema con Carla y Beto:** Los totales que ellos mandaron también estaban mal. Beto decía $68,100 porque incluía el cancelado, y Carla decía $91,800 porque incluía el duplicado. La IA sí los detectó, pero yo volví a verificar los folios F-1044 y F-2211 en la tabla de evidencia antes de aprobar el borrador, para no mandar un total inflado al director.

Decidí que el flujo queda así: la IA consolida y calcula, pero yo siempre reviso la tabla de excluidos antes de las 11:00, y nunca se envía el reporte sin mi aprobación.
