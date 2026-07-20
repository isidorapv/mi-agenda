# Mi Agenda

Agenda web simple para planificar avances de obra: pedidos de materiales, trabajos a realizar y tareas generales, organizadas por obra y por mes.

Pensada para uso personal — funciona como un archivo único (`.html`), sin instalación, sin servidor y sin conexión a internet. Se puede ejecutar directo desde el computador o desde un pendrive.

## Cómo usarla

1. Descarga el archivo `.html` de este repositorio.
2. Ábrelo con doble clic (se abre en tu navegador).
3. La primera vez te va a pedir tu nombre. Después de eso, entras directo al menú de agendas.

No requiere instalar nada ni tener conexión a internet.

## Funcionalidad

- **Varias agendas en paralelo**, una por obra, cada una con su propio color e ícono.
- **Calendario mensual** con vista previa de las planificaciones de cada día.
- **Tres tipos de planificación**, cada una con sus propios campos:
  - *Pedido de materiales*: responsable, materiales y herramientas a pedir, con estado (No pedido / En camino / Llegó).
  - *Realización de trabajo*: título, resumen, ejecutor y checklist de herramientas/materiales necesarios.
  - *Otros*: checklist libre y notas.
- **Recordatorios con urgencia por color** (verde → amarillo → rojo → gris) según cuánto falta para la fecha, considerando también la hora de término.
- **Marcar como completado**, con opción de tildar automáticamente el checklist asociado.
- **Panel "Hoy"** con todo lo que ocurre en el día actual, cruzando todas las agendas.
- **Buscador** por título, responsable o ejecutor.
- **Deshacer** al eliminar una agenda o planificación (ventana de unos segundos).
- **Edición** de agendas y planificaciones ya creadas.
- **Guardado local**: los datos quedan en el navegador del computador donde se usa.
- **Vínculo a un archivo real** (`.json`) en el disco, en navegadores basados en Chromium (Chrome, Edge, Brave, Opera) — permite tener un respaldo portable y legible fuera de la app.
- **Exportar / Importar respaldo** en formato `.json`, disponible en cualquier navegador (incluido Firefox).

## Compatibilidad

Funciona en cualquier navegador moderno. La vinculación directa a un archivo del disco (botones "Abrir archivo" / "Guardar como archivo") solo está disponible en navegadores basados en Chromium (Chrome, Edge, Brave, Opera), ya que depende de la File System Access API. En otros navegadores, el respaldo se hace manualmente con "Exportar respaldo" / "Importar respaldo".

## Privacidad

Toda la información se guarda localmente (en el navegador o en un archivo elegido por el usuario). La aplicación no envía datos a ningún servidor.

## Compartir la agenda con otra persona

Al enviar el archivo `.html`, la otra persona parte con una agenda vacía — los datos no viajan dentro del HTML. Para compartir el contenido real, hay que enviar también el archivo `.json` exportado (o vinculado), y que la otra persona lo cargue con "Abrir archivo" o "Importar respaldo".
