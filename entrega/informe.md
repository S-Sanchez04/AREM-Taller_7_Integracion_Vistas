# 📄 Informe Técnico del Taller

## 🔖 Nombre del Taller
Taller 7 - Integración de Vistas de Arquitectura

## 👥 Integrantes del equipo
- Santiago Sánchez
- Mateo González

## 🧠 Descripción general del trabajo
El objetivo de este taller fue integrar todas las vistas arquitectónicas desarrolladas previamente para el cliente real Macondo Softwares. La meta consistió en crear un tablero unificado donde se relacionaran las vistas de negocio, información, aplicaciones, infraestructura y seguridad, mostrando la coherencia general de la arquitectura y cómo soporta el objetivo central: mejorar el proceso de reporting que Macondo realiza mensualmente para Claro.

## 🔧 Proceso de desarrollo
El proceso inició recopilando todas las vistas generadas durante los talleres previos: diagrama de contexto, contenedores, infraestructura, BPMN AS-IS, BPMN TO-BE y análisis STRIDE. A partir de estas vistas, se construyó una narrativa que explica el problema actual, las oportunidades de mejora y la solución arquitectónica propuesta.

Las herramientas usadas fueron Draw.io para el tablero integrado y documentación previa en PDF y DOCX que sirvió como insumo. Comenzamos ubicando la vista de contexto en la parte superior para presentar el dominio del cliente. Luego, alineamos la vista de contenedores y el modelo BPMN AS-IS para mostrar el proceso actual. Posteriormente, se ubicó el TO-BE como transformación del modelo actual. En la parte inferior se incluyeron las vistas de infraestructura y seguridad, mostrando el soporte técnico del estado objetivo.

## 🧩 Análisis del modelo propuesto
El modelo integrado está estructurado como un flujo que va de lo general a lo específico:

- La **vista de contexto** muestra el ecosistema general de Macondo y el rol de Claro en el proceso.
- La **vista de contenedores** evidencia cómo las herramientas internas soportan el flujo de informes y dónde aparecen los cuellos de botella.
- El **BPMN AS-IS** representa el proceso actual, incluyendo manualidad, falta de trazabilidad y comunicación informal.
- El **modelo TO-BE** evidencia la solución basada en automatización con Power Automate, plantillas estándar, roles definidos y trazabilidad.
- La **vista de infraestructura** permite comprender los requerimientos técnicos del TO-BE.
- La **vista de seguridad (STRIDE)** confirma que los principales riesgos del AS-IS se mitigan con los controles propuestos en el TO-BE.

El modelo integra todas las necesidades del cliente: orden, trazabilidad, reducción de reprocesos, seguridad y consistencia en los informes. Los supuestos principales fueron: (1) acceso limitado a detalles profundos de infraestructura real de Macondo y (2) que los datos del informe son provistos por diferentes equipos sin una plataforma centralizada.

## 📈 Diagrama final entregado
> Ver archivo: `tablero-integrado-cliente.drawio`  
> Ubicado en la carpeta `/entrega/` del repositorio.

## 📋 Tabla de actores, entidades o componentes (si aplica)

| Nombre del elemento | Tipo | Descripción | Responsable |
|---------------------|------|-------------|-------------|
| Cliente Claro        | Actor | Recibe el informe mensual y valida el entregable | Macondo |
| Equipo de Operaciones | Rol | Recolecta datos para el informe | Macondo |
| Power Automate        | Sistema | Automatiza la consolidación de datos y generación del informe | TI |
| Plantilla Estandarizada | Artefacto | Documento base para el reporte mensual | DO / DS |
| Tablero de Control | Aplicación | Punto central de trazabilidad en TO-BE | TI |

## 🔍 Investigación complementaria
### Tema investigado:
Integración de vistas arquitectónicas y buenas prácticas en presentación de modelos (C4, BPMN y STRIDE).

### Resumen:
Se revisaron ejemplos de integración de vistas arquitectónicas en documentación corporativa y marcos como C4 Model y ArchiMate. La integración de vistas permite garantizar que el diseño técnico responde de manera alineada al flujo de negocio. También se estudiaron buenas prácticas de documentación, como el uso de narrativas de arriba hacia abajo (top–down) y la necesidad de incluir modelos dinámicos (BPMN), estructurales (C4), técnicos (infraestructura) y de riesgos (STRIDE). Esto permitió aterrizar la propuesta de Macondo en un esquema claro, conectado y coherente.

## 📚 Referencias
- [1] Brown, Simon. *The C4 Model for Software Architecture*. 2020.
- [2] OMG. *Business Process Model and Notation (BPMN) Specification*. https://www.omg.org/spec/BPMN/
- [3] Microsoft Docs. *Power Automate Architecture and Patterns*.
- [4] Microsoft. *Threat Modeling with STRIDE*.  
- [5] Documento Explicativo de Diagramas y Seguridad — Proyecto AREM (Equipo Macondo).
- [6] Entrega 3 - Propuesta de Arquitectura Macondo (Documentos PDF proporcionados por el cliente).

---

_Este documento hace parte de la entrega del Taller 7 del curso AREM - Arquitectura Empresarial - Universidad de La Sabana._
