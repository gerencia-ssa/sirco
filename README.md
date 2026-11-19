# SIRCO · Registro y Control de Oficios

Interfaz web de SIRCO (Servicio Nacional de Salud Pública · Coordinación Estatal Morelos).
Esta página **no contiene datos**: oficios, usuarios, contraseñas, rúbricas, plantillas y bitácora
permanecen en Google (Apps Script, Hojas y Drive). La página se comunica con el servidor de
Apps Script mediante la liga configurada en `API_URL` (dentro de `index.html`).

## Actualizar
- Cada nueva versión de la interfaz se sube sustituyendo `index.html` (Add file › Upload files).
- Si cambia la liga del servidor, edite `index.html`, busque `API_URL` con Ctrl+F y pegue la nueva liga `/exec`.

## Reglas
- Nunca subir `Code.gs`, hojas de cálculo, rúbricas, oficios ni archivos con datos personales.
- Cuenta de GitHub con verificación en dos pasos y acceso de edición solo para Administración.
