# Política de Privacidad

**Última actualización:** 29 de mayo de 2026  
**Aplicación:** NUVIX  
**Responsable del tratamiento:** Recalfreno  
**Contacto:** soporte@recalfreno.com

---

## 1. Introducción

Esta Política de Privacidad describe cómo Recalfreno recopila, usa y protege la información cuando se utiliza la aplicación móvil **NUVIX** (`com.recalfreno.facturacion`).

NUVIX es una aplicación orientada al uso operativo interno de la organización para procesos de facturación, picking, empaque, guías, trazabilidad y gestión de pedidos integrados con sistemas empresariales.

Al utilizar la aplicación, el usuario acepta las prácticas descritas en este documento.

---

## 2. Datos que recopilamos

### 2.1 Datos de autenticación y sesión (Odoo)

Para permitir el acceso a las funciones de la app, se procesan:

- Nombre de usuario y contraseña de Odoo (introducidos por el usuario)
- Identificador de usuario, base de datos y sesión de Odoo
- Nombre del empleado asociado a la cuenta
- Identificadores internos de empresa permitida

Estos datos se envían al servidor Odoo de la organización para autenticación y operaciones de negocio (consulta de pedidos, facturación, picking, etc.).

### 2.2 Datos de auditoría y trazabilidad (Firebase)

La aplicación utiliza servicios de **Google Firebase** para registrar eventos de auditoría y trazabilidad operativa, incluyendo:

- **Firebase Authentication** (autenticación anónima del dispositivo con Firebase)
- **Firebase Realtime Database**
- **Cloud Firestore**
- **Firebase Cloud Messaging** (notificaciones push)

Datos que pueden registrarse en estos servicios:

**Identificadores y datos técnicos**

- `deviceId` (identificador generado y almacenado en el dispositivo)
- `sessionId` (identificador de sesión de la aplicación)
- `actorId` (identificador interno de usuario/empleado, p. ej. `EMP-...` / `USR-...`)
- Versión de la aplicación y metadatos técnicos del evento
- Entorno de ejecución (desarrollo o producción)

**Datos de usuario/empleado**

- `username`
- `employeeName`

**Datos de actividad y trazabilidad**

- Tipo de operación realizada (login, logout, picking, facturación, impresión, etc.)
- Fecha y hora de los eventos
- Resultados, estados y errores de operaciones
- Datos operativos asociados, por ejemplo: identificadores de pedido, factura, guía, nombre de cliente/socio (`partnerName`), placa de transportista y otros campos necesarios para auditoría interna

### 2.3 Datos procesados localmente en el dispositivo

La aplicación puede almacenar localmente, para el funcionamiento de la sesión:

- Credenciales o tokens de sesión (según configuración de “recordar sesión”)
- Preferencias de configuración (impresora Bluetooth, opciones de la app)
- Identificador del dispositivo para trazabilidad

### 2.4 Permisos del dispositivo

La aplicación solicita los siguientes permisos:

| Permiso | Finalidad |
|---------|-----------|
| Internet | Conexión con Odoo y Firebase |
| Estado de red | Verificar conectividad |
| Bluetooth | Conexión con impresoras térmicas |
| Ubicación (Android 6–10) | Requerido por el sistema para escaneo Bluetooth en versiones antiguas; no se usa para rastreo de ubicación |
| Notificaciones | Envío de avisos operativos vía Firebase Cloud Messaging |

---

## 3. Finalidad del tratamiento

Los datos se utilizan exclusivamente para:

- Autenticación y operación de procesos de negocio en Odoo
- Auditoría interna y trazabilidad de operaciones
- Coordinación de pedidos, picking, facturación y empaque
- Soporte funcional y continuidad operativa de la aplicación
- Control operativo y seguridad (incluido registro de errores)
- Envío de notificaciones operativas autorizadas
- Impresión de etiquetas y documentos mediante dispositivos Bluetooth emparejados

No utilizamos los datos con fines publicitarios ni de perfilado comercial.

---

## 4. Base del tratamiento

El tratamiento se realiza en el marco de la relación laboral o contractual del usuario con la organización, y por el interés legítimo de Recalfreno para el control, la seguridad y la continuidad de sus procesos operativos internos.

---

## 5. Compartición de datos

Los datos pueden ser procesados por los siguientes proveedores tecnológicos necesarios para operar el servicio:

- **Odoo** (servidor ERP de la organización) — autenticación y datos de negocio
- **Google Firebase / Google Cloud** — auditoría, trazabilidad y notificaciones push

No vendemos datos personales ni los compartimos con terceros con fines comerciales o publicitarios.

---

## 6. Transferencias internacionales

Los datos procesados mediante Firebase/Google Cloud pueden almacenarse o tratarse en infraestructura ubicada fuera del país de origen del usuario. Estas transferencias se realizan con las medidas técnicas y contractuales aplicables del proveedor.

---

## 7. Conservación de los datos

- **Eventos de auditoría y trazabilidad en Firebase:** se conservan por un plazo de **1 año**.
- **Datos en Odoo:** se rigen por las políticas de retención de la organización en su sistema ERP.
- **Datos locales en el dispositivo:** se conservan mientras la sesión esté activa o hasta que el usuario cierre sesión o desinstale la aplicación.

---

## 8. Seguridad

Aplicamos medidas razonables de seguridad para proteger la información, incluyendo:

- Comunicación cifrada en tránsito (HTTPS/TLS) con Odoo y Firebase
- Control de acceso mediante credenciales de usuario autorizado
- Registro de eventos para auditoría interna

Ningún sistema es completamente infalible; recomendamos proteger el dispositivo con bloqueo de pantalla y no compartir credenciales.

---

## 9. Derechos de los usuarios

Los usuarios autorizados pueden contactar a Recalfreno para consultas relacionadas con el tratamiento de sus datos:

**Correo:** soporte@recalfreno.com

Atenderemos las solicitudes conforme a la normativa aplicable y a las políticas internas de la organización.

**Nota:** La eliminación de registros de auditoría almacenados en Firebase puede requerir gestión administrativa por parte de la organización. Los datos almacenados localmente en el dispositivo pueden eliminarse cerrando sesión o desinstalando la aplicación.

---

## 10. Menores de edad

NUVIX no está dirigida a menores de edad. Su uso está limitado a personal autorizado de la organización.

---

## 11. Cambios a esta política

Recalfreno puede actualizar esta Política de Privacidad cuando sea necesario. Cualquier cambio se publicará en la versión vigente con su fecha de actualización.

---

## 12. Contacto

Para preguntas sobre esta política o sobre el tratamiento de datos:

**Recalfreno**  
**Correo:** soporte@recalfreno.com
