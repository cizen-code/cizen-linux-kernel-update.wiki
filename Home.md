# Kernel Update Cizen — Wiki

Scripts para mantener el **kernel de Arch Linux** actualizado (kernel custom
`linux-cizen-v3`) y la **suite de actualización del sistema**, con
notificaciones de escritorio accionables y flujos de compilación a plena
prioridad.

## Componentes

| Componente | Ruta | Descripción |
|---|---|---|
| Motor de kernel | `kernel-update.sh` | Descarga → Kconfig → build → pacman → UKI |
| Notificador | `kernel-update-notify.sh` | Vigila releases de kernel.org, notifica una vez por release |
| Menú interactivo | `kernel-update-menu.sh` | Elige modo antes de compilar |
| Suite del sistema | `arch-update-checker/*` | Repos oficiales + AUR + Flatpak + noticias |
| Timer de usuario | `systemd/user/*` | Notificación cada 6 h |

## Enlaces

- Home
- [kernel-update-menu (modos de ejecución)](kernel-update-menu)
- [kernel-update-notify (notificador de releases)](kernel-update-notify)
- [arch-update-checker (suite del sistema)](arch-update-checker)
- [Publicar cambios](publish)