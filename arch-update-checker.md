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

## Variables útiles

- `--skip-news` — omite la consulta de noticias de Arch
- `--quick-refresh` — refresco rápido (solo repos, sin noticias)

## Notificación

El agente se lanza desde el checker con `runuser` hacia cada sesión gráfica
activa (envía la notificación vía `notify-send` con `--action`).