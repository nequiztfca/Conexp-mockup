# 01_MOD_Alta_Promocion

Texto recibido 2026-12-01, guardado tal cual.

=================================================================

DOCUMENTO BASE DE CONOCIMIENTO: SISTEMA DE CAPTURA - ALTA DE PROMOCIONES

Contexto Institucional: Gestión Jurisdiccional y Administrativa (TFCA)

Propósito: Especificación Funcional, Reglas de Negocio y Auditoría de Proceso

=================================================================

1. CONTEXTO Y ALCANCE DEL MÓDULO

El módulo "Alta de promociones" corresponde a la ventanilla digital (Oficialía de Partes) encargada de recibir, clasificar, vincular y turnar escritos iniciales o de seguimiento dentro de procesos laborales, sindicales o administrativos.

--------------------------------------------------------------------------------

2. FLUJO OPERATIVO DE CAPTURA

--------------------------------------------------------------------------------

Paso 0: Captura en el Sistema / Registro de Entrada ("Fecha del escrito")

El operador (capturista) inicia el registro de entrada verificando el sello de recepción automático del sistema (fecha y hora del servidor) y capturando manualmente el campo:

- Fecha del escrito: Fecha plasmada por el promovente en el cuerpo o calce del documento físico presentado en ventanilla (distinta a la fecha de recepción oficial) (Se captura en automático en el servidor).

Paso 1: Clasificación del Expediente ("Tipo de expediente")

El operador selecciona la naturaleza jurídica del asunto:

- L - EXPEDIENTE LABORAL

- O - OTROS

- R - REGISTRO SINDICAL

- V - REGISTRO DE PODERES

Paso 2: Clasificación del Escrito ("Tipo de promoción") (se respeta numeracion en el ddl)

El operador define la acción procesal del documento recibido:

- 1 - PROMOCIÓN DE IMPULSO PROCESAL

- 2 - DEMANDA INICIAL

- 3 - DEMANDA DE AMPARO

- 4 - PROMOCIÓN

Paso 3: Vinculación o Apertura de Trámite (Comportamiento Dinámico)

- Flujo A (Trámite Nuevo): Al elegir "2 - DEMANDA INICIAL", el sistema oculta los campos de Expediente y Año, y despliega el interruptor "CONVENIOS CONCILIADORES".

- Flujo B (Trámite Subsecuente): Al elegir las opciones 1, 3 o 4, el sistema habilita los campos numéricos "Expediente" y "Año" (formato: [Número] / [Año]).

Paso 4: Identificación de Partes y Turno

- Promovió: Selección de la calidad jurídica de quien presenta el escrito (ej. "1 - ACTOR", demandada, tercerista o autoridad).

- Turno a: Asignación del área jurisdiccional o administrativa destino:

* Salas: 1 - PRIMERA SALA, 2 - SEGUNDA SALA, 25 - QUINTA SALA, 26 - SEXTA SALA, 27 - SEPTIMA SALA, 28 - OCTAVA SALA (y salas intermedias en catálogo).

* Áreas Operativas y de Apoyo: 0 - ARCHIVO (turno inicial automático en Demanda Inicial, Juicio Directo; no seleccionable manualmente), 10 - MODULO DE TRANSPARENCIA, 11 - RECURSOS HUMANOS, 12 - DIRECCION GENERAL DE ADMINISTRACION, 13 - PROCURADURIA, 14 - PRESIDENCIA, 15 - EXPEDIENTE LABORAL TFCA DEVUELTO, 16 - COORD.ARCHIVO, 17 - OFICIALIA DE PARTES, 18 - CONCILIADORES, 19 - CONTRALORIA INTERNA, 20 - DIRECCION DE RECURSOS MATERIALES.

Paso 5: Descripción Documental, Partes y Privacidad (Criterio Operativo)

- Contenido: Síntesis del petitorio o tipo de escrito presentado (ej. "DEMANDA INICIAL").

- Anexos: Registro detallado de la documentación entregada por la parte promovente y cotejada/revisada físicamente por los Oficiales de Partes (pruebas, traslados, poderes, identificaciones).

- Observaciones: Campo utilizado operativamente para capturar los nombres completos de las partes involucradas (Nombre del Actor y Nombre del Demandado), además de incidencias de recepción.

- Protección de datos personales: Interruptor booleano para marcar expedientes con información sensible o confidencial.

Paso 6: Acciones de Control (Barra Inferior)

- Guardar (Disquete): Persiste el registro y genera folio/turno.

- Duplicar (Hojas superpuestas): Clona los metadatos para captura masiva de promociones similares.

- Limpiar (Goma): Reinicia el formulario a su estado inicial.

- Acuse / Portapapeles (Tabla con clip): Genera o copia el comprobante de recepción.

--------------------------------------------------------------------------------

3. MATRIZ DE REGLAS DE NEGOCIO (RN)

--------------------------------------------------------------------------------

RN-01 (Exclusividad de Folio Inicial):

Si [Tipo de promoción] == "2 - DEMANDA INICIAL", el sistema NO debe permitir la captura manual de [Expediente] ni [Año], ya que el número de expediente nuevo debe ser asignado automáticamente por el motor de turnos al guardar.

RN-02 (Obligatoriedad de Vínculo Procesal):

Si [Tipo de promoción] IN ("1 - PROMOCIÓN DE IMPULSO PROCESAL", "3 - DEMANDA DE AMPARO", "4 - PROMOCIÓN"), los campos [Expediente] y [Año] son estrictamente obligatorios y deben validar su existencia previa en la base de datos antes de permitir el guardado. (Respetar ordenamiento en el DDL).

RN-03 (Enrutamiento por Convenio Conciliatorio):

Si [Tipo de promoción] == "2 - DEMANDA INICIAL" y el interruptor [CONVENIOS CONCILIADORES] está ACTIVO (True), el campo [Turno a] debe preseleccionar o restringirse a "18 - CONCILIADORES" para evitar errores de turno hacia Salas ordinarias.

RN-04 (Coherencia entre Tipo de Expediente, Promoción y Turno):

- Si [Tipo de promoción] == "2 - DEMANDA INICIAL" y [CONVENIOS CONCILIADORES] == False (Juicio Directo), el sistema debe asignar automáticamente como [Turno a] a "0 - ARCHIVO" y mostrar la insignia "Turno inicial automático (Archivo)". El "0 - ARCHIVO" no debe ofrecerse como opción manual en el catálogo de [Turno a].

- Si [Tipo de promoción] == "2 - DEMANDA INICIAL" y [CONVENIOS CONCILIADORES] == True, aplica RN-03: [Turno a] se restringe a "18 - CONCILIADORES".

- En los demás tipos de promoción, el sistema debe bloquear el envío a "15 - EXPEDIENTE LABORAL TFCA DEVUELTO" o áreas administrativas no aplicables.

- Si [Tipo de expediente] == "R - REGISTRO SINDICAL" o "V - REGISTRO DE PODERES", el destino en [Turno a] debe corresponder al área registral/secretaría competente.

> Actualización 2026-12-08: el primer punto sustituye la redacción anterior de RN-04, que bloqueaba el envío de una Demanda Inicial a "0 - ARCHIVO" y exigía un turno a Sala Jurisdiccional. El turno inicial automático a "0 - ARCHIVO" (Juicio Directo) y a "18 - CONCILIADORES" (Convenio) ya está implementado en `01_MOD_Alta_Promocion.html` (commit `945145f`).

RN-05 (Integridad del Campo Año):

El campo [Año] debe aceptar únicamente valores numéricos de 4 dígitos (YYYY), mayores o iguales al año de creación del tribunal y menores o iguales al año fiscal en curso.

RN-06 (Obligatoriedad de Campos Críticos):

No se puede ejecutar la acción [Guardar] si alguno de los siguientes campos está vacío: [Fecha del escrito], [Tipo de expediente], [Tipo de promoción], [Promovió], [Turno a] o [Contenido].

RN-07 (Prevención de Duplicidad Accidental):

Al utilizar el botón [Duplicar], el sistema debe copiar [Fecha del escrito], [Tipo de expediente], [Tipo de promoción], [Expediente], [Año] y [Turno a], pero debe limpiar o exigir confirmación en [Contenido], [Anexos] y [Observaciones] para evitar registros idénticos por error humano.

RN-08 (Tratamiento de Datos Personales):

Dado que en [Observaciones] se registran nombres de personas físicas (Actor) y en [Contenido]/[Anexos] pueden adjuntarse documentos sensibles (médicos, menores de edad, transparencia), el sistema debe exigir la validación explícita del interruptor [Protección de datos personales] antes de guardar.

RN-09 (Identificación de Partes en Demanda Inicial):

Cuando [Tipo de promoción] == "2 - DEMANDA INICIAL", es obligatorio registrar la denominación del Actor y del Demandado (actualmente capturados en [Observaciones]) como requisito indispensable para la generación del acuse y la carátula del expediente.

RN-10 (Cotejo de Anexos en Ventanilla):

El contenido registrado en [Anexos] constituye la fe pública de recepción del Oficial de Partes; cualquier discrepancia entre lo anunciado en el escrito y lo entregado físicamente debe asentarse explícitamente antes de emitir el acuse.

RN-11 (Consistencia Cronológica de "Fecha del escrito"):

El campo [Fecha del escrito] es obligatorio en el registro de entrada y debe cumplir con:

- No puede ser posterior a la fecha actual de recepción del sistema ([Fecha del escrito] <= [Fecha de recepción del sistema]).

- No puede ser anterior al año de creación del tribunal (1963) ni al año de apertura del expediente vinculado en trámites subsecuentes (salvo excepción justificada en observaciones).

RN-12 (Migración — CAT_AREAS con dos columnas):

Al ser una migración, CAT_AREAS manejará dos columnas para mapear el catálogo actual con el catálogo nuevo durante la transición. Los nombres exactos de las columnas quedan pendientes de definir.

--------------------------------------------------------------------------------

4. AUDITORÍA DE PROCESO, RIESGOS Y RECOMENDACIONES (AUD)

--------------------------------------------------------------------------------

AUD-01 | DESNORMALIZACIÓN DE PARTES PROCESALES EN CAMPO DE TEXTO LIBRE (Severidad: Crítica)

- Hallazgo: El formulario carece de campos estructurados para "Actor" y "Demandado". Operativamente, los Oficiales de Partes capturan ambos nombres dentro del campo de texto libre "Observaciones".

- Riesgo: Imposibilidad de realizar búsquedas indexadas precisas por nombre de actor o dependencia demandada, alto riesgo de errores tipográficos, imposibilidad de detectar homonimias o litispendencia automáticamente, y contaminación de un campo destinado a incidencias físicas.

- Recomendación: Incorporar una sección estructurada de "Partes" (visible al seleccionar "2 - DEMANDA INICIAL") con campos separados para [Actor(es)] (Nombre/Apellido Paterno/Materno) y [Demandado(s)] (catálogo de dependencias/entidades), liberando "Observaciones" exclusivamente para notas de recepción.

AUD-02 | RIESGO EN ENRUTAMIENTO Y SELECCIÓN POR DEFECTO EN "TURNO A" (Severidad: Alta)

- Hallazgo: La primera opción disponible en el catálogo "Turno a" es "0 - ARCHIVO", mezclada con Salas Jurisdiccionales y áreas administrativas internas (Recursos Humanos, Contraloría, etc.).

- Riesgo: Como se evidencia en los flujos de captura de "Demanda Inicial", un operador puede seleccionar o dejar "0 - ARCHIVO" por error de desplazamiento, enviando una demanda nueva directamente al archivo muerto en lugar de turnarla a una Sala o a Conciliadores.

- Recomendación: Eliminar "Seleccione..." como valor vacío que permita avanzar, filtrar dinámicamente "Turno a" según "Tipo de expediente" y "Tipo de promoción" (Regla RN-04), y ordenar las Salas numéricamente (1, 2, 3... en lugar de alfabéticamente donde 10, 11 y 20 preceden a la Segunda Sala).

> Actualización 2026-12-08: el riesgo de selección por error quedó atendido de otra forma — "0 - ARCHIVO" ya no se ofrece como opción manual en el catálogo de "Turno a"; es el turno inicial automático de la Demanda Inicial en Juicio Directo según la RN-04 actualizada, y con Convenio Conciliador el turno automático es "18 - CONCILIADORES" (RN-03).

AUD-03 | RIESGO DE INTEGRIDAD EN CAPTURA DE EXPEDIENTE Y AÑO (Severidad: Alta)

- Hallazgo: El campo "Expediente" utiliza controles numéricos con flechas (input type="number") y el campo "Año" carece de máscara de captura de 4 dígitos.

- Riesgo: Un movimiento accidental con la rueda del ratón (scroll) modifica el número de expediente antes de guardar, vinculando una promoción subsecuente al juicio equivocado.

- Recomendación: Deshabilitar el incremento por scroll, aplicar máscara estricta YYYY al año y mostrar una vista previa en tiempo real de la carátula del expediente (Actor vs. Demandado) al ingresar el número.

AUD-04 | AUSENCIA DE ESTRUCTURA EN EL COTEJO DE ANEXOS (Severidad: Media)

- Hallazgo: El campo "Anexos" depende íntegramente de la redacción libre del Oficial de Partes para describir la documentación revisada.

- Riesgo: Omisión involuntaria de fojas, juegos de traslado o estado de los documentos (original vs. copia simple), generando vulnerabilidad jurídica ante reclamaciones de las partes.

- Recomendación: Añadir contadores rápidos de [Fojas totales] y [Juegos de traslado] junto al campo de descripción de anexos.

AUD-05 | CUMPLIMIENTO NORMATIVO DE PRIVACIDAD - LGPDPPSO (Severidad: Media)

- Hallazgo: Al capturarse nombres de trabajadores (datos personales identificativos) dentro de "Observaciones" mientras el interruptor "Protección de datos personales" permanece apagado por defecto, existe inconsistencia en la clasificación de privacidad.

- Riesgo: Exposición de datos personales en consultas públicas o listas de acuerdos por omisión del marcado.

- Recomendación: Convertir el interruptor en una selección obligatoria (Sí / No) antes de habilitar el botón Guardar.

AUD-06 | USABILIDAD Y PREVENCIÓN DE PÉRDIDA DE DATOS EN BOTONES (Severidad: Media)

- Hallazgo: Los cuatro botones inferiores (Guardar, Duplicar, Limpiar, Acuse) solo muestran íconos sin texto y están contiguos.

- Riesgo: Clic accidental en "Limpiar" (goma) borrando una captura extensa de anexos y partes sin diálogo de confirmación.

- Recomendación: Agregar etiquetas de texto visibles a cada botón, separar visualmente la acción destructiva ("Limpiar") e incluir una ventana modal de confirmación.

AUD-07 | AUSENCIA DE VALIDACIÓN CRONOLÓGICA EN "FECHA DEL ESCRITO" (Severidad: Media)

- Hallazgo: En el flujo original no se contemplaba explícitamente la captura ni validación de la "Fecha del escrito" frente a la fecha/hora de recepción automática del sistema.

- Riesgo: Posibilidad de registrar escritos con fechas futuras por error de dedo o escritos sin fecha documentada, afectando el cómputo de términos procesales y prescripciones.

- Recomendación: Incorporar el campo obligatorio [Fecha del escrito] en el bloque de entrada con restricción máxima al día de recepción (`max = hoy`) y diferencia visual clara respecto al sello automático de recepción del servidor.

--------------------------------------------------------------------------------

5. REGISTRO DE CAMBIOS

--------------------------------------------------------------------------------

- 2026-12-01 (zyk): [Fecha del escrito] — el Paso 0 ahora indica que se captura en automático en el servidor (antes: «Esta no se captura actualmente solo es un indicador del documento fisico»). Con esto, la contradicción con RN-06 y RN-11 (campo obligatorio) queda resuelta y AUD-07 queda atendido. Pendiente de revisar: la frase «capturando manualmente el campo» del Paso 0, porque el campo ahora se captura en automático.
- 2026-12-01 (zyk): se añade RN-12 (Migración — CAT_AREAS con dos columnas): al ser una migración, CAT_AREAS manejará dos columnas para mapear el catálogo actual con el catálogo nuevo. Nombres exactos de las columnas pendientes de definir.
- 2026-12-08: RN-04 actualizada — Demanda Inicial en Juicio Directo asigna automáticamente "0 - ARCHIVO" como [Turno a] con la insignia "Turno inicial automático (Archivo)"; con Convenio Conciliador aplica RN-03 ("18 - CONCILIADORES"); "0 - ARCHIVO" deja de ofrecerse como opción manual. Sustituye la redacción anterior, que bloqueaba el envío de una Demanda Inicial a "0 - ARCHIVO". Paso 4 y nota de AUD-02 actualizados en consecuencia. Implementado en `01_MOD_Alta_Promocion.html` (commit `945145f`).
