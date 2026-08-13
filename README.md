# Aula Clara

Aplicación web progresiva para seguimiento de estudiantes. Funciona en computadora, tableta y iPad desde un navegador moderno.

## Funciones incluidas

- Grupos y periodos escolares.
- Importación de listas `.xlsx`, `.xls` y `.csv`.
- Directorio y expediente individual.
- Asistencia por fecha: presente, ausente, justificada y retardo.
- Corrección individual y eliminación completa de la asistencia de una fecha.
- Actividades, proyectos, ponderaciones y captura de calificaciones.
- Puntos extra con motivo.
- Observaciones académicas, de conducta, reconocimientos y acuerdos.
- Panel con asistencia, entrega de evidencias y derecho a examen.
- Derecho a ordinario: mínimo 80% de asistencia y 80% de evidencias entregadas.
- Derecho a extraordinario: mínimo 60% de asistencia y 60% de evidencias entregadas.
- Exportación de calificaciones en CSV.
- Respaldo y restauración de todos los datos en JSON.
- Vaciado seguro de datos y eliminación de grupos mediante confirmación.
- Diseño adaptable e instalable como PWA.

## Probar en la computadora

Por seguridad del navegador, no conviene abrir `index.html` con doble clic. Inicia un servidor web en esta carpeta:

```powershell
python -m http.server 8765
```

Después abre `http://localhost:8765`.

## Usarla en iPad y computadora

La forma recomendada es publicar el contenido de esta carpeta en un servicio HTTPS estático (GitHub Pages, Cloudflare Pages, Netlify o el servidor institucional). Luego:

1. Abre la dirección publicada en Safari.
2. Toca **Compartir**.
3. Elige **Agregar a pantalla de inicio**.

La app guarda la información en el navegador del dispositivo. En esta primera versión los datos no se sincronizan automáticamente entre dispositivos. Usa **Crear respaldo** y **Restaurar** para trasladarlos. Para sincronización automática y cuentas de usuario, la siguiente etapa debe conectar la app a una base de datos (por ejemplo Supabase/Firebase o Google Sheets con Apps Script).

## Formato de la lista

La primera hoja del Excel debe tener una fila de encabezados. La aplicación reconoce variantes de:

| Nombre | Matrícula | Correo | Teléfono |
|---|---|---|---|
| Ana Torres | 001 | ana@ejemplo.mx | 6860000000 |

Solo el nombre es obligatorio. Si se vuelve a importar la misma matrícula o nombre, se actualiza el registro en lugar de duplicarlo.

Una evidencia se considera entregada cuando se captura una calificación para esa actividad, incluso cuando la calificación sea cero. Una casilla vacía se considera evidencia no entregada. Los porcentajes para ordinario y extraordinario pueden modificarse en **Grupos y datos**.

## Privacidad

Los datos permanecen en el navegador hasta que se borren los datos del sitio. Descarga respaldos periódicos y guárdalos en una ubicación institucional segura. No publiques respaldos JSON ni listas de estudiantes en repositorios públicos.
