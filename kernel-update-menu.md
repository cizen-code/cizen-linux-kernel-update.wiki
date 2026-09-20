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
| 7 | build-bore | `kernel-update.sh --absorb-rebels --bore` | Compila con el scheduler BORE |
| 8 | boresfast | `CIZEN_BUILD_PRIORITY=normal kernel-update.sh --absorb-rebels --bore` | Compila BORE a plena prioridad |
| 9 | rollback | `kernel-update-rollback.sh` | Restaura el kernel previo archivado (krollback) |
| 0 | salir | — | Cierra el menú |

## BORE scheduler (`--bore`)

Las opciones 7 y 8 aplican el parche BORE (Burst-Oriented Response Enhancer)
sobre el scheduler EEVDF vanilla, priorizando tareas menos "bursty" (compositor,
terminal, juegos) para mejorar la responsividad interactiva. El parche se busca
por rama `X.Y` del objetivo en el repo CachyOS; si el forward-port de CachyOS no
aplica limpio sobre la release final `X.Y.Z`, el motor degrada automáticamente al
parche del autor (`0001-bore.patch`). `kernel-update.sh --bore` también se puede
pasar a mano a cualquier check/build. La compilación puede cancelarse en cualquier
momento con **Ctrl+C** (make limpia sus `.o` parciales).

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
Kupdate                                                      # acceso directo por PATH (consulta la stable de kernel.org)
```

`Kupdate` está en `~/.local/bin` (ya en `PATH`): consulta `releases.json` de
kernel.org y pasa la `latest_stable` como `[remote]` del menú. Si kernel.org no
responde, abre el menú igualmente sin remota. Es la alternativa manual a los
alias y a la notificación, sin depender de `~/.bashrc`. (Renombrado de `kmenu` a
`Kupdate` el 2026-09-20; existe también el symlink `kupdate`.)

## Rollback dual-kernel (opción 9 / `krollback`)

Antes de instalar, `kernel-update.sh` archiva con sudo el kernel **en ejecución**
(módulos `usr/lib/modules/<rel>`, `boot/vmlinuz-linux-cizen-v3` y la UKI
`boot/EFI/Linux/arch-linux-cizen-v3.efi`) como `tar --xz` en
`/var/lib/kernel-update/rollback/` (override `CIZEN_ROLLBACK_DIR`); conserva el
último. Para restaurarlo:

```bash
krollback --list     # lista archives (necesita sudo para leer el dir root)
krollback -y         # restaura el último (o interactivo; sin TTY y sin -y aborta)
sudo reboot          # tras restaurar
```

Avisos: el archive restaura los archivos de boot pero `pacman -Q` seguirá viendo
el paquete nuevo; si cambiaste `/etc/kernel/cmdline`, la UKI debe regenerarse con
`sudo cizen-uki-sync`.

## Verificación post-boot

`kernel-update-verify.sh` corre tras cada arranque (unit de usuario
`kernel-update-verify.service`, `WantedBy=graphical-session.target`) y comprueba:
(a) que el kernel en ejecución cumple el perfil (`OPTS_ENABLE`=y,
`CRITICAL_OPTS`, `OPTS_SETVAL`/`OPTS_SETSTR` exactos, estado BORE vs firma en
`~/.local/state/kernel-update/last-build`); (b) el tiempo de boot
(`systemd-analyze` vs el previo, umbrales `CIZEN_VERIFY_BOOT_FACTOR`=1.35 y
`CIZEN_VERIFY_BOOT_MIN_DELTA`=3 s); (c) patrones de regresión del journal
(oops/panic/Call Trace/GPU hang/hung_task/OOM/WARNING). Solo notifica
discrepancias o el primer arranque de un kernel nuevo. Manual: `kverify
--dry-run` imprime sin notificar.

## Variables de entorno

- `CIZEN_KERNEL_SCRIPT` — ruta de `kernel-update.sh` (por defecto `/usr/local/bin/kernel-update/kernel-update.sh`)
- `CIZEN_KERNEL_MENU_SCRIPT` — ruta del menú
- `CIZEN_CONFIG_DIR` — dir de configs base (por defecto `<dir del script>/profiles`)
- `KERNEL_RELEASES_JSON_URL` — fuente de releases.json (por defecto kernel.org)
- `CIZEN_KERNEL_TRACK` — `stable` (default) o `longterm` (LTS): rama de kernel.org que se sigue
- `CIZEN_SNAPSHOT` — `1` (default): snapshot btrfs readonly de `/` antes de instalar; `0` lo desactiva
- `CIZEN_ROLLBACK_DIR` — dir de archives de rollback (por defecto `/var/lib/kernel-update/rollback`)
- `CIZEN_VERIFY_STATE_DIR` — estado del verificador (por defecto `~/.local/state/kernel-update`)

## Atajos equivalentes en `~/.bashrc`

Las funciones `kcheck`, `kcheckfast`, `kbuild`, `kbuildfast`, `kforce`,
`kbuildbore`, `kbuildborefast`, `krollback`, `kverify` del shell hacen lo mismo
que las opciones del menú (krollback→opción 9). `kcheck`/`kcheckfast`,
`kbuild`/`kbuildfast` y `kbuildbore`/`kbuildborefast` añaden `--absorb-rebels`;
`kforce` no. Los alias `kbuildbore` y `kbuildborefast` corresponden a las
opciones 7 y 8 (BORE).