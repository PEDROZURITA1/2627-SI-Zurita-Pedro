# Entrega 01 — Fundamentos, entorno organizacional y gestión de riesgos

**Asignatura:** Seguridad Informática (UEA-L-UFPTI-015)  
**Periodo:** 2026–2027 · Semanas 4 · Cierre: 20 de diciembre de 2026  
**Autor:** Pedro Zurita · GitHub [PEDROZURITA1](https://github.com/PEDROZURITA1)  
**Caso:** Centro Médico Integral Amazonía Salud (CMIAS), organización ficticia de Puyo, Pastaza, Ecuador.

## Video de la entrega

> **Pendiente de grabación.** Duración prevista: 6:30, según el guion cronometrado de esta carpeta.
>
> Cuando el video esté subido a OneDrive o Teams con permiso de visualización para cualquier persona con el enlace, reemplaza esta línea por la URL:
>
> `https://[enlace-del-video]`

El video no se sube a GitHub. Una vez publicado, el enlace debe abrir sin iniciar sesión.

## Índice de la carpeta

| Carpeta o archivo | Contenido |
|---|---|
| `documento/Informe_Entrega01_CMIAS.pdf` | Informe final en formato UEA y APA 7 (57 páginas). |
| `documento/Informe_Entrega01_CMIAS.docx` | Versión editable del informe. |
| `presentacion/Presentacion_Entrega01_CMIAS.pdf` | 18 diapositivas en 16:9, listas para exponer. |
| `presentacion/Presentacion_Entrega01_CMIAS.pptx` | Versión editable; las notas del orador contienen la narración del video. |
| `guion-video/Guion_Video_Entrega01.pdf` | Guion cronometrado de 6:30, con resumen de tiempos e indicaciones de pantalla. |
| `guion-video/Guion_Video_Entrega01.md` | Misma versión en Markdown para editar o leer en el repositorio. |
| `evidencias/diagrama_entorno_tecnologico.png` | Diagrama del entorno en tamaño de lectura (Figura 2 y Anexo A). |
| `evidencias/diagrama_entorno_tecnologico.svg` | Diagrama vectorial. |
| `evidencias/diagrama_entorno_tecnologico.drawio` | Fuente editable en diagrams.net. |
| `evidencias/fig01_activos_por_categoria.png` | Figura 1: activos por categoría y nivel de criticidad. |
| `evidencias/fig02_mapa_calor_riesgos.png` | Figura 4: mapa de calor de los riesgos inherentes. |
| `evidencias/fig03_riesgo_inherente_vs_residual.png` | Figura 5: riesgo inherente frente al residual. |
| `evidencias/fig04_perfil_nist_csf.png` | Figura 3: perfil de madurez NIST CSF 2.0. |
| `evidencias/inventario_activos.xlsx` | Inventario de 32 activos con C, I, D, NC, propietario y controles (Anexo B). |
| `evidencias/inventario_activos.csv` | Mismo inventario en texto plano. |
| `evidencias/matriz_riesgos.xlsx` | Matriz de 24 riesgos con P, I, NR, tratamiento y residual (Anexo C). |
| `evidencias/matriz_riesgos.csv` | Misma matriz en texto plano. |
| `evidencias/mapeo_controles_iso27001_nist.xlsx` | 36 controles priorizados de ISO/IEC 27001:2022 y perfil NIST CSF 2.0 (Anexo D). |
| `evidencias/mapeo_controles_iso27001.csv` | Mapeo de controles en texto plano. |
| `evidencias/perfil_nist_csf.csv` | Perfil de madurez por función en texto plano. |

## Contenido del informe

| Sección | Páginas | Qué contiene |
|---|---|---|
| 1. Introducción | 3–7 | Antecedentes, fundamentación teórica, justificación, objetivos, alcance y estructura. |
| 2. Desarrollo | 8–32 | Caracterización del entorno y de los activos (2.1), fundamentos y estándares (2.2), gestión del riesgo (2.3). |
| 3. Resultados | 33–37 | Inventario y criticidad, exposición y brechas, cobertura de estándares, prioridades e indicadores, limitaciones. |
| 4. Conclusiones | 38–39 | Respuesta a los objetivos y aprendizajes del avance. |
| 5. Referencias | 40–41 | 11 fuentes en APA 7, orden alfabético y sangría francesa. |
| 6. Anexos | 42–57 | Anexo A: diagrama; B: inventario; C: matriz de riesgos; D: mapeo ISO/NIST; E: escalas; F: glosario y abreviaturas. |

## Resultados principales

- **Activos:** 32 activos en siete categorías. Diez tienen criticidad muy alta, doce alta, nueve media y uno baja. Cuatro alcanzan 5,00: INF-01 (historia clínica electrónica), INF-08 (respaldos institucionales), APP-01 (aplicación HCU) y APP-06 (Active Directory).
- **Riesgos inherentes:** 24 riesgos evaluados; 14 críticos, 8 altos y 2 medios. Promedio de 14,7 sobre 25. R-01 (ransomware sobre la historia clínica y los respaldos) obtiene 25; R-02, R-03 y R-04 obtienen 20.
- **Riesgos residuales:** tras el tratamiento propuesto, 20 riesgos quedan en nivel medio y 4 en bajo; el promedio baja a 6,7, una reducción del 54,4 %. No quedan riesgos críticos ni altos.
- **ISO/IEC 27001:2022:** 93 controles del Anexo A revisados y 36 priorizados; 12 parciales, 1 incipiente y 23 ausentes. El mayor atraso está en los controles organizacionales.
- **NIST CSF 2.0:** madurez promedio de 1,5 sobre 4 (Gobernar 1,6; Identificar 2,0; Proteger 2,2; Detectar 1,1; Responder 0,9; Recuperar 1,2). Meta: 2,8 en doce meses.

## Notas metodológicas

- Criticidad del activo: NC = 0,40·C + 0,35·I + 0,25·D, con C, I y D de 1 a 5. Muy alta ≥ 4,50; alta ≥ 3,50; media ≥ 2,50; baja < 2,50.
- Nivel de riesgo: NR = P × I, con P e I de 1 a 5. Crítico 15–25; alto 10–14; medio 5–9; bajo 1–4. Apetito de riesgo: nivel medio.
- El trabajo es de escritorio y no incluye pruebas sobre sistemas reales. La proyección del riesgo residual es cualitativa.
- El caso, los nombres de la organización, de los proveedores y de las personas son ficticios. El informe se redactó con apoyo de herramientas de inteligencia artificial bajo revisión y responsabilidad del autor.

## Cómo citar esta entrega

Zurita, P. (2026). *Entrega 01: Fundamentos, entorno organizacional y gestión de riesgos* [Informe de prácticas, Universidad Estatal Amazónica]. Repositorio GitHub. https://github.com/PEDROZURITA1/2627-SI-Zurita-Pedro
