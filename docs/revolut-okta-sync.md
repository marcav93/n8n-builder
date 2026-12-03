# Sincronización Revolut People ↔ Okta

Documentación de arquitectura, mapeo de campos, reglas de negocio e historial de cambios de los workflows de sincronización entre **Revolut People** y **Okta** en n8n Cloud (`https://fundcraft.app.n8n.cloud`).

---

## 1. Workflows implicados

| Workflow | ID en n8n | Estado | Función |
| :--- | :--- | :---: | :--- |
| `[IT] Revolut People: obtener empleados mapeados para Okta` | `PYwTYg7PnuvYXJPE` | `inactive` (Sub-workflow) | Autentica en Revolut People, lista empleados y changelog de `job_title` / `preferred_name`, y devuelve los perfiles mapeados al esquema de Okta. |
| `[IT] Actualizar usuarios en Okta desde Revolut` | `TTcO0jRJIN6OJYm6` | `active` | Compara empleados activos en Revolut con usuarios `ACTIVE` en Okta. Avisa en Slack (`C0C809QS4BY`) cada hora (L-V 7:00–19:00) y aplica cambios a las 23:59 CET. |
| `[IT] Crear usuarios en Okta desde Revolut` | `YrBjGsL8RaozEbvA` | `active` | Detecta altas en Revolut (`active`, `onboarding`, `pending`) con dominio `@fundcraft.lu` que no existan en Okta (comprobando también `DEPROVISIONED`) y crea la cuenta. |
| `[IT] Detector de discrepancias Revolut ↔ Okta (solo aviso)` | `c4fCYk4mXQZVwxMQ` | `active` | Auditoría diaria (L-V 9:07) que reporta discrepancias entre Revolut y Okta en Slack (`C0C9MQSSS8L`). |
| `[Revolut -> Okta] Comparar cambios de usuario (borrador)` | `VLBn1Wjam2Oo7IF4` | `inactive` (Borrador) | Flujo de solo lectura creado para analizar diferencias de `division`, `department`, `title`, `manager` y `managerEmail` entre Revolut y Okta y exportarlas a CSV. |
| `[IT] Avisos de fallos de workflows (RRHH / Okta)` | `jeO6NXqUnQvxE7QC` | `inactive` | Workflow auxiliar para avisos de fallos de flujos RRHH / Okta. |

---

## 2. Mapeo de campos y excepciones (`PYwTYg7PnuvYXJPE`)

* **Inversión de nomenclatura entre plataformas**:
  * `Revolut team.department.name` $\rightarrow$ **`Okta division`** (área macro).
  * `Revolut team.name` $\rightarrow$ **`Okta department`** (equipo concreto).
* **Nombre en Okta**: Manda el *Preferred name* de Revolut si existe; si no, se usa `first_name` / `last_name` legales (normalizados en `NFC` y sin espacios sobrantes).
* **Excepción de manager (`SIN_MANAGER_EN_OKTA`)**:
  * `julien@fundcraft.lu`, `olga.porro@fundcraft.lu`, `christian@fundcraft.lu` tienen un manager ficticio en Revolut (`hr@fundcraft.lu`) para cuadrar el organigrama; el sub-workflow devuelve `managerName` / `managerEmail` vacíos para que Okta no los sobrescriba.
* **Regla de no borrado**: Si un campo viene vacío desde Revolut, el flujo de actualización **no** borra el valor existente en Okta.

---

## 3. Reglas de creación de altas (`YrBjGsL8RaozEbvA`)

* **Estados válidos en Revolut**: `active`, `onboarding`, `pending` (en cuanto el empleado aparece en Revolut con cualquiera de estos tres estados, se crea la cuenta aunque su `joiningDate` sea futura).
* **Filtros**:
  * Email terminado en `@fundcraft.lu` (excluye cuentas externas como Revolut CSM).
  * Excluidos los buzones en `emails_excluidos` (actualmente `["hr@fundcraft.lu"]`).
* **Protecciones**:
  * Si Okta devuelve menos de 50 usuarios en el listado general, el workflow se detiene con error para evitar altas masivas por fallo de API.
  * Consulta individual en `Okta - ¿Ya existe?`: solo crea si Okta responde `404` (si existe como `ACTIVE`, `SUSPENDED` o `DEPROVISIONED`, devuelve `200` y se descarta; reactivar cuentas es manual).
  * Memoria de 24 horas por email (`$getWorkflowStaticData('global')`) para evitar avisos o reintentos en bucle.

---

## 4. Configuración actual de actualizaciones (`TTcO0jRJIN6OJYm6`)

En el nodo `Config`:
* `escribir_en_okta`: `true`
* `aplicar_division_department`: `true`
* `modo`: `={{ $('Cada noche 23:59').isExecuted ? 'aplicar' : 'aviso' }}`

En el nodo `Detectar cambios`:
* `SIN_DIVISION_NI_DEPARTMENT`: `[]` (sin excepciones; todos los usuarios activos se sincronizan).

---

## 5. Estructura organizativa vigente en Okta (Reorganización Noviembre 2026)

Tras la migración ejecutada en noviembre de 2026 (en la que desaparecieron las divisiones `Operations` y `Corporate Functions`), se crearon las correspondientes **Okta Group Rules** y **Push Groups a Google Workspace** para la estructura de **8 divisiones** y sus teams:

| División (`user.division`) | Teams (`user.department`) |
| :--- | :--- |
| **`Product Development`** | `Platform Development`, `Data & AI`, `Product Enablement`, `Product Management`, `DevOps Engineering`, `IT Administration`, `Management Product Development` |
| **`Product Operations`** | `Product Operations, Accounting`, `Product Operations, AML/KYC`, `Product Operations, CTU`, `Product Operations, Payments` |
| **`Client Service`** | `POD 1`, `POD 2`, `POD 3`, `POD 4`, `CoSec Services`, `Onboarding`, `France Operations`, `Client Solutions`, `AML Support`, `Management Client Service` |
| **`Governance & Compliance`** | `Risk & Compliance`, `Legal & Compliance`, `AIFM Portfolio Management`, `Transfer Agency & Register`, `Fund Accounting` |
| **`People & Culture and Executive Operations`** | `People & Culture`, `Business Development`, `Management Corporate Functions` |
| **`Sales & Marketing`** | `Sales`, `Marketing`, `Sales (Partnerships)` |
| **`Finance & Legal`** | `Internal Finance team` *(nota: `team` en minúscula)* |
| **`PMO Office`** | `PMO Office` |

> **Nota sobre grupos de 1 persona en Okta**: En la configuración de Okta Group Rules se crearon todas las divisiones y teams principales, omitiendo por ser residuales los teams unipersonales salvo `AIFM Portfolio Management` y `Client Solutions` (que sí tienen regla/grupo creado).

---

## 6. Registro de cambios realizados (Noviembre 2026)

1. **20/11/2026 — Desbloqueo de `division` y `department` (`TTcO0jRJIN6OJYm6`)**:
   * Tras crear en Okta las nuevas divisiones, teams (incluyendo `POD 1..4`, `Onboarding`, `CoSec Services` y la división `Product Operations`) y Push Groups a Google Workspace, se activó `aplicar_division_department = true` en modo simulación (`14:05 CET`, `109` usuarios detectados).
   * Validado el reporte en Slack (`C0C809QS4BY`), se activó `escribir_en_okta = true`.
   * En la ejecución nocturna del **20/11/2026 a las 23:59 CET** (`Exec 24304`), se actualizaron **109 usuarios en Okta con 0 errores**.
2. **23/11/2026 — Eliminación de excepción de James Lane (`TTcO0jRJIN6OJYm6`)**:
   * Comprobado el estado en Okta (`0` discrepancias pendientes en `Exec 24452`).
   * Se vació `SIN_DIVISION_NI_DEPARTMENT = []` en el nodo `Detectar cambios` para que `james.lane@fundcraft.lu` pasase de `Operations / Accounting & Financial Reporting` a `Product Operations / Product Operations, Accounting`.
