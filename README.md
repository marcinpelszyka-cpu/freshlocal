# Freshlocal Automation

## Infrastructure update (2026-04-27)

Primary production VPS for this project is now:

- `91.98.200.160`

Previous server:

- `188.245.146.148` (deprecated/test)

## Architecture

```text
Ty → Telegram
     ↓
Hermes Agent
     ↓
Codex
     ↓
GitHub repo: freshlocal-automation
     ↓
VPS: 91.98.200.160
     ↓
API / baza / automatyzacje / media / hurt / dotacje
```

## Hermes Telegram command

```text
Hermes, aktualizacja infrastruktury Freshlocal Automation.

Nowy serwer produkcyjny projektu:
91.98.200.160

Stary serwer 188.245.146.148 traktuj jako poprzedni/testowy.

Zaktualizuj kontekst projektu:
- deployment target: 91.98.200.160
- projekt: Freshlocal Automation
- stack: Hermes + Codex + Telegram + Docker + Postgres + Redis + n8n
- priorytet: katalog produktów, leady, hurt jajek i miodów, zatwierdzanie w Telegramie.

Najpierw sprawdź dostępność nowego serwera i przygotuj raport, nic nie instaluj bez potwierdzenia.
```

## Safe first server check

```bash
ssh root@91.98.200.160
hostname
lsb_release -a || cat /etc/os-release
free -h
df -h
```

## Codex task command via Hermes

```text
Hermes, zleć Codexowi aktualizację repo freshlocal-automation.

Zadanie:
- podmień deployment IP na 91.98.200.160;
- oznacz 188.245.146.148 jako deprecated/test;
- zaktualizuj AGENTS.md, README.md i przykładowe komendy deploy;
- sprawdź, czy nie ma starego IP w plikach;
- przygotuj podsumowanie zmian.
```
