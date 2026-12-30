<a href="https://github.com/IgnacioAlonsoSclavo/CleanPrep/releases/latest"><img src="assets/banner.svg" alt="CleanPrep - Prepará equipos master de Windows 10/11 sin vueltas" width="100%" /></a>
<p align="center">
  <a href="#como-funciona">Cómo funciona</a> ·
  <a href="#configuracion">Configuración</a> ·
  <a href="#uso">Uso</a> ·
  <a href="#desarrollo">Desarrollo</a>
</p>

Herramienta portable para Windows 10/11 (64-bit) pensada para preparar equipos *master* antes de clonar o entregar. Reúne en una sola ventana lo que normalmente se hace a mano entre Modo Auditoría, limpieza de perfiles y `sysprep`.

<a name="como-funciona"></a>

## Cómo funciona

<table>
  <tr>
    <td width="62%">
      <img src="assets/preview.png" alt="CleanPrep en modo normal y listo en Modo Auditoría" width="100%" />
    </td>
    <td width="38%" valign="top">
      <h3>Utilidades</h3>
      <p>CleanPrep evita imágenes con usuarios residuales o fallos de Sysprep, validando cada requisito antes de habilitar el paso siguiente.</p>
      <ul>
        <li><b>Modo Auditoría:</b> reinicia en Auditoría y reabre el programa solo al volver.</li>
        <li><b>Limpieza completa:</b> borra cuentas locales, perfiles registrados y carpetas en <code>C:\Users</code>.</li>
        <li><b>Sysprep desatendido:</b> crea el usuario administrador, omite OOBE y entra directo al escritorio.</li>
      </ul>
      <p><a href="https://github.com/IgnacioAlonsoSclavo/CleanPrep/releases/latest"><b>Descargar última versión</b></a></p>
    </td>
    
  </tr>
</table>

<a name="configuracion"></a>

## Configuración preaplicada

*Esta configuración esta en base a las necesidades propias y de la empresa en la que trabajo*

| Apartado | Qué deja configurado |
| --- | --- |
| **Sysprep** | `/generalize /oobe` con elección de **Apagar** o **Reiniciar** al finalizar |
| **Usuario** | Cuenta local de tipo **Administrador** (con o sin contraseña) y sin vencimiento |
| **Inicio** | Omite todas las pantallas de bienvenida (OOBE) y entra directo al escritorio |
| **Idioma y región** | Español (Uruguay) (`es-UY`) y teclado Español Latinoamericano |
| **Zona horaria** | Montevideo (`UTC-03:00`) |
| **Limpieza final** | Elimina `unattend.xml` de `Sysprep` y `Panther` en el primer inicio |
| **Actualizaciones** | Comprueba si hay una versión nueva en Releases y actualiza el `.exe` en el lugar |

<a name="uso"></a>

## Uso

1. Copiá `CleanPrep.exe` en un pendrive y ejecutalo en el equipo *master*.
2. Si el indicador está en rojo, hacé clic en **Entrar en Modo Auditoría** (dejá el pendrive conectado durante el reinicio).
3. Ya en Modo Auditoría, usá **Borrar usuarios** para eliminar cuentas y perfiles anteriores sin dejar restos.
4. Elegí el nombre de usuario (y contraseña si querés), seleccioná **Apagar** o **Reiniciar** y ejecutá **Sysprep**.

## Historial de cambios
<!-- CHANGELOG:START -->
### [v1.4.0](https://github.com/IgnacioAlonsoSclavo/CleanPrep/releases/tag/1.4.0) — 30/12/2026

- Soporte opcional de scripts post-booteo (.ps1, .bat, .cmd, .reg, .vbs, .exe) desde el Paso 3, con ejecución ordenada al primer inicio y auto-borrado completo al terminar.
- Preservación del nombre original de cada script y soporte interactivo en consola.
- Resumen de scripts configurados en el Paso 4 y en la confirmación final antes de Sysprep.

### [v1.3.0](https://github.com/IgnacioAlonsoSclavo/CleanPrep/releases/tag/1.3.0) — 30/12/2026

- Nueva interfaz plana estilo Windows 11 en 2 paneles y asistente de 4 pasos.
- Navegación guiada que bloquea el avance hasta completar cada paso previo.
- Íconos de estado suavizados y vista previa en tiempo real de la configuración de Sysprep.

### [v1.2.4](https://github.com/IgnacioAlonsoSclavo/CleanPrep/releases/tag/1.2.4) — 29/12/2026

- Modo Auditoría más seguro: ya no utiliza `audit.xml` al entrar en auditoría, evitando bloqueos de inicio de sesión al reiniciar.
- Mejoras en el borrado de usuarios: limpieza más confiable de perfiles, carpetas residuales, OneDrive y cuentas Entra ID, protegiendo las cuentas del sistema de Windows 11.
- Mejor compatibilidad con Windows 10/11 (x64 y ARM64): detección automática del idioma del sistema, políticas de contraseña y avisos previos (Windows Home, BitLocker y dominio/Entra ID).
- Correcciones de estabilidad en la interfaz, reparación de apps conflictivas (AppX) y mejoras de seguridad en el actualizador automático.

### [v1.2.3](https://github.com/IgnacioAlonsoSclavo/CleanPrep/releases/tag/1.2.3) — 28/12/2026

- Corrección del error de archivo de respuesta inválido en `auditUser`: `audit.xml` ahora usa un único comando corto (≤ 259 caracteres) con `cleanprep_audit.cmd` (compatible con rutas largas, espacios, paréntesis y acentos) y limpia los temporales al finalizar el ciclo.
- Corrección del error `Failed to load Python DLL` al relanzar el programa automáticamente tras actualizar (reseteo de variables internas de PyInstaller y soporte UTF-8).
- División de comandos de limpieza en `FirstLogonCommands` (≤ 259 caracteres), detección de reinicio pendiente de Windows Update y corrección de manejo de excepciones en hilos secundarios.

### [v1.2.2](https://github.com/IgnacioAlonsoSclavo/CleanPrep/releases/tag/1.2.2) — 28/12/2026

- Liberación automática del almacenamiento reservado de Windows (`ReserveManager\ActiveScenario` y DISM) antes de entrar en Modo Auditoría o ejecutar Sysprep, evitando el error `0x800F0975`.
- Detección y reintento guiado si el error `0x800F0975` persiste por actualizaciones o reinicios pendientes de Windows Update.

### [v1.2.1](https://github.com/IgnacioAlonsoSclavo/CleanPrep/releases/tag/1.2.1) — 28/12/2026

- Mejora tipográfica en los indicadores de Modo Auditoría.
- Ajuste del margen inferior de la ventana (sin espacio vacío debajo de Ejecutar Sysprep).

### [v1.2.0](https://github.com/IgnacioAlonsoSclavo/CleanPrep/releases/tag/1.2.0) — 28/12/2026

- **Modo Auditoría:** Acceso rápido con reapertura automática al reiniciar.
- **Limpieza de perfiles:** Eliminación de usuarios locales, perfiles y carpetas residuales en `C:\Users`.
- **Automatización con Sysprep:** Ejecución de `sysprep /generalize /oobe` preconfigurado para Uruguay (`es-UY`), teclado Latinoamericano, zona horaria de Montevideo y usuario administrador con inicio de sesión automático.
- **Actualizaciones automáticas:** Búsqueda de nuevas versiones directamente desde GitHub Releases.
<!-- CHANGELOG:END -->

<a name="desarrollo"></a>

## Desarrollo

Desarrollado en Python con asistencia de IA. Toda la lógica de despliegue (Modo Auditoría, limpieza de perfiles y configuración desatendida de Windows) fue definida, revisada y probada por mí en equipos reales.
