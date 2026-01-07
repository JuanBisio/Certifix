# Contexto Maestro del Proyecto: [Nombre de tu App]

## 1. Visión General

MVP para conexión de servicios técnicos certificados.

## 2. Reglas de Negocio (RN)

- 1. Reglas de Registro y Validación

RN-01: Exclusividad de Rol: Un usuario no puede ser Prestador y Cliente con el mismo correo electrónico en la misma sesión. Debe elegir un rol al iniciar, aunque la base de datos permita tener ambos perfiles vinculados a un mismo ID único.

RN-02: Filtro de Verificación: Ningún prestador podrá visualizar solicitudes de trabajo ni recibir notificaciones si su campo esta_verificado es igual a false.

RN-03: Integridad de Documentación: El documento de certificación subido no puede ser modificado una vez que ha sido aprobado por el administrador, a menos que se solicite una re-verificación.

2. Reglas de la Dinámica de Trabajo (Match)

RN-04: Caducidad de la Oferta: Una solicitud de trabajo en estado pendiente caducará automáticamente después de 2 horas (configurable) si ningún prestador la acepta, notificando al cliente para que reintente o ajuste la descripción.

RN-05: Regla del "Primero en llegar": Una solicitud solo puede tener un prestador_id asignado. El sistema debe bloquear la transacción en el momento en que el primer prestador presione "Aceptar", enviando un mensaje de "Trabajo ya tomado" a los demás.

RN-06: Límite de Trabajos Simultáneos: Para garantizar la calidad y rapidez, un prestador no puede aceptar un nuevo trabajo si ya tiene uno en estado aceptado o en_progreso. Debe finalizar el actual para ver nuevas ofertas.

3. Reglas de Pago y Transparencia

RN-07: Pago por Adelantado (Escrow): El cliente debe realizar el pago una vez que el prestador acepta el trabajo. El dinero se mantiene en "estado de custodia" y no se libera al prestador hasta que ambas partes confirmen la finalización.

RN-08: Comisión de la Plataforma: El sistema calculará automáticamente una comisión (ej. 10%) sobre el monto total del trabajo antes de mostrar el pago final al prestador.

4. Reglas de Finalización y Evidencia

RN-09: Evidencia Obligatoria: El botón "Finalizar Trabajo" para el prestador solo se habilitará una vez que se haya cargado al menos un archivo (foto o video) a la tabla de evidencia_finalizacion.

RN-10: Tiempo de Disputa: Una vez que el prestador marca el trabajo como finalizado, el cliente tiene 24 horas para confirmar o reportar un problema. Si no hay acción del cliente en ese tiempo, el sistema asume finalización exitosa y libera el pago.

## 3. Requerimientos Funcionales (RF)

- 1. Gestión de Usuarios y Perfiles

RF-01: Registro y Autenticación: El sistema debe permitir el registro de usuarios mediante email y contraseña, asignando un rol único (Prestador o Consumidor).

RF-02: Perfil del Prestador: El sistema debe permitir al prestador cargar su nombre, teléfono, rubro profesional y una imagen/PDF de su certificación o matrícula.

RF-03: Definición de Zona: El sistema debe permitir al prestador seleccionar una zona geográfica o radio de cobertura para la prestación de sus servicios.

RF-04: Verificación de Cuenta: El sistema debe restringir el acceso a las solicitudes de trabajo a aquellos prestadores cuyo estado de verificación sea "Pendiente" o "Rechazado".

2. Conexión de Servicios (El Núcleo)

RF-05: Creación de Solicitudes: El sistema debe permitir al consumidor crear una solicitud de servicio indicando rubro, descripción del problema y ubicación.

RF-06: Gestión de Disponibilidad: El sistema debe permitir al prestador cambiar su estado entre "Activo" e "Inactivo" con un solo toque.

RF-07: Notificación de Match: El sistema debe notificar automáticamente a los prestadores activos y verificados cuando se cree una solicitud que coincida con su rubro y zona.

RF-08: Aceptación de Trabajo: El sistema debe permitir que el primer prestador que responda a una solicitud la "tome", cambiando el estado de la misma a "Aceptada" y bloqueándola para otros.

3. Flujo de Pago y Cierre

RF-09: Pasarela de Pago: El sistema debe integrar un módulo de pago externo para procesar el costo del servicio una vez que el prestador acepte el trabajo.

RF-10: Registro de Evidencia: El sistema debe obligar (o permitir, según tu regla de negocio) la carga de una foto o video antes de marcar el trabajo como "Finalizado" para prevenir disputas.

RF-11: Confirmación de Ambas Partes: El sistema debe requerir que tanto el cliente como el prestador confirmen la finalización del trabajo para cerrar el ciclo en la base de datos.

4. Administración y Seguridad

RF-12: Historial de Trabajos: El sistema debe permitir a ambos usuarios ver una lista simplificada de sus trabajos pasados y en curso.

RF-13: Soporte por Problemas: El sistema debe permitir al usuario reportar un problema mediante un botón de "Reportar incidente" vinculado a la evidencia cargada.

## 4. Lista de Endpoints a futuro:

1. Módulo de Usuarios (/usuarios)
   GET /usuarios/me: Obtiene el perfil del usuario autenticado.
   PATCH /usuarios/perfil: Actualiza nombre, teléfono o dirección del usuario.
   POST /usuarios/prestador/verificar: Sube link de certificación (Setea esta_verificado: false).
   PATCH /usuarios/prestador/disponibilidad: Toggle del estado disponible (true/false).

2. Módulo de Solicitudes de Trabajo (/trabajos)
   POST /trabajos: Cliente crea solicitud (Estado: pendiente).
   GET /trabajos/disponibles: Prestador lista trabajos por rubro_id y zona.
   PATCH /trabajos/:id/aceptar: Prestador toma el trabajo (Cambia estado a aceptado).
   GET /trabajos/historial: Lista todos los trabajos relacionados al usuario logueado.

3. Módulo de Pagos y Cierre (/pagos)
   POST /pagos/preferencia: Genera Checkout Pro de Mercado Pago para un trabajo_id.
   POST /pagos/webhook: Endpoint para recibir notificaciones de la pasarela (Update a pagado).
   POST /trabajos/:id/finalizar: Prestador sube foto de evidencia (Estado: finalizado).
   POST /trabajos/:id/confirmar: Cliente cierra el flujo (Estado: cerrado).

4. Módulo de Soporte (/disputas)
   POST /disputas: Cliente abre reclamo sobre un trabajo_id.
   GET /disputas/:id: Obtiene detalles, estado y evidencias del conflicto.

## 5. Stack Tecnológico

- Frontend: Expo (React Native) + NativeWind.
- Backend: NestJS + Prisma + Supabase.

## 6. Convenciones de Código

- Usar Clean Architecture.
- Nombramiento de variables en camelCase.
- Endpoints documentados con Swagger.
- Comentar el codigo en ingles (sin emojis)
