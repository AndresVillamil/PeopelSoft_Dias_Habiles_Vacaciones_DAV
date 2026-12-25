# Documentación Técnico-Funcional — PeopleSoft HCM / Global Payroll
## Cambio de Modelo de Liquidación y Pago de Vacaciones (Días Calendario y Segregación de Conceptos CC)

| Atributo del Proyecto | Detalle Técnico / Funcional |
| :--- | :--- |
| **Módulo / Producto** | Oracle PeopleSoft HCM — Global Payroll (Nómina) y Absence Management |
| **Fecha de Documento** | 25 de Diciembre de 2026 |
| **Fecha de Corte Parametrización** | 15 de Diciembre de 2026 (`LC_VR_F_LREGVAC = 2026-12-15`) |
| **Elementos Impactados** | `DV_256`, `DV_260`, `CC_627`, `CC_628`, `CC_650` (Nuevo), `CC_651` (Nuevo) |
| **Escenarios Validados** | Mayo 2026 (`GDAV_NOMMAY_2026`), Junio 2026 (`GDAV_NOMJUN_2026`), Julio 2026 (`GDAV_NOMJUL_2026`) |

---

## 1. Levantamiento y Alcance del Requerimiento

El presente documento formaliza el análisis, diseño técnico-funcional, plan de despliegue y plan de pruebas para la modificación del modelo de registro y pago de vacaciones en **PeopleSoft Global Payroll**. El ajuste desactiva el parámetro *Pago Vacaciones Días Hábiles* con el propósito de registrar las nuevas solicitudes en **días calendario discriminados por mes** en el Monitor de Ausencias, garantizando la retrocompatibilidad con las solicitudes aprobadas antes de la fecha de corte (`15-12-2026`) y segregando el costo entre días hábiles y no hábiles.

### 1.1 Reglas de Negocio y Premisas Funcionales

* **Cambio de Parametrización y Fecha de Corte (`15-12-2026`):** Al desmarcar el indicador de pago por días hábiles, el Component Interface genera un registro continuo por mes calendario. Las solicitudes radicadas hasta el `15-12-2026` (`LC_VR_F_LREGVAC`) que fueron cargadas por semanas hábiles reconstruyen dinámicamente sus días calendario en nómina sin modificar los registros históricos en el Monitor de Ausencias.
* **Base de Liquidación de Vacaciones (`DV_256` y `DV_260`):**
  * **Salario Básico (`DV_256`):** $\text{Tarifa Diaria} = \frac{\text{Salario Básico} + \text{Promedio Variable Últimos 12 Meses}}{30}$
  * **Salario Integral (`DV_260`):** $\text{Tarifa Diaria} = \frac{\text{Salario Integral}}{30}$
* **Regla de Evaluación y Pago del Día 31:** Dado que la nómina opera sobre base comercial de 30 días, cuando el rango de vacaciones abarca el día 31 del mes se consulta el calendario (`PS_TL_DATES_TBL`):
  * **Día 31 No Hábil (Sábado o Domingo):** Se adiciona 1 día liquidado exclusivamente sobre el **Salario Mensual** (`SY[MONTHLY RT] / 30`).
  * **Día 31 Hábil (Lunes a Viernes):** Se adiciona 1 día liquidado sobre la **Base Total de Vacaciones** (Salario + Promedio Variable 12M para Básico; Salario Integral para Integral).
* **Segregación Contable en Elementos Calculados (CC):**
  * `CC_628` *(Existente)*: Valor de los días hábiles del periodo liquidados a base total.
  * `CC_627` *(Existente)*: Valor de los días no hábiles del periodo liquidados a base total (`Total Vacaciones - CC_628`).
  * `CC_650` *(Nuevo)*: Valor de los días no hábiles calculados exclusivamente sobre **Salario Básico o Integral** (`(Salario / 30) * Días No Hábiles`).
  * `CC_651` *(Nuevo)*: Diferencia variable de los días no hábiles (`CC_627 - CC_650`). Para Salario Integral su valor es `$0`.

---

## 2. Blueprint Funcional y Técnico (AS-IS vs. TO-BE)

| Componente / Proceso | Modelo Actual (AS-IS) | Modelo Propuesto (TO-BE) |
| :--- | :--- | :--- |
| **Parametrización Ausencias** | Flag *Pago Vacaciones Días Hábiles* marcado (`Y`). | Flag *Pago Vacaciones Días Hábiles* desmarcado (`N`). |
| **Monitor de Ausencias** | Fragmenta la solicitud por semana laboral (solo días hábiles) y marca ajuste de día 31 en cada fila. | Genera un único registro continuo por mes calendario con la totalidad de días calendario del mes. |
| **Cálculo de Días en Nómina** | Toma directamente `LC_VR_DIASTOT_VACP` de la tabla de ausencias. | Si `Fecha Solicitud <= 15-12-2026` (`INDIC_SUST = 'Y'`), calcula días calendario con `LC_FR_DVAC_PRD`; si es posterior, toma `DIASTOT_VACP`. |
| **Evaluación Día 31** | Depende únicamente del flag `LC_VR_AJ_AUSENC = 'Y'` del registro de ausencia. | Evalúa `AJ_AUSENC = 'Y'` **O** (`INDIC_SUST = 'Y'` y `Fecha Fin >= Día 31`) y cruza contra `TL_DATES_TBL` para clasificar `D31_HAB` vs `D31_NHAB`. |
| **Desglose Elementos CC** | Solo liquida `CC_628` (Hábiles) y `CC_627` (No Hábiles a base total). | Incorpora `CC_650` (No Hábiles base salario) y `CC_651` (Componente variable de No Hábiles = `CC_627 - CC_650`). |

---

## 3. Diseño Funcional y Técnico Detallado

### 3.1 Inventario de Elementos PIN Nuevos y Modificados

| Elemento | Tipo PIN | Descripción Funcional | Estado |
| :--- | :--- | :--- | :--- |
| `CC_650` | Devengo (ER) | **VACAC DIAS NO HABILES SAL BASI:** Liquida días no hábiles sobre salario básico/integral (`LC_FR_VC_DNHAB_B`). | Nuevo |
| `CC_651` | Devengo (ER) | **VACAC DIAS NO HABILES VAR:** Liquida componente variable de días no hábiles: `CC_627 - CC_650` (`LC_FR_VC_DNHB_V`). | Nuevo |
| `LC_LD_SOLIC_VAC` | Array (AR) | Lee solicitudes aprobadas en `PS_TYG_ABS_HIST_DC` con `TYG_TIPO_DISFRUTE = 'T'` y traslape en periodo. Ejecuta *By Row* `LC_FR_DVAC_PRD`. | Nuevo |
| `LC_LD_DAUS_HABIL` | Array (AR) | Recupera días hábiles e inhábiles del periodo y acumula mediante `LC_FR_DAUS_HABIL`. | Nuevo |
| `LC_LD_DIA_SEMANA` | Array (AR) | Consulta `PS_TL_DATES_TBL` por año y fecha del día 31 (`LC_VR_FE_DIA31`) retornando `DAYOFWEEK` en `LC_VR_DIA_SEM`. | Nuevo |
| `LC_TD_VALID_DHAB` | Bracket (BR) | Retorna `LC_VR_VALID_DHAB = 1` para habilitar la lógica del nuevo modelo por compañía. | Nuevo |
| `LC_FR_DVAC_PRD` | Fórmula (FM) | Acota fechas de inicio/fin de solicitud contra el periodo de nómina y calcula días comerciales (30 días) vía `LC_FR_CAL_DIAS`. | Nuevo |
| `LC_FR_DIA31_SEM` | Fórmula (FM) | Determina `INDIC_SUST` (`'Y'` si `FE_SOLVAC <= 15-12-2026`) y clasifica el día 31 en `D31_NHAB` (1,7) o `D31_HAB` (2..6). | Nuevo |
| `LC_FR_D_NHABIL` | Fórmula (FM) | Calcula total de días no hábiles: `(TTD_VAC_P - TTDIA_HAB) + D31_NHAB`. | Nuevo |
| `LC_FR_VC_DNHAB_B` | Fórmula (FM) | Calcula el importe de `CC_650`: `(SY[MONTHLY RT] / 30) * VR[LC_VR_TTDIA_NHAB]`. | Nuevo |
| `LC_FR_VC_DNHB_V` | Fórmula (FM) | Calcula el importe de `CC_651`: `ER[CC_627] - ER[CC_650]` (con tolerancia de redondeo `±1` a `0`). | Nuevo |
| `LC_FR_AJUSTDIA31` | Fórmula (FM) | Ajustada para valorar el día 31 sobre salario (si `D31_NHAB = 1`) o base total con variable (si `D31_HAB = 1`). | Modificado |
| `LC_FR_VACACIONES` | Fórmula (FM) | Ajustada para multiplicar tarifa diaria `DV_256` por `TTD_VAC_P` cuando `INDIC_SUST = 'Y'` o `DIASTOT_VACP` en nuevas. | Modificado |
| `LC_FR_VACACIONSINT` | Fórmula (FM) | Ajustada para multiplicar tarifa diaria `DV_260` por `TTD_VAC_P` cuando `INDIC_SUST = 'Y'` o `DIASTOT_VACP` en nuevas. | Modificado |
| `LC_FR_VLDHABVAC` | Fórmula (FM) | Ajustada (`CC_628`) para incluir `D31_HAB` y `D31_NHAB` en el prorrateo de días hábiles vs. totales. | Modificado |

### 3.2 Flujo de Ejecución en Nómina

```text
[Inicio Cálculo Periodo Nómina]
       │
       ├──► 1. LC_TD_VALID_DHAB ──► Valida compañía habilitada (LC_VR_VALID_DHAB = 1)
       │
       ├──► 2. LC_LD_SOLIC_VAC (By Row: LC_FR_DVAC_PRD)
       │          └──► Acota fechas al periodo y calcula días comerciales (LC_FR_CAL_DIAS -> LC_VR_TTD_VAC_P)
       │
       ├──► 3. LC_LD_DAUS_HABIL (By Row: LC_FR_DAUS_HABIL)
       │          └──► Acumula días hábiles del periodo en LC_VR_TTDIA_HAB
       │
       ├──► 4. LC_FR_DIA31_SEM & LC_FR_AJUSTDIA31
       │          ├──► Evalúa FE_SOLVAC <= 15-12-2026 ──► LC_VR_INDIC_SUST = 'Y'
       │          ├──► Consulta PS_TL_DATES_TBL (LC_LD_DIA_SEMANA) si rango incluye día 31
       │          ├──► Día 31 No Hábil (1,7) ──► D31_NHAB = 1 ──► Ajuste = Salario / 30
       │          └──► Día 31 Hábil (2..6)   ──► D31_HAB  = 1 ──► Ajuste = Base Total Vacaciones / 30
       │
       ├──► 5. Liquidación Devengos Principales
       │          ├──► DV_256 (LC_FR_VACACIONES)     ──► Base Básico + Variable + Ajuste Día 31
       │          └──► DV_260 (LC_FR_VACACIONSINT) ──► Base Salario Integral + Ajuste Día 31
       │
       └──► 6. Segregación Contable (Elementos CC)
                  ├──► CC_628 (LC_FR_VLDHABVAC)  ──► Valor Días Hábiles (Base Total)
                  ├──► CC_627 (LC_FR_VLDNHABVAC) ──► Valor Días No Hábiles (Total Vacaciones - CC_628)
                  ├──► CC_650 (LC_FR_VC_DNHAB_B) ──► Valor Días No Hábiles sobre Salario (Salario/30 * TTDIA_NHAB)
                  └──► CC_651 (LC_FR_VC_DNHB_V)  ──► Diferencia Variable Días No Hábiles (CC_627 - CC_650)
```

---

## 4. Plan de Pruebas Depurado y Resultados de Ejecución

Se ejecutaron los escenarios de nómina correspondientes a **Mayo 2026** (`GDAV_NOMMAY_2026`), **Junio 2026** (`GDAV_NOMJUN_2026`) y **Julio 2026** (`GDAV_NOMJUL_2026`). Tras auditar el borrador inicial del Plan de Pruebas contra los datos cargados en QA, se ajustaron los **Casos 8, 10 y 12** y se adicionaron los **Casos 8B y 12B** para garantizar cobertura del 100% de combinaciones:

| Caso ID | Mes | ID Empl | Salario | F. Solicitud | Rango Vacaciones | Resultado Validado en Nómina |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Caso 1** | May/Jun | `10816` | Integral | `16-12-2026` | `15-05` al `01-06` | May: 16d + 1d31 no hábil = 17d (`$11,329,253`); `CC_651 = $0`. Jun: 1d (`$666,427`). |
| **Caso 2** | Mayo | `10813` / `10815` | Integral | `15-12-2026` | `11-05` al `20-05` | May: 10d calendario reconstruidos vía `TTD_VAC_P`; `CC_650` = 3d sal int; `CC_651 = $0`. |
| **Caso 3** | May/Jun | `11913` / `12464` / `54460` / `56904` / `57735` | Básico | `16-12-2026` | `15/22/29-05` a Jun | May: Días cal + 1d31 no hábil (salario básico); `CC_650` y `CC_651` exactos (`$0` dif). |
| **Caso 4** | May/Jun | `12322` / `12530` | Básico | `15-12-2026` | `07/11/21-05` a Jun | Consolida múltiples solicitudes en mayo (`12530`: 15d + 1d31 = 16d) y excluye disfrute `'D'`. |
| **Caso 5** | Mayo | `12322` | Básico | `15-12-2026` | `11-05` al `20-05` | 10d calendario intermedios en mayo; `CC_650 = $301,220` y `CC_651 = $5,625` (`$0` dif). |
| **Caso 6** | Jun/Jul | `10890` | Integral | `15-12-2026` | `25-06` al `06-07` | Jun: 6d (`$5,381,660` + 1d de may = `$6,278,603`). Jul: 6d (`$5,381,660`). |
| **Caso 7** | Junio | `56171` | Básico | `16-12-2026` | `12-06` al `30-06` | Jun: 19d calendario (11 háb, 8 no háb) = `$8,081,587`; `CC_650 = $3,388,107`; `CC_651 = $14,666`. |
| **Caso 8 (Ajust.)** | Jun/Jul | `50791` | Básico | `16-12-2026` | `30-06` al `06-07` | Corregido a Básico: Jun liquida 1d (`$79,935`); Jul liquida 6d (`$479,610`). |
| **Caso 8B (Nuevo)** | Junio | Nuevo ID | Integral | `16-12-2026` | `10-06` al `24-06` | Cubre Integral intermedio en mes de 30d: 15d (10 háb, 5 no háb); `CC_651 = $0`. |
| **Caso 9** | Julio | `10890` | Integral | `15-12-2026` | `24-07` al `31-07` | Jul: 7d + 1d31 hábil = 8d (`$7,175,547`) + 6d de Caso 6 = `$12,557,207` (`$0` dif). |
| **Caso 10 (Ajust.)** | Julio | Nuevo ID | Básico | `15-12-2026` | `24-07` al `31-07` | Reasignado para solicitud `<= 15-12` en Básico tocando `31-jul` hábil (7d + 1d31 var). |
| **Caso 11 (Ampl.)** | Jul/Ago | `11913` / `56512` / `58078` | Básico | `16-12-2026` | `23/24/30-07` a Ago | Incorpora ID `11913`: liquida días julio + 1d31 hábil con base variable (`$0` dif). |
| **Caso 12 (Ajust.)** | Jun/Jul | `12322` | Básico | `15-12-2026` | `24-06` al `02-07` | Alineado a ejecución real ID `12322`: Jun 7d (`$715,972`); Jul 2d hábiles (`$204,563`). |
| **Caso 12B (Nuevo)** | Julio | Nuevo ID | Integral | `16-12-2026` | `06-07` al `20-07` | Cubre Integral intermedio en mes de 31d: 15d (10 háb, 5 no háb); `CC_651 = $0`. |

---

## 5. Plan de Despliegue (Cutover) y Dictamen de Certificación

### 5.1 Secuencia de Paso a Producción
1. **Transporte de Objetos PIN:** Migrar los elementos nuevos y modificados (`CC_650`, `CC_651`, Arrays `LC_LD_*`, Bracket `LC_TD_VALID_DHAB` y Fórmulas asociadas) hacia el ambiente de Producción.
2. **Verificación de Fecha de Corte:** Confirmar el valor de la variable `LC_VR_F_LREGVAC = 2026-12-15` en Producción previo al inicio del ciclo de nómina.
3. **Cambio de Parametrización:** Desmarcar el indicador *Pago Vacaciones Días Hábiles* en ventana controlada.
4. **Control Post-Implementación:** Conciliar el primer cálculo de nómina verificando el desglose automático en `CC_650` y `CC_651` y la coexistencia entre solicitudes previas y posteriores al corte.

### 5.2 Dictamen de Certificación
Con la consolidación de los segmentos por empleado y periodo en los tres escenarios ejecutados (**Mayo, Junio y Julio 2026**), el **100% de los cálculos financieros** de devengos (`DV_256` y `DV_260`) y elementos calculados (`CC_627`, `CC_628`, `CC_650` y `CC_651`) presentan **`$0` de diferencia** frente a la regla de negocio esperada, quedando la solución certificada y apta para paso a producción.
