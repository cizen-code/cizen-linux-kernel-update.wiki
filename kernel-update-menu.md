# kernel-update-menu — modos de ejecución

El menú interactivo abre una terminal y deja elegir el modo antes de ejecutar
`kernel-update.sh`. Es el punto de entrada cuando haces clic en
**Validar y compilar** de la notificación.

## Modos

| Opción | Modo | Comando | Uso |
|---|---|---|---|
| 1 | check | `kernel-update.sh --check` | Valida la configuración; ofrece compilar después |
| 2 | checkfast | `CIZEN_BUILD_PRIORITY=normal kernel-update.sh --check` | Ídem a plena prioridad |
| 3 | build | `kernel-update.sh` | Compila e instala |
| 4 | buildfast | `CIZEN_BUILD_PRIORITY=normal kernel-update.sh` | Compila a plena prioridad |
| 5 | force | `kernel-update.sh --force` | Recompila forzando |
| 6 | check-update | `kernel-update.sh --check-update` | Consulta la release estable sin modificar |
| 0 | salir | — | Cierra el menú |

## Uso

```bash
~/kernel-update-menu.sh          # sin versión remota (consulta hábil)
~/kernel-update-menu.sh <remote> # con versión remota en el encabezado
```

## Variables de entorno

- `CIZEN_KERNEL_SCRIPT` — ruta de `kernel-update.sh` (por defecto `$HOME/kernel-update.sh`)
- `CIZEN_KERNEL_MENU_SCRIPT` — ruta del menú
- `KERNEL_RELEASES_JSON_URL` — fuente de releases.json (por defecto kernel.org)

## Atajos equivalentes en `~/.bashrc`

Las funciones `kcheck`, `kcheckfast`, `kbuild`, `kbuildfast`, `kforce` del
shell hacen lo mismo que las opciones del menú.