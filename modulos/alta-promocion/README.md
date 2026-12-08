# Módulo Alta de Promoción

Módulo de captura de promociones de CONEXP_WEB (SIA-TFCA), la ventanilla
digital (Oficialía de Partes) que recibe, clasifica, vincula y turna
escritos iniciales o de seguimiento dentro de procesos laborales,
sindicales o administrativos.

Fuente local: `00026.-conexp-web/01_MOD_Alta_Promocion.md`, texto
recibido el 2026-12-01 y guardado tal cual en este repositorio, sin
parafrasear ni corregir. Los cambios posteriores se registran en el
§5 de ese documento.

## Contenido

| Archivo | Descripción |
| --- | --- |
| `01_MOD_Alta_Promocion.md` | Documento base del módulo: contexto y alcance, flujo operativo de captura, matriz de reglas de negocio y auditoría de proceso. |
| `README.md` | Este índice del módulo. |

## Flujo operativo de captura

- Paso 0: Captura en el sistema / registro de entrada (fecha del escrito).
- Paso 1: Clasificación del expediente (L, O, R, V).
- Paso 2: Clasificación del escrito / tipo de promoción (1, 2, 3, 4).
- Paso 3: Vinculación o apertura de trámite (demanda inicial o trámite subsecuente).
- Paso 4: Identificación de partes y turno.
- Paso 5: Descripción documental, partes y privacidad.
- Paso 6: Acciones de control (Guardar, Duplicar, Limpiar, Acuse).

## Reglas de negocio

RN-01 Exclusividad de folio inicial · RN-02 Obligatoriedad de vínculo
procesal · RN-03 Enrutamiento por convenio conciliatorio · RN-04
Coherencia entre tipo de expediente, promoción y turno · RN-05
Integridad del campo año · RN-06 Obligatoriedad de campos críticos ·
RN-07 Prevención de duplicidad accidental · RN-08 Tratamiento de datos
personales · RN-09 Identificación de partes en demanda inicial ·
RN-10 Cotejo de anexos en ventanilla · RN-11 Consistencia cronológica
de «Fecha del escrito» · RN-12 Migración — CAT_AREAS con dos columnas.

## Auditoría de proceso

AUD-01 Desnormalización de partes procesales en campo de texto libre ·
AUD-02 Riesgo en enrutamiento y selección por defecto en «Turno a» ·
AUD-03 Riesgo de integridad en captura de expediente y año ·
AUD-04 Ausencia de estructura en el cotejo de anexos ·
AUD-05 Cumplimiento normativo de privacidad (LGPDPPSO) ·
AUD-06 Usabilidad y prevención de pérdida de datos en botones ·
AUD-07 Ausencia de validación cronológica en «Fecha del escrito».

## Objetos relacionados

- Procedimiento de alta: `SPD_001VC_PROMOCIONES` (base de datos
  `DB_CONEXP_WEB`). El SQL completo no se incluye en este módulo
  todavía; sus correcciones auditadas (QC-09, QC-10, QC-11, v3.4)
  viven en el proyecto de auditoría del buzón de turnos.
- Conversión a expediente: `SPD_0011UC_ALTA_EXPEDIENTE`
  (`GUARDAR_EXPEDIENTE`).
- Tablas: `TBL_PROMOCIONES`, `TBL_BUZON_TURNOS`.

## Relación con otros módulos

- `00_CORE_Buzon_Turnos_Reglas_Negocio.md` — núcleo del buzón de
  turnos (FLJ-01 Promociones Iniciales).
- `Captura_de_Promocion.md` — captura de promoción, paso 1 del
  circuito.
