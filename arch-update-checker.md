# arch-update-checker — suite del sistema

Scripts que viven en `/usr/local/bin/` y comprueban actualizaciones de
**Arch Linux**: repositorios oficiales, AUR, Flatpak y noticias oficiales.
Generan un resumen en `/var/cache/arch-update-checker/pending`.

> Nota: la consulta de kernel.org se retiró de esta suite (2026-09-16); el
> kernel lo vigila por separado `kernel-update-notify.sh`.

## Componentes

| Script | Función |
|---|---|
| `arch-update-checker.sh` | Consulta repos oficiales + AUR + Flatpak + noticias; escribe el resumen |
| `arch-apply-updates.sh` | Aplica las actualizaciones (`pacman -Syu`, AUR, Flatpak) |
| `arch-update-notify-agent.sh` | Notificación de escritorio con acciones (Actualizar / Detalles) |
| `arch-show-pending.sh` | Muestra las actualizaciones pendientes |
| `arch-open-terminal.sh` | Abre una terminal con una ruta/comando (helpers) |

> Reinicio seguro de servicios: `arch-apply-updates.sh` reinicia los servicios
> cuyos paquetes se actualizaron, pero **nunca** los críticos/no reiniciables en
> caliente (dbus, gestores de display y sesión gráfica, `getty@*`, red y
> subsistemas del núcleo de systemd); esos quedan para un reinicio del sistema.
> El conjunto actualizado se calcula del `pacman.log` real (no de `pacman -Quq`
> previo) y el reinicio se hace unidad por unidad.

## Variables útiles

- `--skip-news` — omite la consulta de noticias de Arch
- `--quick-refresh` — refresco rápido (solo repos, sin noticias)

## Notificación

El agente se lanza desde el checker con `runuser` hacia cada sesión gráfica
activa (envía la notificación vía `notify-send` con `--action`).