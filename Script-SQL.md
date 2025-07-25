```sql


-- =========================================
-- Script de creación y carga de datos normalizados
-- Proyecto de análisis de divorcios en Ecuador
-- =========================================

-- Crear un esquema lógico para agrupar las tablas del proyecto
CREATE SCHEMA PROYECTO_ZEP;

-- =========================================
-- CREACIÓN DE TABLAS NORMALIZADAS
-- =========================================

-- Tabla principal de personas involucradas
CREATE TABLE personas (
  id INT PRIMARY KEY AUTO_INCREMENT,
  persona VARCHAR(20),               -- Identificador simple ('persona_1' o 'persona_2')
  sexo VARCHAR(10),
  edad INT,
  hijos INT,
  p_etnica VARCHAR(50),
  niv_inst VARCHAR(100),
  sabe_leer VARCHAR(20),
  area VARCHAR(20),
  provincia VARCHAR(100),
  canton VARCHAR(100),
  parroquia VARCHAR(100),
  fecha_nac DATE                     -- Fecha de nacimiento transformada a tipo DATE
);

-- Tabla auxiliar con detalles educativos, por persona
CREATE TABLE nivel_educacion (
  id INT PRIMARY KEY AUTO_INCREMENT,
  persona VARCHAR(20),
  provincia VARCHAR(100),
  canton VARCHAR(100),
  parroquia VARCHAR(100),
  area VARCHAR(20),
  nivel_instruccion VARCHAR(100),
  sabe_leer VARCHAR(50),
  edad INT,
  sexo VARCHAR(10),
  fecha_nac DATE
  nivel_educacion ADD FOREIGN KEY (persona_id) REFERENCES personas(id);
);

-- Tabla que almacena datos del matrimonio y divorcio de cada persona
CREATE TABLE matrimonios (
  id INT PRIMARY KEY AUTO_INCREMENT,
  persona_id INT,                    -- Clave foránea a personas
  prov_insc VARCHAR(100),
  cant_insc VARCHAR(100),
  parr_insc VARCHAR(100),
  anio_insc INT,
  mes_insc VARCHAR(20),
  dia_insc INT,
  fecha_insc DATE,
  anio_mat INT,
  mes_mat VARCHAR(20),
  dia_mat INT,
  fecha_mat DATE,
  anio_div INT,
  mes_div VARCHAR(20),
  dia_div INT,
  fecha_div DATE,
  dur_mat INT,                       -- Duración del matrimonio en años
  cau_div VARCHAR(255),
  mcap_bie VARCHAR(50),              -- Manejo de bienes
  FOREIGN KEY (persona_id) REFERENCES personas(id)
);

-- Tabla calculada con edades al momento del matrimonio y del divorcio
CREATE TABLE edades (
  id INT PRIMARY KEY AUTO_INCREMENT,
  persona_id INT,
  edad_matrimonio INT,
  edad_divorcio INT,
  FOREIGN KEY (persona_id) REFERENCES personas(id)
);

-- =========================================
-- INSERCIÓN DE DATOS EN TABLAS NORMALIZADAS
-- =========================================

-- Insertar datos en la tabla personas desde la tabla original (PROYECTO_2)
INSERT INTO personas (persona, sexo, edad, hijos, p_etnica, niv_inst, sabe_leer, area, provincia, canton, parroquia, fecha_nac)
SELECT
  'persona_1',
  sexo_1,
  edad_1,
  hijos_1,
  p_etnica1,
  niv_inst1,
  sabe_leer1,
  area_1,
  prov_hab1,
  cant_hab1,
  parr_hab1,
  -- Manejo del formato de fecha: si el primer valor es mayor a 12, se asume formato día/mes/año
  STR_TO_DATE(fecha_nac1,
    CASE
      WHEN CAST(SUBSTRING_INDEX(fecha_nac1, '/', 1) AS UNSIGNED) > 12 THEN '%d/%m/%Y'
      ELSE '%m/%d/%Y'
    END
  )
FROM PROYECTO_2
WHERE sexo_1 IS NOT NULL

UNION ALL

SELECT
  'persona_2',
  sexo_2,
  edad_2,
  hijos_2,
  p_etnica2,
  niv_inst2,
  sabe_leer2,
  area_2,
  prov_hab2,
  cant_hab2,
  parr_hab2,
  STR_TO_DATE(fecha_nac2,
    CASE
      WHEN CAST(SUBSTRING_INDEX(fecha_nac2, '/', 1) AS UNSIGNED) > 12 THEN '%d/%m/%Y'
      ELSE '%m/%d/%Y'
    END
  )
FROM PROYECTO_2
WHERE sexo_2 IS NOT NULL;

-- Insertar datos educativos por persona
INSERT INTO nivel_educacion (persona, provincia, canton, parroquia, area, nivel_instruccion, sabe_leer, edad, sexo, fecha_nac)
SELECT
  'persona_1',
  prov_hab1,
  cant_hab1,
  parr_hab1,
  area_1,
  niv_inst1,
  sabe_leer1,
  edad_1,
  sexo_1,
  STR_TO_DATE(fecha_nac1,
    CASE
      WHEN CAST(SUBSTRING_INDEX(fecha_nac1, '/', 1) AS UNSIGNED) > 12 THEN '%d/%m/%Y'
      ELSE '%m/%d/%Y'
    END
  )
FROM PROYECTO_2
WHERE sexo_1 IS NOT NULL

UNION ALL

SELECT
  'persona_2',
  prov_hab2,
  cant_hab2,
  parr_hab2,
  area_2,
  niv_inst2,
  sabe_leer2,
  edad_2,
  sexo_2,
  STR_TO_DATE(fecha_nac2,
    CASE
      WHEN CAST(SUBSTRING_INDEX(fecha_nac2, '/', 1) AS UNSIGNED) > 12 THEN '%d/%m/%Y'
      ELSE '%m/%d/%Y'
    END
  )
FROM PROYECTO_2
WHERE sexo_2 IS NOT NULL;

-- Insertar datos del matrimonio, relacionando persona por sexo y fecha de nacimiento
INSERT INTO matrimonios (
  persona_id,
  prov_insc,
  cant_insc,
  parr_insc,
  anio_insc,
  mes_insc,
  dia_insc,
  fecha_insc,
  anio_mat,
  mes_mat,
  dia_mat,
  fecha_mat,
  anio_div,
  mes_div,
  dia_div,
  fecha_div,
  dur_mat,
  cau_div,
  mcap_bie
)
SELECT
  p.id,
  v.prov_insc,
  v.cant_insc,
  v.parr_insc,
  v.anio_insc,
  v.mes_insc,
  v.dia_insc,
  v.fecha_insc_date_v,
  v.anio_mat,
  v.mes_mat,
  v.dia_mat,
  v.fecha_mat_date_v,
  v.anio_div,
  v.mes_div,
  v.dia_div,
  v.fecha_div_date_v,
  v.dur_mat,
  v.cau_div,
  v.mcap_bie
FROM proyecto_2_limpio_v2 v
JOIN personas p
  ON p.sexo = v.sexo_1 AND p.fecha_nac = v.fecha_nac1_date_v
WHERE v.fecha_mat_date_v IS NOT NULL AND v.fecha_div_date_v IS NOT NULL;

-- Calcular edades al matrimonio y al divorcio a partir de las fechas
INSERT INTO edades (persona_id, edad_matrimonio, edad_divorcio)
SELECT
  p.id,
  TIMESTAMPDIFF(YEAR, p.fecha_nac, m.fecha_mat),
  TIMESTAMPDIFF(YEAR, p.fecha_nac, m.fecha_div)
FROM matrimonios m
JOIN personas p ON m.persona_id = p.id
WHERE m.fecha_mat IS NOT NULL AND m.fecha_div IS NOT NULL;
