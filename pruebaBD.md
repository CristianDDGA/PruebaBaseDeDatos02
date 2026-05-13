# Prueba Práctica Avanzada - Oracle SQL
**Estudiante:** Cristian Alonso Ango Andrango  
**Institución:** Universidad Técnica de Ambato (UTA)  
**Facultad:** FISEI  
**Carrera:** Ingeniería de Software  
**Asignatura:** Bases de Datos  
**Docente:** Ing. José Caiza  

---

## 1. Escenario Asignado
**Escenario:** Plataforma de Streaming  
**Entidades:** USUARIO, PELICULA, SUSCRIPCION, VISUALIZACION, PLAN  
**Regla de Integridad:** `ON DELETE CASCADE`  

## 2. Descripción del Proyecto
Este repositorio contiene la resolución de la prueba práctica de Bases de Datos. Se ha diseñado un modelo relacional para una plataforma de streaming, aplicando restricciones de integridad (PK, FK, UNIQUE, CHECK, NOT NULL) y la lógica de eliminación en cascada.

La nomenclatura utilizada para los atributos sigue el estándar solicitado: `ATR_ENT` (Ejemplo: `NOM_USU` para el nombre del usuario).

## 3. Modelo Entidad-Relación (MER)
El modelo resuelve las relaciones de muchos a muchos (N:M) mediante tablas de rotura:
- **SUSCRIPCION:** Tabla intermedia entre `USUARIO` y `PLAN`.
- **VISUALIZACION:** Tabla intermedia entre `USUARIO` y `PELICULA`.

*Nota: El diagrama físico realizado a mano se encuentra en la carpeta `/evidencias`.*

## 4. Estructura de la Base de Datos (DDL)
Se implementaron 5 tablas con las siguientes consideraciones:
- Uso de `CASCADE` para mantener la integridad referencial.
- Restricciones de validación en precios y obligatoriedad de campos.

## 5. Consultas Realizadas (DML)
Se incluyen ejemplos de manipulación de datos y consultas avanzadas sin el uso de JOINS (utilizando subconsultas), cumpliendo con los requisitos de:
- Operadores `IN`, `LIKE`, `BETWEEN`.
- Funciones de agregación (`AVG`).
- Manejo de errores de integridad (`ORA-02291`).

## 6. Evidencias
	- [x] Desarrollo manual (Hojas físicas)
	- [x] Scripts SQL funcionales
	- [x] Pruebas de validación de datos
	- [x] Análisis de atomicidad y borrado seguro

## Parte 4 — Análisis profesional (0.30 pts)

- **Atomicidad:** Es la propiedad ACID que garantiza que una transacción es una unidad indivisible: o se confirma toda (COMMIT) o se deshace toda (ROLLBACK).
- **DELETE sin WHERE:** Operación crítica que borra todos los datos de la tabla. En entornos de producción, esto puede causar pérdida masiva de información y se considera una falla grave.
- **ON DELETE CASCADE:** Regla que permite que al borrar una fila en la tabla padre se borren automáticamente las filas relacionadas en las tablas hijas, evitando registros huérfanos y manteniendo la integridad referencial.

---

## 7. Evidencias Oracle

En esta sección se documentan las pruebas realizadas en Oracle SQL Developer y las capturas de pantalla del entorno de desarrollo:

- [ ] Conexión a la base de datos Oracle
- [ ] Ejecución de scripts DDL (creación de tablas)
- [ ] Inserción de datos de prueba
- [ ] Validación de restricciones de integridad
- [ ] Pruebas de eliminación en cascada (CASCADE)
- [ ] Manejo de errores (ORA-02291, ORA-02292, etc.)

*Nota: Las capturas de pantalla de Oracle SQL Developer se encuentran en la carpeta `/evidencias`.*

---

## 8. Script SQL

A continuación se presenta el script DDL completo para crear la base de datos de la plataforma de streaming:

```sql
-- 1. PLAN
CREATE TABLE PLAN (
    ID_PLA NUMBER PRIMARY KEY,
    NOM_PLA VARCHAR2(50) NOT NULL,
    PRE_PLA NUMBER(5,2) CHECK (PRE_PLA > 0)
);

-- 2. USUARIO
CREATE TABLE USUARIO (
    ID_USU NUMBER PRIMARY KEY,
    NOM_USU VARCHAR2(100) NOT NULL,
    COR_USU VARCHAR2(100) UNIQUE NOT NULL
);

-- 3. PELICULA
CREATE TABLE PELICULA (
    ID_PEL NUMBER PRIMARY KEY,
    TIT_PEL VARCHAR2(150) NOT NULL,
    DUR_PEL NUMBER NOT NULL
);

-- 4. SUSCRIPCION (Tabla Intermedia)
CREATE TABLE SUSCRIPCION (
    ID_SUS NUMBER PRIMARY KEY,
    FEC_SUS DATE NOT NULL,
    FK_ID_USU NUMBER,
    FK_ID_PLA NUMBER,
    CONSTRAINT FK_USU_SUS FOREIGN KEY (FK_ID_USU) REFERENCES USUARIO(ID_USU) ON DELETE CASCADE,
    CONSTRAINT FK_PLA_SUS FOREIGN KEY (FK_ID_PLA) REFERENCES PLAN(ID_PLA) ON DELETE CASCADE
);

-- 5. VISUALIZACION (Tabla Intermedia)
CREATE TABLE VISUALIZACION (
    ID_VIS NUMBER PRIMARY KEY,
    FEC_VIS DATE DEFAULT SYSDATE,
    FK_ID_USU NUMBER,
    FK_ID_PEL NUMBER,
    CONSTRAINT FK_USU_VIS FOREIGN KEY (FK_ID_USU) REFERENCES USUARIO(ID_USU) ON DELETE CASCADE,
    CONSTRAINT FK_PEL_VIS FOREIGN KEY (FK_ID_PEL) REFERENCES PELICULA(ID_PEL) ON DELETE CASCADE
);
```

---

## 9. Evidencias de Prueba - Consultas e Inserción

### 9.1 Consultas SQL
![Consultas](Consultas.png)

### 9.2 Evidencia de Inserción
![Evidencia Inset](Evidencia%20Inset.png)

### 9.3 Evidencia Final
![Evidencia Final](evidenciaFinal.png)

### 9.4 Tablas de la Base de Datos
![Tablas](Tablas.png)

---

## 10. Galería de Evidencias - Pruebas Oracle

### 10.1 Modelo Entidad-Relación (MER y MR)
![Modelo Entidad-Relación](imagenes/Mer.jpg)

### 10.2 Diagrama de Relaciones
![Diagrama de Relaciones](imagenes/MR.jpg)

### 10.3 Scripts SQL en Oracle
![Scripts SQL](imagenes/SQL.jpg)

### 10.4 Ejecución de Consultas SQL
![Ejecución SQL 1](imagenes/SQL1.jpg)

### 10.5 Página de Prueba de Base de Datos
![Prueba BD Página 6](imagenes/pruebaBD_page-0006.jpg)

### 10.6 Evidencia Complementaria Parte 2
![Evidencia Parte 2](imagenes/Part2.jpg)

### 10.7 Imagen General de Evidencia
![Imagen General](imagenes/image.png)


---

© 2026 Cristian Ango - Ingeniería de Software