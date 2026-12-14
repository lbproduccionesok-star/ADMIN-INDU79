# Indu 79 — Gestión de clientes

## Funciones incluidas
- Panel administrativo de clientes, planes y tareas.
- Calendario dinámico en vistas día, semana y mes.
- Seguimiento de reseñas, publicaciones y campañas con semáforo.
- Guardado local en el navegador (localStorage).
- Exportar todos los clientes como archivo JSON de respaldo.
- Exportar una ficha individual desde el detalle del cliente.
- Importar uno o varios clientes desde archivo JSON.
- Detección de duplicados por ID o por nombre y WhatsApp; permite actualizar o dejar omitido.

## Transferir datos entre celular y computadora
1. En el equipo donde cargaste los clientes, elegí “Exportar todos” o “Exportar este cliente”.
2. Compartí el archivo JSON por WhatsApp, correo, Drive, cable u otro medio.
3. En el dispositivo de destino, abrí el CRM y elegí “Importar clientes”.
4. Seleccioná el JSON y decidí si querés actualizar los registros que ya existan.

## Almacenamiento y límites
Los datos se almacenan en el navegador de cada dispositivo. No hay sincronización automática entre teléfono y computadora: la transferencia se hace con exportación/importación de JSON. Recomendamos hacer backups periódicos. Esta edición no incorpora login ni Firebase.

## Publicación
Aplicación estática apta para desplegar en Vercel. El alojamiento y el dominio no sincronizan el almacenamiento local entre dispositivos.
