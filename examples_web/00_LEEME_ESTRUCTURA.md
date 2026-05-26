# Estructura organizada para usar en la página web

Este ZIP fue reorganizado para probar la funcionalidad de conversión manteniendo subcarpetas.
La carpeta raíz es `examples_web/`. Al convertirlo en la web, los `.drawio` y `.xml` deberían salir como `.png` respetando esta misma estructura.

## Resumen por carpeta

### `examples_web/01_cloud_y_arquitectura/aws/`
- `aws-internet-of-things.drawio`
- `aws-saas-example.drawio`
- `aws-simple-architecture.drawio`

### `examples_web/01_cloud_y_arquitectura/iot/`
- `industrial-iot-example.drawio`

### `examples_web/02_redes_e_infraestructura/proveedores_y_plataformas/`
- `citrix-hybrid-infrastructure.drawio`
- `citrix_network2.drawio`
- `veaam-network-diagram.drawio`

### `examples_web/02_redes_e_infraestructura/redes_topologias_y_racks/`
- `NetworkDiagram.xml`
- `bus-topology-example.drawio`
- `rack-diagram-simple-server.drawio`

### `examples_web/03_procesos_y_gestion/bpmn/`
- `BPMN.xml`
- `BPMN_2.xml`
- `bpmn-choreography-model.drawio`
- `bpmn-example.drawio`

### `examples_web/03_procesos_y_gestion/planificacion_gantt_kanban/`
- `GanttChart.xml`
- `gantt-table.drawio`
- `kanban-example.drawio`
- `kanban-examples.drawio`

### `examples_web/03_procesos_y_gestion/workflows/`
- `WorkflowFlowchart.xml`

### `examples_web/04_modelado_software/otros_modelos/`
- `class-diagram-example.drawio`
- `gemfile-dependency-graph.drawio`

### `examples_web/04_modelado_software/secuencia/`
- `Sequence.xml`
- `sequence-diagram-examples.drawio`

### `examples_web/04_modelado_software/sysml/`
- `sysml-activity-diagram.drawio`
- `sysml-block-definition-diagram.drawio`
- `sysml-internal-block-diagram.drawio`
- `sysml-package-diagram.drawio`
- `sysml-parametric-diagram.drawio`
- `sysml-requirements-diagram.drawio`

### `examples_web/04_modelado_software/uml/`
- `UMLdiagram.xml`
- `concept-map-uml-diagrams-overview.drawio`
- `uml-activity-example.drawio`
- `uml-class-example.drawio`
- `uml-communication-example.drawio`
- `uml-communications-example.drawio`
- `uml-component-example.drawio`
- `uml-composite-structure-collaboration-use-example.drawio`
- `uml-deployment-example.drawio`
- `uml-interaction-overview-example.drawio`
- `uml-object-example.drawio`
- `uml-package-example.drawio`
- `uml-profile-example.drawio`
- `uml-timing-example.drawio`
- `uml-use-case-example.drawio`

### `examples_web/04_modelado_software/uml/referencias_png_existentes/`
- `uml-package-example.png`

### `examples_web/05_ui_wireframes_y_mockups/`
- `Mock-up_mobile.xml`
- `Wireframe.xml`

### `examples_web/06_negocio_y_estrategia/analisis_estrategico/`
- `5c-marketing-analysis.drawio`
- `SWOT.xml`
- `business-model-canvas-table.drawio`
- `pestel-analysis.drawio`

### `examples_web/06_negocio_y_estrategia/mejora_continua/`
- `ishikawa-fishbone-examples.drawio`

### `examples_web/06_negocio_y_estrategia/organigramas/`
- `OrgChart.xml`

### `examples_web/07_infografias_y_visualizacion/`
- `Infographic.xml`
- `Infographic_2.xml`
- `VennDiagram.xml`
- `infographic-example-1.drawio`
- `infographic-example-2.drawio`
- `infographic-example-3.drawio`
- `infographic-example-4.drawio`
- `infographic-example-5.drawio`
- `infographic-project-steps.drawio`
- `infographic-water-cycle.drawio`
- `t-chart-examples.drawio`
- `timeline-example.drawio`
- `timeline-infographic-shapes-horizontal.drawio`
- `timeline-infographic-shapes-vertical.drawio`

### `examples_web/08_educacion_y_mapas_conceptuales/`
- `Mindmap.xml`
- `maths-examples.drawio`
- `sociogram-example.drawio`

### `examples_web/09_planos_circuitos_y_electricidad/electricidad_y_circuitos/`
- `ElectricalDiagram.xml`
- `circuit-logic-examples.drawio`

### `examples_web/09_planos_circuitos_y_electricidad/planos/`
- `Floorplan.xml`

### `examples_web/10_datos_csv/basicos/`
- `basic.txt`
- `edges.txt`
- `hello-world.txt`
- `labels.txt`
- `styles.txt`

### `examples_web/10_datos_csv/negocio_y_apps/`
- `car-partial-supply-chain.txt`
- `habit-tracker-app-aws.txt`
- `habit-tracker-app-use-case.txt`

### `examples_web/10_datos_csv/redes/`
- `network-topology.txt`

### `examples_web/10_datos_csv/software/`
- `gitflow.txt`

### `examples_web/99_sin_clasificar/`
- `cell-culture-flow.drawio`

## Recomendación de uso

- Subir `examples_ordenado_para_web.zip` a la página.
- Mantener marcado el flag por defecto: `Eliminar archivos .drawio/.xml originales en el ZIP final`.
- Descargar el ZIP convertido y verificar que los PNG quedan en las mismas subcarpetas.
- Desmarcar el flag solo si se quiere conservar también los archivos fuente `.drawio/.xml` junto con los `.png`.
