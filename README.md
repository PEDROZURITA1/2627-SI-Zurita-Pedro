# 2627-SI-Zurita-Pedro

**Seguridad Informática — UEA-L-UFPTI-015**  
**Periodo académico:** 2026–2027 · Prácticas experimentales de escritorio  
**Estudiante:** Pedro Zurita · GitHub [PEDROZURITA1](https://github.com/PEDROZURITA1)

Repositorio de las cuatro entregas incrementales de la asignatura. Cada entrega reúne el informe en formato UEA, la presentación de apoyo, el guion cronometrado del video y las evidencias que respaldan el trabajo.

## Estado de las entregas

| Entrega | Contenido | Estado |
|---|---|---|
| [01 · Fundamentos, entorno organizacional y gestión de riesgos](entregas/entrega-01-fundamentos-y-riesgos/README.md) | Secciones 1, 2 y 3 de la Guía de Prácticas #01 | Completa · video pendiente de enlace |
| [02 · Seguridad web](entregas/entrega-02-seguridad-web/README.md) | Sección 4: análisis de seguridad web y OWASP | Pendiente |
| [03 · Seguridad en bases de datos](entregas/entrega-03-seguridad-bases-datos/README.md) | Sección 5: seguridad de bases de datos y SQLi | Pendiente |
| [04 · Redes LAN/Wi-Fi y propuesta final](entregas/entrega-04-redes-y-propuesta-final/README.md) | Secciones 6 a 9: diseño, simulación y cierre | Pendiente |

## Entrega 01

La primera entrega caracteriza el entorno de **Centro Médico Integral Amazonía Salud (CMIAS)**, una clínica ambulatoria ficticia de Puyo, Pastaza. Incluye el inventario de 32 activos clasificados por confidencialidad, integridad y disponibilidad, el diagrama del entorno tecnológico, la correspondencia con ISO/IEC 27001:2022, ISO/IEC 27002:2022 y NIST CSF 2.0, y una matriz de 24 riesgos con probabilidad, impacto, nivel, prioridad y tratamiento.

Resultados principales:

- Cuatro activos alcanzan criticidad 5,00: historia clínica electrónica, respaldos institucionales, aplicación de historia clínica y Active Directory.
- La matriz registra 14 riesgos críticos, 8 altos y 2 medios. El riesgo R-01 (ransomware sobre la historia clínica y los respaldos) obtiene 25 sobre 25; el promedio es 14,7.
- Con el tratamiento propuesto, el promedio baja a 6,7 (reducción del 54,4 %) y quedan 20 riesgos medios y 4 bajos.
- La madurez NIST CSF 2.0 es 1,5 sobre 4, con meta de 2,8 en doce meses.

Todo el detalle está en el [README de la Entrega 01](entregas/entrega-01-fundamentos-y-riesgos/README.md).

## Estructura del repositorio

```text
.
├── README.md
├── .gitignore
└── entregas/
    ├── README.md
    ├── entrega-01-fundamentos-y-riesgos/
    │   ├── README.md
    │   ├── documento/
    │   ├── presentacion/
    │   ├── guion-video/
    │   └── evidencias/
    ├── entrega-02-seguridad-web/
    ├── entrega-03-seguridad-bases-datos/
    └── entrega-04-redes-y-propuesta-final/
```

Las entregas 02 a 04 conservan las mismas cuatro carpetas y se completarán en las semanas siguientes.

## Cómo revisar los archivos

- Los informes, presentaciones y guiones están en PDF listo para leer; las versiones `.docx`, `.pptx`, `.xlsx`, `.csv`, `.svg` y `.drawio` quedan disponibles para edición.
- El diagrama del entorno se abre con [diagrams.net](https://app.diagrams.net) o la extensión Draw.io de VS Code mediante el archivo `diagrama_entorno_tecnologico.drawio`.
- El libro `mapeo_controles_iso27001_nist.xlsx` reúne el mapeo de controles y el perfil NIST; los archivos `.csv` permiten consultarlo sin Excel.
- El video de cada entrega se aloja fuera de GitHub (OneDrive o Teams) y se enlaza desde el README correspondiente. No se suben archivos MP4 al repositorio.

## Caso de estudio, ética y privacidad

La organización del caso es ficticia. Los nombres, cifras, sistemas y escenarios se construyeron con fines académicos; el repositorio no contiene datos personales reales, contraseñas, información reservada ni diagramas internos de una organización real. No se ejecutaron pruebas, escaneos ni explotación de vulnerabilidades sobre sistemas reales: la valoración es de escritorio y se apoya en la Guía de Prácticas #01 y en las fuentes citadas.

Los textos se redactaron con apoyo de herramientas de inteligencia artificial bajo revisión y responsabilidad del autor.

## Referencias de la asignatura

- International Organization for Standardization. (2022a). *ISO/IEC 27001:2022. Seguridad de la información, ciberseguridad y protección de la privacidad — sistemas de gestión de la seguridad de la información — requisitos*. https://www.iso.org/standard/27001
- International Organization for Standardization. (2022b). *ISO/IEC 27002:2022. Seguridad de la información, ciberseguridad y protección de la privacidad — controles de seguridad de la información*. https://www.iso.org/standard/27002
- National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). https://doi.org/10.6028/NIST.CSWP.29
- Universidad Estatal Amazónica. (2026). *Guía de prácticas #01: Diseño, análisis y evaluación de un esquema integral de seguridad informática* (UEA-L-UFPTI-015). Material del aula virtual.
