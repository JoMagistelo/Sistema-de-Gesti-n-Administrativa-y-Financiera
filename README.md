# Sistema de Gestión Administrativa y Financiera — DEAF

Prototipo independiente, no oficial, para presentar a la Dirección Ejecutiva de Administración y Finanzas de la Secretaría de Gestión Integral de Riesgos y Protección Civil de la Ciudad de México. Todos los datos, folios, importes y flujos son ficticios. No introducir información real.

## Ejecutar localmente

Abre `index.html` en un navegador moderno. Para probar la caché del service worker, sirve la carpeta con `python -m http.server 8000` y abre `http://localhost:8000`.

## Publicar en GitHub Pages

1. Crea un repositorio vacío público, por ejemplo `demo-gestion-administrativa`.
2. Descomprime este ZIP; sube **el contenido de la carpeta** a la raíz del repositorio (no una carpeta contenedora).
3. En Settings → Pages, selecciona Deploy from a branch → main → / (root), y guarda.
4. GitHub mostrará la URL publicada. Comparte esa URL como una propuesta no oficial.

Opcional en PowerShell, desde la carpeta extraída (requiere Git y un repositorio vacío creado previamente):

```powershell
git init
git add .
git commit -m "Demo de gestion administrativa y financiera"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/demo-gestion-administrativa.git
git push -u origin main
```

## Recorrido sugerido

- Inicia sesión con el perfil directivo (sin contraseña ni correo).
- Abre Adecuaciones, revisa la solicitud AF-2026-003 y autorízala. El presupuesto modificado se redistribuye conservando el total.
- Consulta Control presupuestal y registra un avance. Se valida el orden de los momentos contables.
- Genera un informe, revisa la vista previa e imprime a PDF o descarga CSV (compatible con Excel).
- Revisa la Bitácora. Cierra sesión e ingresa como perfil de consulta para ver las restricciones.
- En Accesos y seguridad, el perfil directivo puede restaurar los datos iniciales.

## Alcance

- SPA HTML/CSS/JS sin compilación ni librerías externas. Diseño adaptable, paleta institucional guinda/dorado/gris. Identificador gráfico propio de la propuesta; no incluye escudos ni logotipos oficiales sin verificar. Se puede reemplazar por los archivos oficiales autorizados.
- localStorage para datos ficticios, sessionStorage para perfil y expiración local a 30 minutos de inactividad, service worker para caché de los archivos estáticos después de la primera visita HTTPS (o localhost).
- El acceso, permisos, autorización y bitácora son simulaciones de interfaz, no controles de seguridad reales. GitHub Pages es alojamiento estático y público; no debe almacenar datos institucionales. Los datos persisten por navegador/origen; no se sincronizan entre dispositivos. No hay envío de correos ni ejecución programada en segundo plano. El mes de informe es una etiqueta de referencia, no un filtro histórico. CSV, no XLSX nativo; PDF a través del diálogo de impresión.
- Para producción: backend, autenticación institucional, MFA, roles verificados por servidor, base de datos, cifrado, respaldo y bitácora inalterable, entre otros controles sujetos a validación institucional.

## Verificación

Sintaxis JS validada con Node. Pruebas de lógica y renderizado de cadenas HTML en Node con entorno DOM simulado. Se comprobó navegación de nueve módulos, autorización de adecuación y conservación del presupuesto total, generación de instantáneas, permisos y persistencia simulada. El entorno de ejecución bloqueó la navegación de Chromium (ERR_BLOCKED_BY_ADMINISTRATOR); no se realizó verificación visual en navegador, de descarga/impresión real ni de service worker offline.

Referencias de denominación y paleta: https://proteccioncivil.cdmx.gob.mx/secretaria/directorio y Manual de Identidad Gráfica Institucional del Gobierno de la Ciudad de México 2024–2030. Esta propuesta no está avalada por la dependencia.
