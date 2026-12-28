# CleanPrep

Herramienta portable para Windows 10/11 (64-bit) pensada para preparar equipos *master* antes de clonar o entregar, muestra utilidad básica ya que es el uso para la cual está pensada.

Desarrollado en Python con asistencia de IA. Toda la lógica de despliegue (Modo Auditoría, limpieza de perfiles y configuración desatendida de Windows) fue definida, revisada y probada por mí en equipos reales.

## Qué hace

- Verifica si Windows está corriendo en **Modo Auditoría** y permite ingresar con un clic (reabriendo el programa automáticamente al reiniciar).
- Detecta y elimina cuentas locales anteriores, perfiles registrados en el sistema y carpetas residuales en `C:\Users`.
- Genera el archivo de respuesta y ejecuta `sysprep.exe /generalize /oobe` con:
  - Cuenta local de tipo Administrador (con o sin contraseña) e inicio de sesión automático.
  - Idioma y formato regional Español (Uruguay), teclado Latinoamericano y zona horaria Montevideo.
  - Omisión de las pantallas iniciales de bienvenida (OOBE).
  - Limpieza automática de `unattend.xml` al primer inicio.
- Comprueba automáticamente si hay una versión más reciente en **Releases**.

## Uso

1. Copiar `CleanPrep.exe` en un pendrive y ejecutarlo en el equipo *master*.
2. Entrar en **Modo Auditoría** si todavía no se inició en ese modo.
3. Usar **Borrar usuarios** para quitar cuentas y perfiles previos.
4. Definir el usuario por defecto, elegir si apagar o reiniciar, y ejecutar **Sysprep**.

## Descarga

La última versión compilada está disponible en la sección [Releases](https://github.com/IgnacioAlonsoSclavo/CleanPrep/releases/latest).
