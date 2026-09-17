# kernel-update-menu — modos de ejecución

El menú interactivo abre una terminal y deja elegir el modo antes de ejecutar
`kernel-update.sh`. Es el punto de entrada cuando haces clic en
**Validar y compilar** de la notificación.

## Modos

| Opción | Modo | Comando | Uso |
|---|---|---|---|
| 1 | check | `kernel-update.sh --absorb-rebels --check` | Valida la configuración; ofrece compilar después |
| 2 | checkfast | `CIZEN_BUILD_PRIORITY=normal kernel-update.sh --absorb-rebels --check` | Ídem a plena prioridad |
| 3 | build | `kernel-update.sh --absorb-rebels` | Compila e instala |
| 4 | buildfast | `CIZEN_BUILD_PRIORITY=normal kernel-update.sh --absorb-rebels` | Compila a plena prioridad |
| 5 | force | `kernel-update.sh --force` | Recompila forzando (no absorbe rebeldes) |
| 6 | check-update | `kernel-update.sh --check-update` | Consulta la release estable sin modificar |
| 0 | salir | — | Cierra el menú |

## Flag `--absorb-rebels`

Las opciones 1-4 lo añaden por defecto (5=force no). Cuando la validación
detecta símbolos de `OPTS_DISABLE` que Kconfig conserva a `=y/=m` por
dependencias internas y que aún no están en `EXPECTED_REBELS`, los mueve a
`EXPECTED_REBELS` en el archivo de perfil (con backup `.bak-<ts>` y `bash -n`
previo a sustituir), recarga el perfil, reconstruye los arrays efectivos y
revalida. Así el mismo chequeo termina limpio y no se repiten los warnings
entre ejecuciones.

## Uso

```bash
/usr/local/bin/kernel-update/kernel-update-menu.sh          # sin versión remota (consulta hábil)
/usr/local/bin/kernel-update/kernel-update-menu.sh <remote> # con versión remota en el encabezado
```

## Variables de entorno

- `CIZEN_KERNEL_SCRIPT` — ruta de `kernel-update.sh` (por defecto `/usr/local/bin/kernel-update/kernel-update.sh`)
- `CIZEN_KERNEL_MENU_SCRIPT` — ruta del menú
- `CIZEN_CONFIG_DIR` — dir de configs base (por defecto `<dir del script>/profiles`)
- `KERNEL_RELEASES_JSON_URL` — fuente de releases.json (por defecto kernel.org)

## Atajos equivalentes en `~/.bashrc`

Las funciones `kcheck`, `kcheckfast`, `kbuild`, `kbuildfast`, `kforce` del
shell hacen lo mismo que las opciones del menú. `kcheck`/`kcheckfast` y
`kbuild`/`kbuildfast` añaden `--absorb-rebels`; `kforce` no.