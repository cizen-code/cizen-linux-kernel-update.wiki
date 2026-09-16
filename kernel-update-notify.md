# kernel-update-notify — notificador de releases

Vigila la línea `latest_stable` de `https://www.kernel.org/releases.json`
(la misma fuente que `kernel-update.sh` usa por defecto) y compara contra el
kernel instalado.

## Lógica

1. Consulta `latest_stable` (línea X.Y.Z) de kernel.org.
2. Compara con la versión Cizen instalada (`pacman -Q linux-cizen-v3`,
   fallback a `~/linux-*-cizen-v3.config`).
3. Si kernel.org publica una release posterior → notifica una **única vez
   por release** (estado persistente en `~/.local/state/kernel-update/`).
4. Si el kernel local supera lo notificado → limpia la marca para no perder
   notificaciones futuras.

## Uso

```bash
./kernel-update-notify.sh            # ejecución normal (timer/oneshot)
./kernel-update-notify.sh --dry-run  # imprime la decisión sin notificar
systemctl --user enable --now kernel-update-notify.timer  # cada 6 h
```

## Variables de entorno

- `KERNEL_RELEASES_JSON_URL` — fuente de releases.json
- `CIZEN_KERNEL_LOCAL_VERSION` — fuerza la versión local (tests)
- `CIZEN_NOTIFY_BIN` — binario de notificación (por defecto `notify-send`)
- `CIZEN_KERNEL_SCRIPT` / `CIZEN_KERNEL_MENU_SCRIPT` — rutas de los scripts

## Acción de la notificación

Al hacer clic en **Validar y compilar** abre una terminal con el
[kernel-update-menu](kernel-update-menu) para elegir el modo.