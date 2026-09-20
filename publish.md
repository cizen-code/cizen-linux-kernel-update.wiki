# Publicar cambios

El repo está en `~/cizen-linux-kernel-update/` (copia espejo). Los scripts
**operativos** viven en las rutas reales del sistema y el repo mantiene
copias para publicar.

## Estructura de fuentes

| Operativo (sistema) | Espejo en el repo |
|---|---|
| `/usr/local/bin/kernel-update/kernel-update.sh` | `kernel-update/kernel-update.sh` |
| `/usr/local/bin/kernel-update/kernel-update-notify.sh` | `kernel-update/kernel-update-notify.sh` |
| `/usr/local/bin/kernel-update/kernel-update-menu.sh` | `kernel-update/kernel-update-menu.sh` |
| `/usr/local/bin/kernel-update/kernel-update-verify.sh` | `kernel-update/kernel-update-verify.sh` |
| `/usr/local/bin/kernel-update/kernel-update-rollback.sh` | `kernel-update/kernel-update-rollback.sh` |
| `/usr/local/bin/kernel-update/tests/selftest.sh` | `kernel-update/tests/selftest.sh` |
| `/usr/local/bin/kernel-update/profiles/` | `kernel-update/profiles/` |
| `/usr/local/bin/arch-update/*.sh` + `/usr/local/bin/arch-open-terminal.sh` | `arch-update-checker/` |
| `~/.config/systemd/user/kernel-update-notify.{service,timer}` | `systemd/user/` |
| `~/.config/systemd/user/arch-update-notify.service` | `systemd/user/` |
| `/etc/systemd/system/arch-update-checker.{service,timer}` | `systemd/system/` |

## Flujo

1. Editar el script **operativo** en su ruta del sistema.
2. Copiarlo al repo: `cp /usr/local/bin/kernel-update/kernel-update.sh ~/cizen-linux-kernel-update/kernel-update/`
3. Commitear y subir:

```bash
cd ~/cizen-linux-kernel-update
git add -A
git commit -m "descripción del cambio"
git push
```

- Autenticación por **SSH** (llave `~/.ssh/id_ed25519`), sin tokens.
- El `.gitignore` excluye artefactos de build, `.config` y secretos.

## Wiki

La documentación pública es este repo aparte:
`~/cizen-linux-kernel-update.wiki/` (rama `master`, remoto
`git@github.com:cizen-code/cizen-linux-kernel-update.wiki.git`). Tras publicar
cambios en los scripts, actualiza las páginas afectadas y súbelas igual:

```bash
cd ~/cizen-linux-kernel-update.wiki
git add -A
git commit -m "Wiki: descripción del cambio"
git push
```

Páginas: `Home`, `kernel-update-menu`, `kernel-update-notify`,
`arch-update-checker`, `publish`.