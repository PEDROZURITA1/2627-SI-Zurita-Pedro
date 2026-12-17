# Guion del video — Entrega 01 (Sincronizado)
Asignatura: Seguridad Informática (UEA-L-UFPTI-015)
Entrega: 01 — Fundamentos, entorno organizacional y gestión de riesgos
Caso: Centro Médico Integral Amazonía Salud (CMIAS), caso ficticio
Autor: Pedro Zurita
Duración total real: 9:11 (551 segundos)
Extensión de la narración: 879 palabras (≈ 96 palabras por minuto incluyendo transiciones y pausas)
Resumen de tiempos 
N.º	Inicio–fin	Duración	Diapositiva	Bloque	Palabras
1	0:00–0:21	21 s	1	Portada	35
2	0:21–0:36	15 s	2	Ruta de la exposición	27
3	0:36–1:06	30 s	3	La organización	60
4	1:06–1:38	32 s	4	Propósito y alcance	45
5	1:38–2:14	36 s	5	Método de valoración	59
6	2:14–2:58	44 s	6	Inventario de activos	60
7	2:58–3:32	34 s	7	Activos de criticidad 5,00	42
8	3:32–4:04	32 s	8	Diagrama del entorno	64
9	4:04–4:41	37 s	9	Brechas del entorno	55
10	4:41–5:11	30 s	10	Fundamentos de seguridad	50
11	5:11–5:40	29 s	11	ISO/IEC 27001 y 27002	46
12	5:40–6:09	29 s	12	NIST CSF 2.0	50
13	6:09–6:48	39 s	13	Los diez riesgos de mayor nivel	62
14	6:48–7:12	24 s	14	Mapa de calor	45
15	7:12–7:58	46 s	15	Tratamiento y prioridad	61
16	7:58–8:24	26 s	16	Resultado esperado	42
17	8:24–8:58	34 s	17	Conclusiones	56
18	8:58–9:11	13 s	18	Cierre	20
Total	0:00–9:11	551 s	18		879
Guion cronometrado

Bloque 1. Portada (0:00–0:21, 21 s, diapositiva 1)

Buenas tardes. Soy Pedro Zurita y presento la Entrega 01 de Seguridad Informática: fundamentos, entorno organizacional y gestión de riesgos. El caso es ficticio: el Centro Médico Integral Amazonía Salud, una clínica ambulatoria de Puyo.

En pantalla: Portada. Cámara encendida en la esquina superior derecha; el título de la entrega queda visible.

Bloque 2. Ruta de la exposición (0:21–0:36, 15 s, diapositiva 2)

La exposición recorre cuatro bloques: contexto y organización; activos, diagrama y fundamentos; estándares ISO y NIST; y riesgos con su tratamiento.

En pantalla: Diapositiva 2, tarjetas 01 a 04.

Bloque 3. La organización (0:36–1:06, 30 s, diapositiva 3)

CMIAS es una clínica privada ficticia ubicada en Puyo, Pastaza. Funciona en un edificio de tres plantas, atiende de lunes a sábado y reúne a 78 funcionarios con 12 médicos externos. Su operación diaria depende de la historia clínica electrónica, el laboratorio, la farmacia y la facturación. El área de TI tiene solo tres personas y depende directamente de Gerencia.

En pantalla: Diapositiva 3. Cifras 78, 12, 48 000 y 3 en las tarjetas derechas.

Bloque 4. Propósito y alcance (1:06–1:38, 32 s, diapositiva 4)

Propósito y alcance. El objetivo del avance es caracterizar ese entorno, clasificar los activos según confidencialidad, integridad y disponibilidad, y evaluar los riesgos para justificar prioridades de tratamiento. El enfoque es descriptivo-analítico, combina escalas cualitativas y cuantitativas, y se desarrolla en escritorio, sin pruebas sobre sistemas reales.

En pantalla: Diapositiva 4. Banda superior y las tres tarjetas de objetivos.

Bloque 5. Método de valoración (1:38–2:14, 36 s, diapositiva 5)

Método de valoración. Para valorar los activos usé la fórmula NC igual a 0,40 por confidencialidad, más 0,35 por integridad, más 0,25 por disponibilidad, con escalas de 1 a 5. Para los riesgos usé el nivel de riesgo igual a probabilidad por impacto. La dirección fijó un apetito de riesgo medio: todo riesgo alto o crítico exige tratamiento documentado.

En pantalla: Diapositiva 5. Fórmulas de valoración y banda inferior del apetito de riesgo.

Bloque 6. Inventario de activos (2:14–2:58, 44 s, diapositiva 6)

Inventario de activos. El inventario reúne 32 activos en siete categorías: información, aplicaciones, hardware, red, servicios en la nube, instalaciones y personas. Diez tienen criticidad muy alta, doce alta, nueve media y uno baja. En la figura se ve que la información y las aplicaciones concentran la criticidad máxima; el hardware y la red aparecen más abajo porque valen por lo que sostienen.

En pantalla: Diapositiva 6. Figura 1 y barras de distribución de la derecha.

Bloque 7. Activos de criticidad 5,00 (2:58–3:32, 34 s, diapositiva 7)

Activos de criticidad 5,00. Los cuatro activos con criticidad 5,00 son la historia clínica electrónica, los respaldos institucionales, la aplicación de historia clínica y Active Directory. Ninguno es un equipo: son información, software e identidad. Por eso priorizar solo comprando hardware no resolvería el problema.

En pantalla: Diapositiva 7. Tabla con las cuatro primeras filas de criticidad 5,00 y la frase inferior.

Bloque 8. Diagrama del entorno (3:32–4:04, 32 s, diapositiva 8)

Diagrama del entorno. La figura del entorno muestra la situación de diciembre de 2026. En línea continua está lo que existe: la red plana con tres VLAN, el clúster Hyper-V de dos nodos, el NAS y el portal de citas. En línea discontinua aparecen las brechas y los controles propuestos: segmentación, MFA, EDR, copia inmutable y monitoreo. El diagrama completo y editable está en el repositorio.

En pantalla: Diapositiva 8. Diagrama de red, zona de servidores y red inalámbrica.

Bloque 9. Brechas del entorno (4:04–4:41, 37 s, diapositiva 9)

Brechas del entorno. La caracterización deja cuatro brechas. Hay nueve cuentas genéricas compartidas y MFA solo en Microsoft 365. El NAS de respaldo está en la misma sala que los servidores y nunca se probó una restauración. Solo hay tres VLAN de siete, con un SSID heredado y RDP abierto. Y 26 equipos conservan privilegios de administrador local.

En pantalla: Diapositiva 9. Las cuatro tarjetas de brechas en orden.

Bloque 10. Fundamentos de seguridad (4:41–5:11, 30 s, diapositiva 10)

Fundamentos de seguridad. Al aplicar los fundamentos de seguridad, el patrón se repite: hay controles aislados, pero no una arquitectura que los sostenga. La confidencialidad depende de permisos por área y no por rol, la integridad no tiene firma electrónica clínica y la trazabilidad queda dispersa. La brecha es de diseño y operación.

En pantalla: Diapositiva 10. Tabla de principios y frase inferior.

Bloque 11. ISO/IEC 27001 y 27002 (5:11–5:40, 29 s, diapositiva 11)

Con ISO/IEC 27001:2022 revisé los 93 controles del Anexo A y prioricé 36 para este avance. Doce están implementados parcialmente, uno es incipiente y 23 no existen. El mayor atraso está en los controles organizacionales: once ausentes en políticas, roles y gestión de proveedores.

En pantalla: Diapositiva 11. Cifras 93, 36 y 12 · 1 · 23, y tabla del Anexo A.

Bloque 12. NIST CSF 2.0 (5:40–6:09, 29 s, diapositiva 12)

Con NIST CSF 2.0 asigné una madurez de 0 a 4 a cada función. El promedio actual es 1,5. Gobernar, Identificar y Proteger están entre 1,6 y 2,2; Detectar, Responder y Recuperar están por debajo de 1,2. La meta es 2,8 en doce meses.

En pantalla: Diapositiva 12. Gráfico de radar y barras de las funciones.

Bloque 13. Los diez riesgos de mayor nivel (6:09–6:48, 39 s, diapositiva 13)

La matriz evalúa 24 riesgos: catorce críticos, ocho altos y dos medios. El promedio es 14,7 sobre 25, por encima del apetito de riesgo. R-01, ransomware sobre la historia clínica y los respaldos, alcanza el máximo de 25. Le siguen phishing con robo de credenciales, inyección SQL en el portal de citas y acceso indebido por personal interno, con 20.

En pantalla: Diapositiva 13. Tabla de los diez riesgos de mayor nivel y línea de totales.

Bloque 14. Mapa de calor (6:48–7:12, 24 s, diapositiva 14)

El mapa de calor muestra que el problema es cotidiano: las celdas de probabilidad 4 e impacto 4, y de 3 por 4, concentran doce riesgos. Y los riesgos se refuerzan: un phishing exitoso puede llevar a robo de credenciales, VPN, movimiento lateral y ransomware.

En pantalla: Diapositiva 14. Celdas 4×4 y 3×4, y recuadro de R-01.

Bloque 15. Tratamiento y prioridad (7:12–7:58, 46 s, diapositiva 15)

El tratamiento se organiza en tres horizontes. En los primeros treinta días: MFA, eliminar cuentas genéricas, cerrar RDP, copia inmutable y acceso físico controlado. Entre 31 y 90 días: segmentación, WPA3-Enterprise, EDR, MDM, WAF y DLP. Entre 91 y 180 días: plan de respuesta, registro centralizado, derechos del titular, continuidad y capacitación. La prioridad combina riesgo, criticidad y exposición legal.

En pantalla: Diapositiva 15. Tres columnas de horizontes y regla de prioridad.

Bloque 16. Resultado esperado (7:58–8:24, 26 s, diapositiva 16)

Con el tratamiento, el nivel promedio baja de 14,7 a 6,7, una reducción del 54,4 %. Los catorce riesgos críticos desaparecen y quedan veinte medios y cuatro bajos. Es una proyección cualitativa; el riesgo residual se monitorea con diez indicadores.

En pantalla: Diapositiva 16. Figura 5 y tarjetas de la derecha.

Bloque 17. Conclusiones (8:24–8:58, 34 s, diapositiva 17)

Conclusiones. El inventario y el diagrama muestran una dependencia crítica de la historia clínica, Active Directory y los respaldos. La brecha no es de herramientas: es de configuración y gobernanza. ISO y NIST coinciden en que la madurez organizacional es el cuello de botella. El siguiente paso es un sistema de gestión con política aprobada y seguimiento.

En pantalla: Diapositiva 17. Las cuatro tarjetas de conclusiones (01 a 04).

Bloque 18. Cierre (8:58–9:11, 13 s, diapositiva 18)

Muchas gracias por su atención. El informe, los anexos, las diapositivas y este guion están en el repositorio adjunto en el deber. Muchas gracias.

En pantalla: Diapositiva 18. Cierre con el enlace del repositorio visible.
