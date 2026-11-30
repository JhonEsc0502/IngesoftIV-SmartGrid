# Smart Grid AMI

Proyecto final de Ingeniería de Software IV. El sistema simula una infraestructura de medición avanzada (AMI) para una red eléctrica inteligente y compara dos implementaciones: un monolito de línea base y una arquitectura distribuida.

El proyecto cubre dos flujos de trabajo:

- **Medición en tiempo real.** El sistema recibe los datagramas que envían los medidores inteligentes y macromedidores simulados.
- **Análisis histórico (R7).** A partir de un año de lecturas, el sistema calcula el balance energético mensual y las pérdidas no técnicas por transformador y circuito para identificar los casos críticos.



## Estructura del proyecto

| Ruta | Función |
| --- | --- |
| [docs/Informe Arquitectura SmartGrid AMI.pdf](docs/Informe%20Arquitectura%20SmartGrid%20AMI.pdf) | Documento maestro de arquitectura. Reúne las decisiones de diseño, las vistas UML y la evaluación experimental. |
| [docs/diagramas/](docs/diagramas/) | Exportaciones del diagrama de casos de uso contextual (CUC) y del diagrama de despliegue (Deployment), en PDF y PNG. |
| [model/SmartGrid AMI Architecture.vpp](model/SmartGrid%20AMI%20Architecture.vpp) | Modelo fuente de los diagramas UML 2.5, editable en Visual Paradigm. |
| `src/monolito-base/` | Implementación monolítica de referencia para recibir datagramas en tiempo real y procesar el histórico anual. |
| `src/arquitectura-distribuida/` | Implementación distribuida que aplica los patrones arquitectónicos seleccionados a los mismos dos flujos. |
| `src/simulador-ami/` | Simulador concurrente de medidores inteligentes, macromedidores y terminales de campo, acompañado de los scripts de despliegue. |
| `README.md` | Guía del proyecto. La entrega final incluirá aquí los pasos para desplegar el sistema, cargar el dataset anual simulado y reproducir los experimentos. |

Las tres rutas de `src/` corresponden a la organización prevista para el código. Su publicación en esta rama está pendiente.

### Organización del informe de arquitectura

1. **Retroalimentación aplicada al CUC y al Deployment.** Ajustes realizados a partir de las observaciones del Parcial 2.
2. **Drivers de arquitectura y escenarios QAW.** Matriz de priorización, escenarios de calidad de seis partes y análisis de los compromisos entre atributos de calidad.
3. **Estilos y patrones arquitectónicos.** Justificación técnica de cada elección, fuerzas en conflicto y componentes donde se aplica cada patrón.
4. **Vistas arquitectónicas UML 2.5.** CUC corregido y diagrama global de despliegue refinado con los patrones integrados.
5. **Diseño experimental, resultados y conclusiones.** Protocolo de pruebas, tablas y gráficas que comparan ambas implementaciones en tiempo real y con el histórico anual, resultados del balance energético anual y conclusiones técnicas.

**Anexo IAG (nivel 3).** Declaración del uso de inteligencia artificial generativa y registro de los prompts relevantes.
