# Smart Grid AMI

Proyecto final de Ingeniería de Software IV. El sistema simula una infraestructura de medición avanzada (AMI) para una red eléctrica inteligente y compara dos implementaciones: un monolito de línea base y una arquitectura distribuida.

El proyecto cubre dos flujos de trabajo:

- **Medición en tiempo real.** El sistema recibe los datagramas que envían los medidores inteligentes, macromedidores y terminales de campo simulados, los persiste y muestra el estado de la red en la consola del COD.
- **Análisis histórico (R7).** A partir de un año de lecturas (757 millones), el sistema calcula el balance energético mensual y las pérdidas no técnicas por transformador y circuito para identificar los casos críticos.

## Estructura del proyecto

| Ruta | Función |
| --- | --- |
| [docs/Informe Arquitectura SmartGrid AMI.pdf](docs/Informe%20Arquitectura%20SmartGrid%20AMI.pdf) | Documento maestro de arquitectura. Reúne las decisiones de diseño, las vistas UML y la evaluación experimental. |
| [docs/diagramas/](docs/diagramas/) | Exportaciones del diagrama de casos de uso contextual (CUC) y del diagrama de despliegue (Deployment), en PDF y PNG. |
| [model/SmartGrid AMI Architecture.vpp](model/SmartGrid%20AMI%20Architecture.vpp) | Modelo fuente de los diagramas UML 2.5, editable en Visual Paradigm. |
| `src/analitica-r7/` | Núcleo del análisis histórico R7: lectura por streaming del dataset, energía mensual por medidor, balance, % de pérdidas y ranking de críticos. Lo comparten ambas implementaciones. |
| `src/monolito-base/` | Monolito: recepción síncrona de datagramas con persistencia en PostgreSQL, consola del COD en tiempo real (MVC + Observer, por zona asignada) y análisis R7 secuencial. |
| `src/arquitectura-distribuida/` | Distribuido: ingesta operativa (gateway, enrutamiento, RabbitMQ, workers con Strategy, persistencia idempotente), análisis R7 Coordinator-Worker por mes, balance en PostgreSQL, API HTTP y despliegue con Docker Compose. |
| `src/simulador-ami/` | Simuladores concurrentes de medidores inteligentes, macromedidores y terminales de campo, con reenvío desde journal. |
| `scripts/r7/` | Ejecución del análisis histórico en ambas arquitecturas y series de mediciones. |
| `scripts/operational/` | Despliegue del tiempo real distribuido, demo de la consola del COD, prueba de integración, pruebas de carga y de confiabilidad. |
| `resultados/r7/` | Resultados del balance energético anual y evidencia de las corridas del histórico (tiempos, CPU, memoria y carga del servidor), monolito vs. distribuido. |
| `resultados/operacional/` | Evidencia del tiempo real: pruebas de carga (`resumen.csv`), confiabilidad con el gateway caído e integración del distribuido. |
| `resultados/graficas/` | Gráficas de las pruebas de carga del tiempo real: monolito vs. distribuido con 1 y 2 workers. |

## Ejecución

Requiere Java 17, Maven y Docker. El dataset anual se procesa en el servidor 205m05 y no se incluye en el repositorio.

| Comando | Qué hace |
| --- | --- |
| `cd src/analitica-r7 && mvn install`, luego `mvn package` en cada módulo | Compila y corre las pruebas: R7 (38), monolito (5) y distribuido (3) |
| `bash scripts/operational/cod_demo_205m05.sh start` | Monolito con PostgreSQL, consola del COD (`admin` / `admin123`) y simuladores enviando datagramas |
| `bash scripts/r7/run_r7_remote.sh <monolito.jar>:<analitica-r7.jar> <config> 4g --monolith` | Análisis histórico del año dentro del monolito |
| `bash scripts/r7/run_r7_distributed_remote.sh <dist> <config> <N>` | Análisis histórico distribuido con N workers sobre RabbitMQ |
| `bash scripts/operational/prueba_integracion_205m05.sh` | Tiempo real distribuido de punta a punta: simuladores, idempotencia, validación y journal |
| `bash scripts/operational/benchmark/serie_carga_205m05.sh <salida>` | Pruebas de carga del tiempo real (monolito vs. distribuido) |
| `bash scripts/operational/benchmark/confiabilidad_205m05.sh <salida>` | Confiabilidad: alarmas `LAST_GASP` con el gateway caído |

### Organización del informe de arquitectura

1. **Retroalimentación aplicada al CUC y al Deployment.** Ajustes realizados a partir de las observaciones del Parcial 2.
2. **Drivers de arquitectura y escenarios QAW.** Matriz de priorización, escenarios de calidad de seis partes y análisis de los compromisos entre atributos de calidad.
3. **Estilos y patrones arquitectónicos.** Justificación técnica de cada elección, fuerzas en conflicto y componentes donde se aplica cada patrón.
4. **Vistas arquitectónicas UML 2.5.** CUC corregido y diagrama global de despliegue refinado con los patrones integrados.
5. **Diseño experimental, resultados y conclusiones.** Protocolo de pruebas, tablas y gráficas que comparan ambas implementaciones en tiempo real y con el histórico anual, resultados del balance energético anual y conclusiones técnicas.

**Anexo IAG (nivel 3).** Declaración del uso de inteligencia artificial generativa y registro de los prompts relevantes.
