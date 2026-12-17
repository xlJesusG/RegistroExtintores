# REEXT — Guía Completa de Instalación, Uso y Despliegue en Empresas

**REEXT** es una aplicación web móvil para la inspección, control, consulta y reporte de extintores, diseñada con persistencia local (`localStorage`), validación estricta de seriales, historial de modificaciones y sincronización automática con **Google Drive**, **Google Sheets** y **correo electrónico corporativo** mediante **Google Apps Script**.

---

## 1. Funciones Clave de la Aplicación

- **Persistencia automática (`localStorage`):** Los registros, catálogos, check list, temas visuales y configuración se conservan al cerrar o recargar la página.
- **Serial único obligatorio:** No permite registrar seriales duplicados. Si detecta uno repetido, muestra una ventana flotante con los datos del extintor ya registrado.
- **Visor flotante de fotografías:** Al desplegar un registro en **Consulta** o **Historial**, el botón de foto abre una ventana flotante con descarga directa del archivo en formato `.jpg`.
- **Historial de modificaciones:** En **Consulta**, cada ficha desplegable muestra la bitácora con fecha/hora y descripción de los cambios realizados al extintor.
- **Reporte acumulado con pestañas:**
  - **Reporte Actual:** Resumen general con totales de equipos operativos, no operativos/mantenimiento y detalle de unidades.
  - **Resumen por Grupo:** Desglose agrupado por **Ubicación**, **Agente** o **Capacidad**.
- **Check List de base antigua:** Permite cargar archivos `.json` o `.csv`, marcar **Listo** o **Editar**, y pasar los verificados como nuevos registros mostrando previamente cuántos de cuántos fueron verificados (con **Aceptar** o **Cancelar**).

---

## 2. Estructura Automática en Google Drive

Al enviar los datos desde **Configuración y Respaldo**, el script crea o reutiliza esta estructura sin duplicar carpetas:

```text
Registro de Extintores/
└── 2026/
    └── Diciembre/
        ├── Extintores_Diciembre_2026   (Hoja de cálculo mensual)
        └── Imágenes/
            └── SERIAL_EXTINTOR.jpg     (Se sobrescribe si ya existe ese serial en el mes)
