# Blueprint Funcional y Técnico: Cálculo de Días Hábiles y No Hábiles de Vacaciones en PeopleSoft Global Payroll

## 1. Alcance y Reglas de Negocio
Este diseño establece el modelo de formulación en **PeopleSoft Global Payroll (GP)** para determinar día a día los días hábiles (lunes a viernes no festivos) y no hábiles (sábados, domingos y festivos) en solicitudes de vacaciones aprobadas, **sin utilizar horarios nativos de GP o Absence Management**.

* **Liquidación fraccionada por mes:** Las vacaciones se liquidan por cada periodo de calendario de GP (`PRD BGN DT` a `PRD END DT`) cruzando los tramos mensuales registrados en `PS_TYG_ABS_HIST_DC`.
* **Validación de aprobación:** Solo se procesan solicitudes con estado aprobado (`TYG_APR_STATUS = 'A'`) en `PS_TYG_ABS_VAC_REQ`.
* **Calendario base y festivos:** Los días de la semana se obtienen de `PS_TL_DATES_TBL` (`1` = Domingo, `2` = Lunes ... `7` = Sábado) y los festivos desde `PS_HOLIDAY_DATE` bajo el calendario `HOLIDAY_SCHEDULE = 'CALFDV'`.
* **Tratamiento del día 31 (`TYG_AJUS_AUS_FLG`):** Cuando el tramo mensual tiene `TYG_AJUS_AUS_FLG = 'Y'`, se avanza un día sobre `TYG_FECHA_FIN_DESC` para evaluar el día 31 del mes contra el calendario real:
  * Si cae entre lunes y viernes (y no es festivo), se contabiliza como **hábil** (ej. viernes 31/07/2026).
  * Si cae sábado, domingo o festivo, se contabiliza como **no hábil** (ej. domingo 31/05/2026).

---

## 2. Elementos Base: Variables (`VR_`)
Configurar en *Set Up HCM > Product Related > Global Payroll & Absence Mgmt > Elements > Supporting Elements > Variables*:

| Variable | Tipo | Propósito Funcional |
| :--- | :--- | :--- |
| `VR_VAC_BEGIN_DT` | Date | Almacena `BEGIN_DT` de la solicitud aprobada en `TYG_ABS_VAC_REQ`. |
| `VR_FEC_INI_TRAMO` | Date | Almacena `TYG_FECHA_DESC` del tramo mensual en `TYG_ABS_HIST_DC`. |
| `VR_FEC_FIN_TRAMO` | Date | Almacena `TYG_FECHA_FIN_DESC` del tramo mensual en `TYG_ABS_HIST_DC`. |
| `VR_AJUS_31_FLG` | Character | Almacena la bandera `TYG_AJUS_AUS_FLG` (`'Y'` o `'N'`). |
| `VR_FEC_EVALUAR` | Date | Fecha puntual evaluada contra `TL_DATES_TBL` y `HOLIDAY_DATE`. |
| `VR_DIA_SEMANA` | Numeric | Número de día de la semana desde `TL_DATES_TBL` (`1` = Dom, `7` = Sáb). |
| `VR_FESTIVO_TYPE` | Character | Valor de `HOLIDAY_TYPE` desde `HOLIDAY_DATE` (`'STD'` si es festivo, `' '` si no). |
| `VR_DIAS_HABILES` | Numeric | Acumulador final de días hábiles del periodo de nómina GP. |
| `VR_DIAS_NO_HABILES` | Numeric | Acumulador final de días no hábiles del periodo de nómina GP. |

---

## 3. Elemento Date (`DT_`)
Configurar en *Set Up HCM > Product Related > Global Payroll & Absence Mgmt > Elements > Supporting Elements > Dates*:

* **`DT_SIGUIENTE_DIA`**: Toma la variable `VR_FEC_FIN_TRAMO` y suma `+ 1` día (*Add Days = 1*) para obtener el día 31 del mes cuando `TYG_AJUS_AUS_FLG = 'Y'` (ej. `30/05/2026 + 1 = 31/05/2026`).

---

## 4. Elementos Array (`AR_`) en Orden de Dependencia
Configurar en *Set Up HCM > Product Related > Global Payroll & Absence Mgmt > Elements > Supporting Elements > Arrays*:

### 4.1. `AR_FESTIVO_CALFDV`
Verifica si `VR_FEC_EVALUAR` corresponde a un día festivo en `CALFDV`.
* **Tabla:** `HOLIDAY_DATE`
* **Keys:**
  * `HOLIDAY_SCHEDULE = 'CALFDV'`
  * `HOLIDAY = VR_FEC_EVALUAR`
* **Retrieved Fields:** `HOLIDAY_TYPE` -> `VR_FESTIVO_TYPE`
* **Processing Option:** *First Row*

### 4.2. `AR_LEER_UN_DIA_TL`
Consulta el día de la semana de una fecha puntual (utilizado para evaluar el día 31).
* **Tabla:** `TL_DATES_TBL`
* **Keys:**
  * `THE_DATE = VR_FEC_EVALUAR`
* **Retrieved Fields:** `DAY_OF_WEEK` -> `VR_DIA_SEMANA`
* **Processing Option:** *First Row*

### 4.3. `AR_RECORRER_DIAS`
Recorre día por día el rango base del tramo mensual (`VR_FEC_INI_TRAMO` a `VR_FEC_FIN_TRAMO`).
* **Tabla:** `TL_DATES_TBL`
* **Keys:**
  * `THE_DATE >= VR_FEC_INI_TRAMO`
  * `THE_DATE <= VR_FEC_FIN_TRAMO`
* **Retrieved Fields:**
  * `THE_DATE` -> `VR_FEC_EVALUAR`
  * `DAY_OF_WEEK` -> `VR_DIA_SEMANA`
* **Processing Option:** *Process Each Row*
* **Row Formula:** `FM_EVALUAR_DIA`

### 4.4. `AR_TRAMOS_HIST_MES`
Filtra los tramos mensuales de `TYG_ABS_HIST_DC` que traslapan con el periodo de calendario de GP (`PRD BGN DT` y `PRD END DT`). *(Nota: Si utilizan segmentación de calendario, reemplazar por `SLI BGN DT` y `SLI END DT`).*
* **Tabla:** `TYG_ABS_HIST_DC`
* **Keys:**
  * `EMPLID = EMPLID`
  * `EMPL_RCD = EMPL_RCD`
  * `ABSENCE_TYPE = 'VAC'`
  * `BEGIN_DT = VR_VAC_BEGIN_DT`
  * `TYG_FECHA_DESC <= PRD END DT`
  * `TYG_FECHA_FIN_DESC >= PRD BGN DT`
* **Retrieved Fields:**
  * `TYG_FECHA_DESC` -> `VR_FEC_INI_TRAMO`
  * `TYG_FECHA_FIN_DESC` -> `VR_FEC_FIN_TRAMO`
  * `TYG_AJUS_AUS_FLG` -> `VR_AJUS_31_FLG`
* **Processing Option:** *Process Each Row*
* **Row Formula:** `FM_PROCESAR_TRAMO`

### 4.5. `AR_LEER_VAC_REQ`
Obtiene las solicitudes aprobadas de `TYG_ABS_VAC_REQ` activas en el periodo de calendario GP.
* **Tabla:** `TYG_ABS_VAC_REQ`
* **Keys:**
  * `EMPLID = EMPLID`
  * `EMPL_RCD = EMPL_RCD`
  * `BEGIN_DT <= PRD END DT`
  * `END_DT >= PRD BGN DT`
  * `TYG_APR_STATUS = 'A'`
* **Retrieved Fields:** `BEGIN_DT` -> `VR_VAC_BEGIN_DT`
* **Processing Option:** *Process Each Row*
* **Row Formula:** `FM_DISPARAR_TRAMOS`

---

## 5. Formulación (`FM_`)

### 5.1. `FM_EVALUAR_DIA` (Clasificación diaria)
```text
/* 1. Consultar festivo en HOLIDAY_DATE (CALFDV) */
' ' >> VR_FESTIVO_TYPE
AR_FESTIVO_CALFDV >> VR_DUMMY

/* 2. Domingo (1), Sábado (7) o Festivo = No Hábil; Lunes a Viernes no festivo = Hábil */
IF VR_DIA_SEMANA = 1 OR VR_DIA_SEMANA = 7 OR VR_FESTIVO_TYPE <> ' ' THEN
   VR_DIAS_NO_HABILES + 1 >> VR_DIAS_NO_HABILES
ELSE
   VR_DIAS_HABILES + 1 >> VR_DIAS_HABILES
ENDIF
```

### 5.2. `FM_PROCESAR_TRAMO` (Procesamiento de tramo y día 31)
```text
/* 1. Recorrer fechas base del tramo (TYG_FECHA_DESC a TYG_FECHA_FIN_DESC) */
AR_RECORRER_DIAS >> VR_DUMMY

/* 2. Si incluye día 31 (TYG_AJUS_AUS_FLG = 'Y'), evaluarlo contra calendario */
IF VR_AJUS_31_FLG = 'Y' THEN
   DT_SIGUIENTE_DIA >> VR_FEC_EVALUAR
   AR_LEER_UN_DIA_TL >> VR_DIA_SEMANA
   FM_EVALUAR_DIA >> VR_DUMMY
ENDIF
```

### 5.3. `FM_DISPARAR_TRAMOS` (Fórmula puente por solicitud)
```text
AR_TRAMOS_HIST_MES >> VR_DUMMY
```

### 5.4. `FM_CALC_VAC_MES_HABILES` (Fórmula principal para Earning/Deduction)
```text
0 >> VR_DIAS_HABILES
0 >> VR_DIAS_NO_HABILES

AR_LEER_VAC_REQ >> VR_DUMMY

VR_DIAS_HABILES >> FM_CALC_VAC_MES_HABILES
```

---

## 6. Matriz de Verificación Funcional (`EMPLID = 11913`)

| Periodo GP | Tramo en `TYG_ABS_HIST_DC` | Evaluación Días Base | Evaluación Día 31 (`TYG_AJUS_AUS_FLG`) | Resultado Final GP |
| :--- | :--- | :--- | :--- | :--- |
| **Mayo 2026** (`01/05` – `31/05`) | `15/05/26` a `30/05/26` (`AJUS = 'Y'`) | **10** hábiles, **6** no hábiles *(incluye festivo 18/05)* | `31/05/26` es Domingo (`1`) -> **+1 no hábil** | **10 hábiles**, **7 no hábiles** |
| **Junio 2026** (`01/06` – `30/06`) | `01/06/26` a `01/06/26` (`AJUS = 'N'`) | **1** hábil *(Lunes 01/06)*, **0** no hábiles | No aplica (`'N'`) | **1 hábil**, **0 no hábiles** |
| **Julio 2026** (`01/07` – `31/07`) | `24/07/26` a `30/07/26` (`AJUS = 'Y'`) | **5** hábiles, **2** no hábiles | `31/07/26` es Viernes (`6`, no festivo) -> **+1 hábil** | **6 hábiles**, **2 no hábiles** |

---

## 7. Consulta SQL de Validación y Auditoría (Oracle)

```sql
WITH PARAM_PERIODO AS (
    SELECT DATE '2026-05-01' AS PRD_BGN_DT,
           DATE '2026-05-31' AS PRD_END_DT
      FROM DUAL
),
TRAMOS_VALIDOS AS (
    SELECT H.EMPLID,
           H.EMPL_RCD,
           H.BEGIN_DT,
           H.BGN_DT,
           H.TYG_FECHA_DESC,
           H.TYG_FECHA_FIN_DESC,
           H.TYG_AJUS_AUS_FLG,
           H.TYG_DIAS_HABILES  AS HIST_HABILES,
           H.TYG_DIAS_NHABILES AS HIST_NO_HABILES,
           CASE 
               WHEN H.TYG_AJUS_AUS_FLG = 'Y' THEN H.TYG_FECHA_FIN_DESC + 1
               ELSE H.TYG_FECHA_FIN_DESC
           END AS FECHA_FIN_EVAL
      FROM PS_TYG_ABS_HIST_DC H
      JOIN PS_TYG_ABS_VAC_REQ R
        ON R.EMPLID         = H.EMPLID
       AND R.EMPL_RCD       = H.EMPL_RCD
       AND R.BEGIN_DT       = H.BEGIN_DT
       AND R.TYG_APR_STATUS = 'A'
     CROSS JOIN PARAM_PERIODO P
     WHERE H.ABSENCE_TYPE       = 'VAC'
       AND H.TYG_FECHA_DESC    <= P.PRD_END_DT
       AND H.TYG_FECHA_FIN_DESC >= P.PRD_BGN_DT
),
CALCULO_FORMULA AS (
    SELECT T.EMPLID,
           T.EMPL_RCD,
           T.BEGIN_DT,
           T.TYG_FECHA_DESC,
           T.TYG_FECHA_FIN_DESC,
           T.TYG_AJUS_AUS_FLG,
           T.HIST_HABILES,
           T.HIST_NO_HABILES,
           SUM(
               CASE 
                   WHEN D.DAY_OF_WEEK IN (1, 7) OR F.HOLIDAY IS NOT NULL THEN 0
                   ELSE 1
               END
           ) AS FORM_HABILES,
           SUM(
               CASE 
                   WHEN D.DAY_OF_WEEK IN (1, 7) OR F.HOLIDAY IS NOT NULL THEN 1
                   ELSE 0
               END
           ) AS FORM_NO_HABILES
      FROM TRAMOS_VALIDOS T
      JOIN PS_TL_DATES_TBL D
        ON D.THE_DATE BETWEEN T.TYG_FECHA_DESC AND T.FECHA_FIN_EVAL
      LEFT JOIN PS_HOLIDAY_DATE F
        ON F.HOLIDAY_SCHEDULE = 'CALFDV'
       AND F.HOLIDAY          = D.THE_DATE
     GROUP BY T.EMPLID,
              T.EMPL_RCD,
              T.BEGIN_DT,
              T.TYG_FECHA_DESC,
              T.TYG_FECHA_FIN_DESC,
              T.TYG_AJUS_AUS_FLG,
              T.HIST_HABILES,
              T.HIST_NO_HABILES
)
SELECT EMPLID,
       EMPL_RCD,
       BEGIN_DT,
       TYG_FECHA_DESC,
       TYG_FECHA_FIN_DESC,
       TYG_AJUS_AUS_FLG,
       HIST_HABILES,
       FORM_HABILES,
       (FORM_HABILES - HIST_HABILES) AS DIF_HABILES,
       HIST_NO_HABILES,
       FORM_NO_HABILES,
       CASE 
           WHEN FORM_HABILES = HIST_HABILES THEN 'OK - CUADRA'
           ELSE 'REVISAR DIFERENCIA'
       END AS ESTADO_VALIDACION
  FROM CALCULO_FORMULA
 ORDER BY ESTADO_VALIDACION DESC, EMPLID, BEGIN_DT;
```
