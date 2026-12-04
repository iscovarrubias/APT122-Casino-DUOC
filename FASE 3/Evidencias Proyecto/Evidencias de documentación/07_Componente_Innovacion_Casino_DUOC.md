# Componente de innovación - Casinos DUOC UC

Proyecto APT122 - Capstone PTY4614 - Equipo 5: Isabella Covarrubias Jofré y Diego Díaz Parra

## Problema de partida

La propuesta inicial era consultar el menú del casino desde el celular. Por sí sola, esa funcionalidad es un CRUD de menú y no aporta valor diferencial. El levantamiento (entrevista con la encargada del casino, encuesta a 31 estudiantes y consulta a la nutricionista) mostró problemas que un menú publicado no resuelve: la cocina prepara a ojo, los platos se agotan sin aviso y los estudiantes no confían en la información de alérgenos.

## Propuesta de innovación

El proyecto pasa de **publicar el menú** a **gestionar la oferta del casino con datos**:

| Innovación | Qué resuelve | Cómo funciona |
|---|---|---|
| **Predicción de demanda por categoría** | El casino prepara a ojo: algunos días sobra comida y otros se agota temprano. | Sugiere cuántas porciones preparar con un rango mínimo-máximo. Usa los últimos mismos días de la semana y corrige al alza los días en que el plato se agotó, porque lo vendido ese día fue menos que la demanda real. |
| **Validación de la predicción (backtesting)** | Una predicción sin medir no sirve para decidir. | El sistema prueba la predicción contra días pasados y muestra su error promedio comparado con un promedio simple, para saber si realmente aporta. |
| **Hora estimada de agotamiento** | El estudiante llega y el plato ya no está. | Con el ritmo de venta del día y la curva histórica, estima a qué hora se agotará cada plato. |
| **Disponibilidad real en tiempo real** | La planificación mensual no refleja lo que pasa durante el día (confirmado en la entrevista con la encargada del casino). | Cada venta en caja descuenta el stock exacto, y el menú público se actualiza al instante (SSE) mostrando lo que queda y lo agotado. |
| **Personalización por alergias** | Los estudiantes confían poco en la información de alérgenos (2,23/5 en la encuesta, n=31). | El estudiante marca sus alergias y el menú le avisa en los platos que las contienen. La información nutricional se calcula desde los ingredientes y nunca se inventa: si falta un dato, se muestra "No disponible". |
| **Diseño preparado para el concesionario** | El casino lo opera Campomar Ltda., no DUOC, así que no hay acceso garantizado a sus datos de caja. | El modelo distingue el origen de cada venta (real, importada o simulada) y funciona en los tres escenarios (A, B o C) sin rediseñarse. |

## Cómo se valida

- **Backtesting de la predicción:** el sistema compara su error promedio contra un promedio simple sobre días pasados, para comprobar que la predicción realmente aporta.
- **Pruebas automatizadas:** `prediccion.test.js`, `prediccion-publica.test.js` y la suite de rendimiento `rendimiento.bd.test.js` (tiempo real con 300 pantallas conectadas y aviso en menos de 2 segundos).
- **Validación con usuarios:** ver `06_Informe_Validacion_Usuarios_Casino_DUOC.docx` en esta misma carpeta.

## Alcance y limitaciones

La predicción es estadística (promedio ponderado con corrección por agotamientos), no aprendizaje automático. Además, hoy se valida con datos de venta simulados (escenario C). Con datos reales de Campomar (escenarios A o B) solo cambia la fuente de datos.

## Trabajo futuro

- Conectar los datos reales de caja de Campomar Ltda. (escenarios A o B) sin cambiar el modelo de datos.
- Evaluar modelos de aprendizaje automático cuando exista un historial real de ventas suficiente para entrenarlos y compararlos con la predicción actual.
