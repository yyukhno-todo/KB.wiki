Нативної підтримки мульти-акаунтів у Claude Code поки немає — офіційно CLI підтримує лише один авторизований акаунт на одного OS-користувача, і є відкриті feature requests з проханням додати `claude auth switch` / `claude auth list`, але вони ще не реалізовані.

Ось практичні варіанти — від простого до зручного:

---

## Варіант 1 — Аліаси через `CLAUDE_CONFIG_DIR` (найпростіший)

Claude Code зберігає конфігурацію та сесію в директорії `~/.claude`, але можна вказати іншу через змінну оточення `CLAUDE_CONFIG_DIR` — кожна директорія тримає свою незалежну сесію.

**Налаштування в `~/.bashrc` або `~/.zshrc`:**

```bash
alias claude-personal='CLAUDE_CONFIG_DIR=$HOME/.claude-personal command claude'
alias claude-work='CLAUDE_CONFIG_DIR=$HOME/.claude-work command claude'
```

**Перший запуск** для кожного профілю — виконай авторизацію:

```bash
claude-personal   # → пройде OAuth для особистого акаунту
claude-work       # → пройде OAuth для корпоративного
```

Після цього переключення миттєве, без повторного логіну.

---

## Варіант 2 — `claude-switch` (Rust-утиліта)

Утиліта `claude-switch` дозволяє тримати особистий логін, робочий і API-key профіль поруч і переключатись між ними однією командою без повторної авторизації.

```bash
# Встановлення
curl -fsSL https://github.com/Global-Astro-Labs/claude-switch/releases/latest/download/claude-switch-x86_64-linux -o claude-switch
chmod +x claude-switch
sudo mv claude-switch /usr/local/bin/

# Імпорт поточної сесії як "work"
claude-switch import work

# Додати особистий акаунт
claude-switch add personal   # → запустить OAuth flow

# Переключення
claude-switch use personal
claude-switch use work
```

---

## Варіант 3 — `cswap` (з TUI-меню)

`cswap` — мультиакаунтний switcher з інтерактивним меню (`--tui`), показує поточний акаунт і використання квот (`--list`). Після переключення потрібно перезапустити Claude Code.

---

## Який обрати?

| Варіант         | Плюси                                          | Мінуси                                 |
| --------------- | ---------------------------------------------- | -------------------------------------- |
| Аліаси          | Нуль залежностей, просто                       | Потрібно запускати через окремий аліас |
| `claude-switch` | Нативне переключення всередині однієї `claude` | Зовнішня утиліта                       |
| `cswap`         | TUI + статистика квот                          | Зовнішня утиліта                       |
