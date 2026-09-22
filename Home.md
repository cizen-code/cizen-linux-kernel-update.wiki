# Kernel Update Cizen — Wiki

Scripts para mantener el **kernel de Arch Linux** actualizado (kernel custom
`linux-cizen-v3`) y la **suite de actualización del sistema**, con
notificaciones de escritorio accionables y flujos de compilación a plena
prioridad.

## Componentes

| Componente | Ruta | Descripción |
|---|---|---|
| Motor de kernel | `/usr/local/bin/kernel-update/kernel-update.sh` | Descarga → Kconfig → build → pacman → UKI |
| Notificador | `/usr/local/bin/kernel-update/kernel-update-notify.sh` | Vigila releases de kernel.org, notifica una vez por release |
| Menú interactivo | `/usr/local/bin/kernel-update/kernel-update-menu.sh` | Elige modo antes de compilar |
| Verificación post-boot | `/usr/local/bin/kernel-update/kernel-update-verify.sh` | Tras cada arranque compara perfil/boot/journal |
| Rollback dual-kernel | `/usr/local/bin/kernel-update/kernel-update-rollback.sh` | Restaura el kernel previo archivado (`krollback`) |
| Config base | `/usr/local/bin/kernel-update/profiles/` | Perfil + `linux-*-cizen-v3.config` |
| Suite del sistema | `/usr/local/bin/arch-update/` | Repos oficiales + AUR + Flatpak + noticias |
| Helper compartido | `/usr/local/bin/arch-open-terminal.sh` | Abre terminal (lo usan ambas suites) |
| Units | `~/.config/systemd/user/` + `/etc/systemd/system/` | Timers + oneshots |

## Enlaces

- Home
- [kernel-update-menu (modos de ejecución)](kernel-update-menu)
- [kernel-update-notify (notificador de releases)](kernel-update-notify)
- [arch-update-checker (suite del sistema)](arch-update-checker)
- [Publicar cambios](publish)
- [CHANGELOG.md](https://github.com/cizen-code/cizen-linux-kernel-update/blob/main/CHANGELOG.md)