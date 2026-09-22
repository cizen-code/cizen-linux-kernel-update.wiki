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
| 7 | buildbore | `kernel-update.sh --absorb-rebels --patch bore` | Compila con el scheduler BORE (baja) |
| 8 | buildborefast | `CIZEN_BUILD_PRIORITY=normal kernel-update.sh --absorb-rebels --patch bore` | Compila BORE a plena prioridad |
| 9 | rollback | `kernel-update-rollback.sh` | Restaura el kernel previo archivado (krollback) |
| 10 | kcfg | `kernel-update.sh --absorb-rebels --menuconfig` | Edita la config validada con menuconfig |
| 11 | selftest | `kernel-update.sh --selftest` | Autoevaluación del motor (sin sudo/red) |
| 12 | changelog | `kernel-update.sh --changelog` | Bumpea versión + borrador en `CHANGELOG.md` |
| 0 | salir | — | Cierra el menú |

> **Modo lite (único, v27.25.4):** toda compilación se adelgaza con `make
> localmodconfig` (módulos cargados + allowlist). No existe build "completo".

## Parches de terceros (`--patch <n>` / `CIZEN_PATCHES`)

El motor tiene un framework declarativo de parches. Cada parche es un descriptor
(`patch_desc_<n>`) con URL por rama `X.Y`, fichero principal + respaldo upstream,
símbolos Kconfig y marcadores de árbol ya parcheado:

- **Descarga siempre en fresco** (`rm -f` del destino en cada intento +
  `--auto-file-renaming=false`), valida por tamaño + cadena mágica + `patch
  --dry-run`.
- Si el forward-port del repo no aplica limpio sobre la release final `X.Y.Z`,
  **degrada automáticamente al parche del autor**.
- Un árbol conservado ya parcheado se detecta por marcadores y **no se
  re-descargan ni re-aplican**.
- Los símbolos del parche se registran como `ENABLE` + rebeldes esperados, sin
  ensuciar la validación ni abortar `--strict`.
- Fallo → warning y build vanilla (un parche nunca rompe la build).

Único plugin actual: **bore** (CachyOS `0001-bore-cachy.patch`, respaldo
`0001-bore.patch` del autor). `--bore` y `CIZEN_ENABLE_BORE=1` siguen
funcionando como sinónimos de `--patch bore`. Repetible:
`kernel-update.sh 7.2.6 --patch bore --patch <otro>` o
`CIZEN_PATCHES="bore,<otro>"`.

La compilación puede cancelarse en cualquier momento con **Ctrl+C** (make limpia
sus `.o` parciales; `timeout --foreground` con `--kill-after=60s` de red de
seguridad). Al cancelar, el motor lo reconoce como acción del usuario
(«La compilación fue cancelada por el usuario; no es un error») y conserva el
tmpfs/árbol para reanudar — no lo muestra como error, aunque el shell reporta
el status 130 de SIGINT.

## Sin release nueva — confirmación de recompilación

Al elegir una opción de compilación (3/4/5/7/8) sin versión explícita y con el
kernel instalado == stable de kernel.org, **el motor pregunta**:

```
¿Quieres continuar con la recompilación del kernel 7.2.6? [S/n]
```

- **S** → fija la versión instalada y continúa la recompilación (aplica el
  perfil pendiente y/o BORE).
- **N** (o sin terminal) → "Recompilación cancelada" y sale sin hacer nada.

Así se puede recompilar la versión instalada aunque no haya release nueva.

## kcfg — edición visual (`--menuconfig`)

Tras la validación + `--absorb-rebels`, abre `make menuconfig` sobre la config
Cizen ya validada (requiere TTY y ncurses; sin ellos se omite suave). Al salir:
re-audita y revalida — un cambio roto **no se deja pasar** — y guarda
`menuconfig-diff-<ts>.txt` con las sugerencias de entrada `OPTS_*`
(nuevos→`OPTS_ENABLE`, retirados→`OPTS_DISABLE`, cambiados→`OPTS_SETVAL`/
`OPTS_SETSTR`). La config editada se promueve a base.

## selftest — autoevaluación (`--selftest`)

Sin sudo/red: `bash -n` del motor, carga del perfil + contradicciones,
herramientas (patch/aria2c/xz/gpg/tar/ccache/clang/ld.lld/pahole) y el harness
`tests/selftest.sh` de la suite. Terminal no interactiva no bloquea.

## changelog — mantenimiento (`--changelog`)

Bumpea banner + `SCRIPT_VERSION` del motor (`X.Y.Z → X.Y.(Z+1)`) y añade al top
de **`CHANGELOG.md`** (raíz del repo) un borrador con el `git diff --stat` del
espejo como referencia. **No hace commit**: el texto lo completa el mantenedor.

- Desde **v27.26.0** el historial ya no vive en la cabecera de `kernel-update.sh`;
  vive en `CHANGELOG.md` y la cabecera queda para la doc breve (OBJETIVOS/USO).
- El `awk` del bump solo toca banner + `SCRIPT_VERSION`; el borrador se escribe
  con `mv` atómico tras `bash -n` del motor (si el borrador no pasa, no se aplica).
- Destino: `CIZEN_CHANGELOG_FILE` (override) · `../CHANGELOG.md` respecto del
  motor (layout de repo) si existe · junto al motor (se crea si falta).

## BTF / clang / repo local

- `--btf` / `CIZEN_BTF=1` — fuerza `CONFIG_DEBUG_INFO` + `DEBUG_INFO_BTF`;
  pide instalar `pahole` si falta (opcional); degrada a sin-BTF si no se puede.
- `--clang` / `CIZEN_CLANG=1` — build LLVM/Clang (`LLVM=1`, `ld.lld`); si falta
  clang o lld → warning y build GCC.
- `--publish-repo` / `CIZEN_PUBLISH_REPO=<dir>` — tras instalar con éxito, copia
  el `.pkg.tar.zst` a un repo local pacman (default `/var/lib/kernel-update/repo`,
  db `cizen-linux`) vía `repo-add`, para las VMs; requiere `pacman-contrib`.
  El resumen final imprime las líneas `[cizen-linux]` / `Server = file://…`.

## Flag `--absorb-rebels`

Las opciones 1-4 y 7/8 lo añaden por defecto (5=force no). Cuando la validación
detecta símbolos de `OPTS_DISABLE` que Kconfig conserva a `=y/=m` por
dependencias internas y que aún no están en `EXPECTED_REBELS`, los mueve a
`EXPECTED_REBELS` en el archivo de perfil (con backup `.bak-<ts>` y `bash -n`
previo a sustituir), recarga el perfil, reconstruye los arrays efectivos y
revalida. Así el mismo chequeo termina limpio y no se repiten los warnings
entre ejecuciones.

## Uso

```bash
/usr/local/bin/kernel-update/kernel-update-menu.sh          # sin versión remota (auto-consulta)
/usr/local/bin/kernel-update/kernel-update-menu.sh <remote> # con versión remota en el encabezado
Kupdate                                                      # acceso directo por PATH (consulta la stable de kernel.org)
```

Sin argumento y en terminal interactiva, el menú consulta `latest_stable` de
kernel.org (máx. 6 s, `curl` con fallback a `wget`) y muestra la stable en la
cabecera; sin conexión muestra «desconocida» y remite a la opción 6
(`--check-update`). El notificador le pasa la versión como `[remote]`.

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
último (desde v27.24.3 solo se guarda el kernel **previo**: poda a una única
copia, la de mayor versión que no sea la en ejecución; si vuelve a archivar una
release ya archivada también poda por si quedaran copias antiguas). Para
restaurarlo:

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
--dry-run` imprime sin notificar. La firma de build (`write_verify_signature`)
graba `version/bore/pkgrel/profile_sha/patches/btf/clang/ts` para que el
verificador compruebe también parches, BORE y BTF del kernel arrancado.

## Variables de entorno

- `CIZEN_KERNEL_SCRIPT` — ruta de `kernel-update.sh` (por defecto `/usr/local/bin/kernel-update/kernel-update.sh`)
- `CIZEN_KERNEL_MENU_SCRIPT` — ruta del menú
- `CIZEN_CONFIG_DIR` — dir de configs base (por defecto `<dir del script>/profiles`)
- `KERNEL_RELEASES_JSON_URL` — fuente de releases.json (por defecto kernel.org)
- `CIZEN_CHANGELOG_FILE` — ruta del `CHANGELOG.md` destino de `--changelog` (override)
- `CIZEN_KERNEL_TRACK` — `stable` (default) o `longterm` (LTS): rama de kernel.org que se sigue
- `CIZEN_SNAPSHOT` — `1` (default): snapshot btrfs readonly de `/` antes de instalar; `0` lo desactiva
- `CIZEN_ROLLBACK_DIR` — dir de archives de rollback (por defecto `/var/lib/kernel-update/rollback`)
- `CIZEN_VERIFY_STATE_DIR` — estado del verificador (por defecto `~/.local/state/kernel-update`)
- `CIZEN_PATCHES` — parches de terceros separados por coma (p. ej. `"bore"`); `--patch` lo repite
- `CIZEN_BTF` / `CIZEN_CLANG` — `1` para build con BTF (pahole) o LLVM/Clang
- `CIZEN_PUBLISH_REPO` — dir del repo local pacman (por defecto `/var/lib/kernel-update/repo`)
- `CIZEN_BUILD_PRIORITY` — `normal` compila a plena prioridad (sin nice/ionice)
- `CIZEN_NO_AUTOINSTALL` — `1` para no ofrecer autoinstalar dependencias

## Atajos equivalentes en `~/.bashrc`

Las funciones `kcheck`, `kcheckfast`, `kbuild`, `kbuildfast`, `kforce`,
`kbuildbore`, `kbuildborefast`, `kcfg`, `kselftest`, `kchangelog`,
`krollback`, `kverify` del shell hacen lo mismo que las opciones del menú
(9→rollback, 10→kcfg, 11→selftest, 12→changelog). `kcheck`/`kcheckfast`,
`kbuild`/`kbuildfast` y `kbuildbore`/`kbuildborefast` añaden `--absorb-rebels`;
`kforce` no. `kcfg` añade `--menuconfig`; `kselftest`/`kchangelog` no alteran el
flujo de build. Hay wrappers equivalentes en `~/.local/bin/{kcfg,kselftest,
kchangelog,krollback}`.