# NAS-Checkout-Recovery `/volume1/development/cockpit` — Runbook 2026-10-01

Status: ENTWURF, nichts ausgeführt. Zu fahren von jemandem mit echtem NAS-/Docker-Zugriff
(Igor per SSH oder CC_SYSTEM_NAS). Quelle der Referenzwerte: GitHub `IgorRudy/cockpit`.

## Befund (belegt)
- NAS-Checkout HEAD = `75db0bf6` (30.09. 13:10). Remote `consolidate/cockpit-master-2026-06-15`
  = `9fbac463`. Abstand: 30 Commits, davon 27 neue Dateien, 5 geänderte (siehe unten).
- Sync-Mechanismus laut `CONTINUATION_2026-09-27_CC_SYSTEM_session236.md`: manuell, kein Cronjob.
  Nach 13:10 wurde nicht mehr synchronisiert.
- Auf der NAS (laut Migrations-Session): 1 uncommitteter Change in
  `devoverview_mcp.py`, dazu `OPUS_INPUT_2026-09-30_CHATTY_ORCHESTRATOR.md` direkt im Working Tree.

## Was `reset --hard` anfasst (5 geänderte Dateien, 75db0bf6 → 9fbac463)
1. `governance/Command_Center/AI_Agent_Workspace/gateway/servers/devoverview_mcp.py` (+6, Commit e330ad4)
2. `infra/nas/gateway/docker-compose.gateway.nas.yml` (+8, Commit be300bb, RW-Overlay Handoff)
3. `governance/_agent/handoff/ABNAHMEGATE_2026-09-30_CC_SYSTEM_pass1_mac_scheduler_547.md`
4. `infra/nas/multiscreener/dedup_restore_duplicates.py`
5. `infra/nas/multiscreener/test_dedup_replay.py`
Dazu kommen neue Dateien. Eine neue Datei überschreibt eine gleichnamige ungetrackte Datei auf
der NAS ohne Rückfrage.

## Referenzwerte (Git-Blob-SHA, per `git hash-object <datei>` auf der NAS vergleichbar)
| Datei | Soll nach Sync (9fbac463) | Alt (75db0bf6) |
|---|---|---|
| `devoverview_mcp.py` | `6dabf4dc73d058bb38c7f29c029332f8d75bd065` | `b8ff3fa9b19c6eb82792e658f06283560114dc49` |
| `OPUS_INPUT_2026-09-30_CHATTY_ORCHESTRATOR.md` | `3833096cfbbcf88dc7a7aa2e563f3f9234b0fadc` (sha256 `264fe133…972d36`, 146 Zeilen) | — (neu) |

## Ablauf

### Phase 0 — nur lesen, nichts ändern
```
ssh CC_Synology_Admin@192.168.2.42
D=/var/packages/ContainerManager/target/usr/bin/docker
cd /volume1/development/cockpit
# Hinweis: auf dem Host gibt es laut EOD kein git. Dann dieselben Befehle im Container (claude-code-nas)
# ausführen, mit --user 1027:100 und -c safe.directory=/r, wie im Sync-Befehl unten.
git rev-parse HEAD ; git branch --show-current ; git status --porcelain=v1
```
STOP, falls `git status` etwas anderes als die zwei erwarteten Einträge zeigt
(`M devoverview_mcp.py`, `?? …OPUS_INPUT_2026-09-30_CHATTY_ORCHESTRATOR.md`). Alt-Untracked
`DocVault/.obsidian/` und `infra/nas/coder/` sind bekannt und bleiben unberührt.

### Phase 1 — Inhalte vergleichen
```
git hash-object governance/Command_Center/AI_Agent_Workspace/gateway/servers/devoverview_mcp.py
#   erwartet 6dabf4dc73d058bb38c7f29c029332f8d75bd065  → identisch mit GitHub, verlustfrei überschreibbar
git hash-object governance/_agent/handoff/OPUS_INPUT_2026-09-30_CHATTY_ORCHESTRATOR.md
#   erwartet 3833096cfbbcf88dc7a7aa2e563f3f9234b0fadc
```
STOP bei jeder Abweichung: Datei nach `/volume1/development/_recovery_2026-10-01/` kopieren und
Diff an Igor melden, erst dann weiter. Nichts löschen.

### Phase 2 — Sicherung (vor jedem Schreibvorgang)
```
mkdir -p /volume1/development/_recovery_2026-10-01
git bundle create /volume1/development/_recovery_2026-10-01/cockpit_75db0bf6.bundle HEAD
git diff > /volume1/development/_recovery_2026-10-01/uncommitted.diff
git status --porcelain=v1 > /volume1/development/_recovery_2026-10-01/status_before.txt
cp -a <die beiden Dateien aus Phase 1> /volume1/development/_recovery_2026-10-01/
```

### Phase 3 — Sync (erst nach Igors Go)
Befehl aus S236, unverändert:
```
$D run --rm --user 1027:100 -v /volume1/development/cockpit:/r -v /volume1/docker/runtime/secrets/git:/keys:ro \
  --entrypoint sh claude-code-nas:latest -c \
  "git -c safe.directory=/r -C /r fetch origin -q && git -c safe.directory=/r -C /r reset --hard origin/consolidate/cockpit-master-2026-06-15 -q"
```
Danach: `git rev-parse HEAD` muss `9fbac463052dc1f2bfb01621598cfcb2f63a9fac` liefern.

### Phase 4 — Laufende Container gegen den Checkout abgleichen
- `$D ps --format '{{.Names}} {{.Image}} {{.CreatedAt}}'`, Image-ID von `devoverview-mcp`.
- `$D inspect devoverview-mcp` → Mounts: `/devroot` muss `ro` sein; **nur**
  `/devroot/cockpit/governance/_agent/handoff` darf RW sein (so steht es in be300bb).
- Der DevOverview-Server lädt Code aus dem Image (`/app`), nicht aus dem Mount (EOD #615).
  Prüfen, dass das Image aus dem Stand mit Commit e330ad4 gebaut wurde (z.B. `grep CHATGPT_DEVOVERVIEW_READ`
  im Image). Nicht neu bauen, solange der Checkout nicht auf 9fbac463 ist.
- Laufende Compose-Datei gegen `infra/nas/gateway/docker-compose.gateway.nas.yml` @ 9fbac463 diffen.
  (Auffällig: die alte NAS-Datei kennt den be300bb-Mount nicht, der Container hat ihn laut EOD aber.
  Die Quelle der laufenden Config ist deshalb zu klären, bevor jemand neu deployt.)

### Phase 5 — Consumer-E2E (aus CHATTY, nicht lokal)
1. CHATTY → PMDB bootstrap
2. CHATTY → DevOverview read (z.B. `OPUS_AUDIT_2026-09-30_GESAMTAUDIT.md`, ~846/847 Zeilen)
3. CHATTY → DevOverview write nur nach `governance/_agent/handoff/` (Testdatei, danach zurücklesen)
4. Negativtest: Schreiben außerhalb des Handoff-Pfads muss scheitern.

### Phase 6 — Danach
- PM-DB: Session 239 ist laut Continuation noch offen. Erst nach grünem E2E über den regulären Weg
  schließen und die neue Session starten. Der retrospektive EOD-Nachtrag zum 30.09. ist dabei
  Pflicht (Ursache: Org-Context-Fehler und veralteter Checkout).
- Dauerhaft: Sync-Wächter (meldet, wenn NAS-HEAD ≠ origin/consolidate) in den Regelvorschlag
  Branch-Lebenszyklus aufnehmen.

## Offen / nicht verifiziert
- Ob die NAS-Dateien wirklich den erwarteten Hash haben (Phase 1).
- Wie der Container den RW-Mount bekam, obwohl die Compose-Datei im NAS-Checkout ihn nicht enthält.
- Ob der Org-Context-Fehler wiederkommt (aktuell nicht reproduzierbar, CHATTY-Test grün).
