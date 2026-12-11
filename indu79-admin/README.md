# Indu 79 — Gestión de clientes (prototipo)

## Probar
Abrí `index.html` en un navegador moderno. Podés crear clientes, asignar límites de reseñas/publicaciones/campañas, actualizar avances, ver calendario por día/semana/mes, filtrar por semáforo y exportar los datos a JSON.

## Importante
Esta versión inicial guarda los datos en `localStorage` del navegador. No es todavía una base persistente Firebase ni tiene autenticación: se trata del prototipo funcional de interfaz y flujo. No cargues datos sensibles todavía.

## Siguiente etapa: Firebase + Vercel
1. Crear un proyecto Firebase.
2. Activar Authentication (Email/Password) y crear un usuario administrador único.
3. Crear Cloud Firestore.
4. Configurar reglas para que solo el usuario autenticado autorizado lea/escriba los datos.
5. Añadir SDK/config de Firebase al proyecto y reemplazar almacenamiento local por Firestore.
6. Desplegar el sitio en Vercel.

Nunca publicar claves privadas de service account en el frontend. La configuración web de Firebase y reglas seguras son necesarias para completar el despliegue.
