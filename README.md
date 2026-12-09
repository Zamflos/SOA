# SOA - Smart Fit Web Service

Proyecto de E-Marketing y SOA  
Proyecto que incluye dos en uno para el entregable final de las materias de E-Marketing y SOA.

## Requisitos

- Python 3.8+
- MySQL o MariaDB (recomendado: XAMPP)
- Navegador web

## Configuración de la Base de Datos

1. Inicia MySQL/MariaDB (en XAMPP: abre el panel de control y arranca Apache + MySQL).
2. Abre phpMyAdmin (`http://localhost/phpmyadmin`) o usa el cliente de MySQL.
3. Ejecuta los scripts en este orden:
   - `database/01_esquema.sql` (crea la base de datos `smartfit` y las tablas)
   - `database/02_stored_procedures.sql` (crea las funciones, vistas y stored procedures)

La configuración por defecto espera:
- Host: `127.0.0.1`
- Puerto: `3306`
- Usuario: `root`
- Contraseña: (vacía)
- Base de datos: `smartfit`

Si tu MySQL tiene otra configuración, establece las variables de entorno:
```bash
set SMARTFIT_DB_HOST=127.0.0.1
set SMARTFIT_DB_PORT=3306
set SMARTFIT_DB_USER=root
set SMARTFIT_DB_PASS=tu_password
set SMARTFIT_DB_NAME=smartfit
```

## Ejecutar el Web Service

1. Clona el repositorio y entra a la carpeta `soa`:
   ```bash
   git clone https://github.com/Zamflos/SOA.git
   cd SOA/soa
   ```

2. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```

3. Ejecuta la aplicación:
   ```bash
   python app.py
   ```

4. Abre el navegador:
   - **Portal del cliente (socios)**: http://127.0.0.1:5000/
   - **Cliente de pruebas (desarrollador)**: http://127.0.0.1:5000/dev
   - Endpoint del Web Service: POST http://127.0.0.1:5000/ws/smartfit

## Portal del Cliente

El portal en `/` permite al socio:
- Ingresar con su número de socio
- Ver su membresía y segmento de marketing (Nuevo, Activo, Frecuente, En riesgo, Inactivo)
- Recibir alertas personalizadas según su segmento
- Ver y canjear promociones calculadas desde la base de datos

## Solución de problemas comunes

### "Error al comunicarse con la base de datos"

- Verifica que MySQL esté corriendo.
- Confirma que la base de datos `smartfit` exista (ejecuta los scripts SQL).
- Revisa usuario/contraseña (por defecto root sin password en XAMPP).
- Asegúrate de tener instalado `pymysql` (`pip install -r requirements.txt`).

### El cliente carga pero las solicitudes fallan

El frontend se sirve estáticamente. La conexión a la BD ocurre solo cuando se envía una solicitud XML al endpoint `/ws/smartfit`.

## Estructura

- `soa/app.py` - Backend Flask (Web Service con XML + rutas de frontend)
- `soa/cliente/portal.html` - Portal del socio (marketing personalizado)
- `soa/cliente/index.html` - Cliente de pruebas para el desarrollador
- `soa/xml/` - Esquemas XSD de solicitud y respuesta
- `database/` - Scripts SQL y datos de ejemplo
