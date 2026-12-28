SISTEMA DGT / INTERIOR - ACTUALIZACIÓN 2.0
ENTORNO EDUCATIVO CON DATOS FICTICIOS. NO ES UN SISTEMA OFICIAL.

NOVEDADES
- Nueva interfaz policial responsive con navegación por módulos y panel de indicadores.
- Consulta policial de DNI y matrícula con vista de relaciones e historial.
- Validación de consistencia DNI-matrícula al registrar multas y atestados.
- Si se registra una multa vinculada a una matrícula, se guarda el DNI del titular real del registro.
- Si se proporciona un DNI que no corresponde al titular de la matrícula, el alta se rechaza.
- Alta, consulta y desactivación de alertas policiales.
- Biblioteca de plantillas predeterminadas: identificación, control de tráfico, accidente,
  asistencia ciudadana, denuncia e incidencia general.
- Alta de atestados con plantillas y consulta de expedientes recientes.
- Registro de multas con catálogo de infracciones, agente, lugar, fecha, pruebas y observaciones.
- Resumen con atestados, multas pendientes, alertas activas y multas del día.
- Se conserva la base de datos existente y su contenido.

INSTALACIÓN
  pip install -r requirements.txt
  python app.py

Acceso local: http://localhost:5000
Panel de administración: http://localhost:5000/admin

NOTA SOBRE DATOS
Los datos de personas, vehículos, alertas, expedientes y sanciones son ficticios/de demostración.
No usar para decisiones reales, identificaciones oficiales, vigilancia ni procedimientos legales.


ACTUALIZACIÓN 2.1 - MÓDULOS OPERATIVOS
-------------------------------------
- Mapa de vehículos con posiciones registradas de forma manual o mediante GPS del
  navegador tras autorización explícita. No hay rastreo en segundo plano ni localización
  automática por matrícula.
- Asociación de cada posición a una llamada operativa.
- Gestión de llamadas, prioridad, unidad, agente, dirección y estado.
- Gestión de estacionamiento: denuncias, inmovilización con cepo, retirada por grúa,
  depósito, importes y seguimiento de estado. Se valida DNI frente al titular de matrícula.
- Registro de denuncias por agresión con datos del hecho, lesiones, asistencia médica,
  testigos, pruebas y llamada asociada.
- Migración idempotente al iniciar el servicio mediante Gunicorn o ejecución directa.
- Datos de demostración: no es un sistema oficial ni sustituye los procedimientos legales.

El mapa usa Leaflet y teselas de OpenStreetMap, por lo que requiere conexión a Internet.
La geolocalización del navegador requiere permiso del usuario y normalmente HTTPS o localhost.


ACTUALIZACION 2.2 - INTERFAZ UNIFICADA Y PERFILES DE AGENTE
============================================================
- Barra de navegación y hoja de estilos común en todas las páginas.
- Perfil individual por usuario de acceso: nombre completo y número de placa único.
- El módulo policial requiere iniciar sesión y completar el perfil antes de registrar actuaciones.
- La placa y el nombre del agente se rellenan desde la sesión; ya no se escriben a mano.
- Campo opcional para añadir la placa de un policía colaborador en llamadas, atestados,
  multas, actuaciones de aparcamiento y denuncias por agresión.
- Nuevas columnas añadidas mediante migraciones compatibles, conservando los registros.
- Los perfiles se asocian a las cuentas de usuario de la aplicación.
- Para dar de alta a otro agente, crea una cuenta de acceso desde administración y ese
  usuario completará su nombre y placa en "Mi perfil" al iniciar sesión.

PRIMER USO
----------
1. Inicia sesión con una cuenta autorizada.
2. Abre "Mi perfil" y guarda nombre completo y número de placa.
3. Entra en Operaciones. La placa se mostrará automáticamente.
4. Si interviene otro agente, introduce su número de placa en "Policía colaborador".
5. Los datos se guardan en la base SQLite del proyecto.

NOTAS
-----
Proyecto de demostración/gestión interna con datos ficticios. No es una aplicación oficial
ni consulta sistemas policiales o de tráfico externos. La geolocalización solo almacena
coordenadas capturadas de forma explícita y autorizada; no rastrea matrículas remotamente.
