# Proyecto_TutorBot_AgudeloJulian

Sistema de gestión de tutorías académicas automatizado con **n8n**, **Telegram** y **Google Sheets**. Permite a estudiantes solicitar tutorías, a tutores confirmarlas/gestionarlas, y automatiza recordatorios y cierre de tutorías vencidas.

## Integrantes del grupo

- Julian Agudelo Vega
- Juan Arias

## Descripción general

TutorBot está compuesto por **tres workflows de n8n** que trabajan sobre una misma base de datos en Google Sheets (spreadsheet `TutorBot_DB`), y se comunican con los usuarios a través de **dos bots de Telegram** distintos: uno para estudiantes/tutores en el flujo principal, y otro dedicado exclusivamente a la gestión de tutores (Portal Tutor).

| Workflow | Archivo | Trigger | Función |
|---|---|---|---|
| **TutorBot - Bot Principal** | `TutorBot_Bot_Principal.json` | Telegram Trigger (mensajes/callbacks) | Bot conversacional para estudiantes: registro, solicitud de tutoría, asignación automática de tutor, confirmación/rechazo por el tutor (con botones inline), consulta y cancelación. |
| **TutorBot - Recordatorios y Finalización** | `TutorBot_Recordatorios_y_Finalizacion.json` | Schedule Trigger (diario 7 AM, America/Bogota) | Job automático: envía recordatorios de tutorías del día a estudiante y tutor, y cierra (marca "Finalizada" y libera el horario) las tutorías cuya fecha ya pasó. |
| **TutorBot - Portal Tutor** | `TutorBot_Portal_Tutor.json` | Telegram Trigger (bot dedicado `chat-tutores`) | Portal de autoservicio para tutores: se identifican con su ID de tutor y pueden ver sus tutorías, confirmar, finalizar o cancelar cualquiera de ellas por menú numérico. |

### Base de datos (Google Sheets)

Un único spreadsheet con las siguientes hojas:

| Hoja | Uso |
|---|---|
| `Estudiantes` | Registro de estudiantes (`id_estudiante`, `nombre`, `telegram_chat_id`, `carrera`) |
| `Tutores` | Directorio de tutores (`id_tutor`, `nombre`, `estado`, `especialidad_materias`, `telegram_chat_id`) |
| `Disponibilidad` | Horarios de tutores (`id_dispo`, `id_tutor`, `fecha`, `hora_inicio`, `hora_fin`, `estado`) |
| `Tutorías` | Solicitudes de tutoría y su ciclo de vida (`id_tutoria`, `id_estudiante`, `id_tutor`, `id_dispo`, `materia`, `fecha`, `hora`, `estado`, `chat_id_estudiante`, `chat_id_tutor`) |
| `Sesiones` | Estado conversacional del bot principal por usuario de Telegram (máquina de estados) |
| `SESSIONS_TUTOR` | Estado conversacional del Portal Tutor, independiente del anterior |

**Estados posibles de una tutoría:** `Solicitada` → `Asignada` → `Confirmada` → `Finalizada` (o `Rechazada` / `Cancelada` en cualquier punto antes de finalizar).

---

## Diagramas de flujo

### 1. Bot Principal (vista simplificada)

```mermaid
flowchart TD
    A[Telegram Trigger] --> B[Normalizar Entrada]
    B --> C[Leer Sesiones]
    C --> D[Determinar Sesión]
    D --> E{Comando o Callback}
    E -->|/start| R[Reset Sesión] --> MENU[Mostrar Menú Principal]
    E -->|menu_solicitar| F[Buscar Estudiante]
    F --> G{¿Estudiante Registrado?}
    G -->|No| H[Registrar nombre nuevo] --> MATERIA
    G -->|Sí| MATERIA[Elegir Materia]
    MATERIA --> FECHA[Elegir Fecha]
    FECHA --> ASIG[Motor de Asignación<br/>busca tutor disponible]
    ASIG -->|Tutor encontrado| CONF[Mostrar Confirmación]
    ASIG -->|Sin tutor| SINTUT[Avisar sin disponibilidad]
    CONF -->|confirma| CREA[Crear tutoría 'Solicitada'] --> NOTIFTUTOR[Notificar Tutor<br/>Aceptar / Rechazar]
    NOTIFTUTOR -->|Aceptar| ASIGNADA[Estado: Asignada] --> ESTUD1[Avisar estudiante]
    NOTIFTUTOR -->|Rechazar| RECHAZADA[Estado: Rechazada] --> LIBERA1[Liberar horario]
    E -->|menu_consultar| CONSULTA[Listar mis tutorías]
    E -->|menu_cancelar| CANCELMENU[Elegir tutoría a cancelar] --> CANCELADA[Estado: Cancelada]
    E -->|tutor_accept_/tutor_reject_| NOTIFTUTOR
    E -->|cancelar_*| CANCELADA
```

### 2. Recordatorios y Finalización (completo)

```mermaid
flowchart TD
    A[Schedule Trigger 7AM] --> B[Leer Tutorías]
    B --> C[Generar Tareas<br/>clasifica: recordatorio / finalizar]
    C --> D{Switch Tipo Tarea}
    D -->|recordatorio| E[Enviar Recordatorio<br/>a estudiante y tutor]
    D -->|finalizar| F[Marcar Finalizada]
    F --> G[Liberar Disponibilidad]
```

### 3. Portal Tutor (vista simplificada)

```mermaid
flowchart TD
    A[Telegram Trigger tutores] --> B[Normalizar Mensaje]
    B --> C[Leer Sesión Tutor]
    C --> D[Motor de Estados]
    D --> E{Rutas de Tutor}
    E -->|Sin identificar| F[Pedir ID de tutor] --> G[Validar ID contra hoja Tutores]
    G -->|Válido| H[Guardar identificación] --> MENU2[Menú: 1 Ver / 2 Confirmar / 3 Finalizar / 4 Cancelar]
    G -->|Inválido| F
    E -->|1 Ver tutorías| LIST[Listar tutorías Asignada/Confirmada]
    E -->|2 Confirmar| PID1[Pedir ID tutoría] --> VAL1[Validar] --> CONF2[Marcar Confirmada] --> NOTIF1[Avisar estudiante]
    E -->|3 Finalizar| PID2[Pedir ID tutoría] --> VAL2[Validar] --> FIN2[Marcar Finalizada + Liberar horario] --> NOTIF2[Avisar estudiante]
    E -->|4 Cancelar| PID3[Pedir ID tutoría] --> VAL3[Validar] --> CANC2[Marcar Cancelada + Liberar horario] --> NOTIF3[Avisar estudiante]
    E -->|/salir /cambiartutor| LOGOUT[Cerrar sesión] --> F
    MENU2 --> ENVIAR[Enviar Respuesta] & GUARDAR[Guardar Sesión Tutor]
```

> **Capturas del flujo real (canvas de n8n):** agregar en esta sección screenshots exportados desde el editor de n8n de cada workflow (`TutorBot - Bot Principal`, `TutorBot - Recordatorios y Finalización`, `TutorBot - Portal Tutor`). Los diagramas de arriba son una representación funcional generada a partir de la lógica real de cada workflow, no un reemplazo de la captura visual del canvas.

---

## Cómo importar los workflows

1. En n8n, ir a **Workflows → Import from File** y seleccionar cada uno de los 3 `.json` de este repositorio.
2. **Credenciales**: cada nodo hace referencia a credenciales por `id`/`name` que existen en la instancia original y no se exportan (n8n nunca exporta secretos). Después de importar, hay que:
   - Crear/reasignar una credencial **Google Sheets OAuth2** en todos los nodos `n8n-nodes-base.googleSheets`.
   - Crear/reasignar una credencial **Telegram API** (token de BotFather) en los nodos `n8n-nodes-base.telegram` / `telegramTrigger`. El Bot Principal y Recordatorios usan un bot; Portal Tutor usa un bot **distinto**, dedicado a tutores.
3. **Google Sheets**: crear un spreadsheet con las 6 hojas descritas arriba y actualizar el `documentId` y los `sheetName` (referenciados por `gid` numérico) en cada nodo Google Sheets para que apunten a tu copia. La hoja `SESSIONS_TUTOR` puede estar completamente vacía al importar — el propio Portal Tutor le agrega la fila de encabezados en su primera escritura real (nodo `Guardar Sesion Tutor`, operación `appendOrUpdate`).
4. **Workflow de errores** (opcional): el Bot Principal original apunta a un `errorWorkflow` interno (`TutorBot - Manejo de Errores`, con un nodo `Error Trigger` que notifica por Telegram) que no se incluye en este repo. Se puede recrear y volver a enlazar desde **Workflow Settings → Error Workflow**.
5. Activar los 3 workflows desde el toggle superior derecho una vez configuradas las credenciales y la hoja.

## Notas técnicas relevantes

- **`parse_mode` de Telegram**: los nodos de envío de Telegram fuerzan `additionalFields.parse_mode = "none"`. Es necesario porque n8n usa Markdown como modo de parseo por defecto, y los IDs de tutoría autogenerados (formato `chatId_timestamp`, con guion bajo `_`) rompen el parseo de Markdown y Telegram rechaza el mensaje sin avisar visiblemente si el nodo tiene `onError: continueRegularOutput`.
- **Máquina de estados por Google Sheets**: tanto el Bot Principal como el Portal Tutor son *stateless* a nivel de ejecución — cada mensaje de Telegram dispara una ejecución nueva, y el estado de la conversación (`pantalla_actual`, `paso_actual`, `datos_parciales`) se persiste en una hoja de sesiones y se lee al inicio de cada ejecución.
- **Motor de asignación automática** (Bot Principal): cruza disponibilidad libre de la fecha pedida, tutores activos que dictan la materia solicitada, y tutorías ya reservadas ese día, para asignar el primer horario disponible sin conflictos.
- **Reverificación de conflictos**: al aceptar el tutor, el Bot Principal vuelve a comprobar que el horario siga libre antes de confirmar en firme, por si dos estudiantes lo solicitaron casi al mismo tiempo.
