# strict-scope

[Русская версия](#русская-версия) · [English version](#english-version)

## Русская версия

**strict-scope** — навык для Codex, который помогает агенту соблюдать границы твоего запроса. Если ты пишешь «найди ошибку и объясни причину», агент разбирает код и отвечает в чате. Если затем попросишь «исправь», он может внести и проверить правку. Когда для результата нужно выйти за согласованные границы, агент объясняет причину и ждёт твоего решения.

В корне репозитория два файла: этот README и [SKILL.md](./SKILL.md) с правилами навыка.

### Установка через чат с Codex

Открой локальный чат Codex на компьютере, где хочешь использовать навык. Открой в нём скачанный репозиторий или прикрепи [SKILL.md](./SKILL.md). Затем отправь сообщение ниже. Оно поручает агенту установить навык для всех проектов и подключить его через личный файл глобальных инструкций.

```text
Установи strict-scope для моего пользователя и включи его по умолчанию в новых чатах Codex.

1. Возьми прикреплённый SKILL.md или файл SKILL.md из корня открытого репозитория.
   Создай каталог ~/.agents/skills/strict-scope/ и скопируй туда файл как SKILL.md.
   Если там уже есть версия с другим содержимым, спроси меня перед заменой.
2. Найди глобальный AGENTS.md в каталоге CODEX_HOME (по умолчанию ~/.codex).
   Если там действует непустой AGENTS.override.md, используй его.
   Сохрани существующие инструкции и добавь следующее правило один раз:
   «В каждом новом чате Codex прочитай ~/.agents/skills/strict-scope/SKILL.md
   и применяй правила этого навыка ко всем задачам».
3. Проверь установленный файл и запись в глобальных инструкциях.
   Покажи полные пути к обоим файлам.
```

### Ручная установка и проверка

1. Скопируй корневой [SKILL.md](./SKILL.md) в `~/.agents/skills/strict-scope/SKILL.md`, при необходимости создав папки. Символ `~` обозначает домашний каталог пользователя.
2. Добавь правило из пункта 2 сообщения выше в `~/.codex/AGENTS.md`. Если задан `CODEX_HOME`, используй этот каталог. Если в нём действует непустой `AGENTS.override.md`, добавь правило туда.
3. После установки любым способом открой новый чат Codex в другом проекте и спроси: «Какой навык задаёт границы моих запросов? Покажи путь к файлу, из которого ты прочитал правила». Ожидаемый путь заканчивается на `.agents/skills/strict-scope/SKILL.md`.

Глобальное правило применяется по умолчанию. Инструкции конкретного проекта могут его уточнить или переопределить. [Инструкции AGENTS.md](https://developers.openai.com/codex/guides/agents-md/) · [Навыки Codex](https://developers.openai.com/codex/skills/)

## English version

**strict-scope** is a Codex skill that keeps the agent within the scope of your request. If you ask it to “find the bug and explain the cause,” it inspects the code and replies in chat. If you then ask it to “fix it,” it can make and verify the change. When the task requires going beyond what you authorized, the agent explains why and waits for your decision.

The repository contains two files at its root: this README and [SKILL.md](./SKILL.md), which contains the skill instructions.

### Install through a Codex chat

Start a local Codex chat on the computer where you want to use the skill. Open the downloaded repository in Codex or attach [SKILL.md](./SKILL.md) to the chat. Then send the message below. It asks the agent to install the skill for all your projects and enable it through your global instructions file.

```text
Install strict-scope for my user account and enable it by default in new Codex chats.

1. Use the attached SKILL.md or the SKILL.md at the root of the open repository.
   Create ~/.agents/skills/strict-scope/ and copy the file there as SKILL.md.
   If a version with different contents already exists there, ask me before replacing it.
2. Find my global AGENTS.md in CODEX_HOME (default: ~/.codex).
   If a non-empty AGENTS.override.md is active there, use that file.
   Preserve existing instructions and add the following rule once:
   “In each new Codex chat, read ~/.agents/skills/strict-scope/SKILL.md
   and apply the skill's instructions to every task.”
3. Verify the installed file and the entry in my global instructions.
   Show me the full paths to both files.
```

### Manual installation and verification

1. Copy the root [SKILL.md](./SKILL.md) to `~/.agents/skills/strict-scope/SKILL.md`, creating the directories as needed. The `~` stands for your home directory.
2. Add the rule from step 2 of the message above to `~/.codex/AGENTS.md`. If you have set `CODEX_HOME`, use that directory. If a non-empty `AGENTS.override.md` is active there, add the rule to that file.
3. After either installation method, open a new Codex chat in another project and ask: “Which skill defines the scope of my requests? Show me the path to the file you read.” The expected path ends in `.agents/skills/strict-scope/SKILL.md`.

The global rule applies by default. Project instructions can refine or override it. [AGENTS.md instructions](https://developers.openai.com/codex/guides/agents-md/) · [Codex skills](https://developers.openai.com/codex/skills/)
