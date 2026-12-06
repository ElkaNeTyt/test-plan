# Подключение моделей NVIDIA к OpenCode

Гайд для OpenCode V2. NVIDIA раздаёт модели через **NVIDIA API Catalog / NIM** по OpenAI-совместимому API:

- Базовый URL: `https://integrate.api.nvidia.com/v1`
- Провайдер в каталоге OpenCode: `nvidia`
- Переменная окружения с ключом: `NVIDIA_API_KEY`
- Ключи начинаются с `nvapi-`

В каталоге models.dev NVIDIA уже присутствует, поэтому вручную прописывать `baseURL` и пакет не нужно — достаточно подключить аккаунт и выбрать модель.

---

## TL;DR

```text
/connect        → выбрать NVIDIA → вставить ключ nvapi-...
/models         → выбрать модель, например nvidia/nvidia/nemotron-3-ultra-550b-a55b
```

Или из терминала:

```powershell
opencode auth login nvidia --method key
opencode models
```

---

## 1. Получите API-ключ

1. Откройте <https://build.nvidia.com> и войдите в аккаунт NVIDIA.
2. Выберите любую модель → **Get API Key** (или раздел с ключами в профиле).
3. Скопируйте ключ вида `nvapi-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`.

Доступ через API Catalog бесплатный для разработки и тестирования, но действуют лимиты запросов. Для продакшена используйте платный NVIDIA NIM / NGC.

---

## 2. Подключение (рекомендуемый способ)

### Через TUI

```text
/connect
```

Выберите **Nvidia**, затем способ «API key» и вставьте ключ. После этого:

```text
/models
```

В списке появятся модели провайдера `nvidia`. Выбор в `/models` действует только на текущую сессию и не меняет конфиг.

### Через CLI

```powershell
opencode auth login nvidia --method key
```

Команда интерактивно попросит ключ и сохранит его в базе OpenCode (SQLite). Проверка:

```powershell
opencode auth list
opencode models
```

### Через переменную окружения

Ключ можно не сохранять в базе, а передать серверу через `NVIDIA_API_KEY`.

Только для текущего окна PowerShell:

```powershell
$env:NVIDIA_API_KEY = "nvapi-..."
opencode
```

Для фонового сервера OpenCode (сохраняется между запусками, сервис будет перезапущен):

```powershell
opencode service set env NVIDIA_API_KEY nvapi-...
opencode auth list
```

Убрать ключ:

```powershell
opencode service unset env NVIDIA_API_KEY
```

> Если ключ сохранён и через `/connect`, и в переменной окружения, приоритет у сохранённого аккаунта.

---

## 3. Модель по умолчанию

Пропишите модель в конфиге, чтобы она открывалась по умолчанию.

Глобальный конфиг на Windows:

```text
C:\Users\<пользователь>\.config\opencode\opencode.jsonc
```

Проектный конфиг — `opencode.jsonc` или `.opencode/opencode.jsonc` в корне проекта.

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "model": "nvidia/nvidia/nemotron-3-ultra-550b-a55b",
}
```

Обратите внимание на **двойной `nvidia/`**: первый сегмент — ID провайдера, дальше идёт полный ID модели из каталога NVIDIA (`nvidia/nemotron-3-ultra-550b-a55b`). Для чужих моделей в каталоге NVIDIA префикс другой, например `nvidia/moonshotai/kimi-k3.1-pro`.

Изменения конфига подхватываются на лету. Если что-то не обновилось — `/reload`.

---

## 4. Доступные модели

Примеры chat-моделей из текущего каталога (список меняется — сверяйтесь с `/models` и build.nvidia.com):

| Ссылка в OpenCode | Контекст | Вывод | Инструменты |
| --- | --- | --- | --- |
| `nvidia/nvidia/nemotron-3-ultra-550b-a55b` | 1 000 000 | 65 536 | да |
| `nvidia/nvidia/nemotron-3.5-super-vl-120b-a12b` | 1 048 576 | 8 192 | да |
| `nvidia/nvidia/nemotron-3.5-lightning-30b-a3b` | 262 144 | 262 144 | да |
| `nvidia/nvidia/nemotron-3.5-bolt-e4b` | 65 536 | 65 536 | да |
| `nvidia/moonshotai/kimi-k3.1-pro` | 1 048 576 | 65 536 | да |
| `nvidia/z-ai/glm-5.3-flash` | 1 000 000 | 131 072 | да |
| `nvidia/minimaxai/minimax-m3.1-flash` | 262 144 | 262 144 | да |
| `nvidia/mistralai/mistral-large-4-1t-a52b` | 262 144 | 262 144 | да |
| `nvidia/poolside/laguna-xs-2.1` | 262 144 | 16 384 | да |
| `nvidia/stepfun-ai/step-5-preview` | 1 048 576 | 1 048 576 | да |
| `nvidia/thinkingmachines/inkling-2-small` | 1 048 576 | 131 072 | да |

Для работы агента (правка файлов, вызов инструментов) берите модели с поддержкой tools. Модели без function calling годятся только для чата.

В каталоге также есть генерация изображений (FLUX) и транскрипция (Whisper), но в сессиях OpenCode используются только chat-модели.

Запуск с конкретной моделью без смены конфига:

```powershell
opencode run --model nvidia/nvidia/nemotron-3.5-lightning-30b-a3b "Объясни этот репозиторий"
```

---

## 5. Тонкая настройка моделей

Провайдер `nvidia` уже известен OpenCode: пакет, `baseURL` и ключ берутся из каталога. В конфиге можно добавлять/переопределять модели.

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "model": "nvidia/nemotron-coder",
  "providers": {
    "nvidia": {
      "models": {
        "nemotron-coder": {
          "modelID": "nvidia/nemotron-3.5-lightning-30b-a3b",
          "name": "Nemotron Lightning (coding)",
          "limit": {
            "context": 262144,
            "output": 65536,
          },
          "capabilities": {
            "tools": true,
            "input": ["text"],
            "output": ["text"],
          },
        },
      },
    },
  },
}
```

- Ключ в `models` — это ID, который вы потом выбираете (`nvidia/nemotron-coder`).
- `modelID` — реальное имя модели, которое уходит в NVIDIA.
- `limit` и `capabilities` стоит указывать, только если хотите переопределить данные каталога.

Дополнительные заголовки или поля тела запроса:

```jsonc
{
  "providers": {
    "nvidia": {
      "headers": {
        "X-Request-Source": "opencode",
      },
      "body": {
        "top_p": 0.95,
      },
    },
  },
}
```

Если endpoint возвращает reasoning в поле `reasoning_content` и модель «молчит», задайте:

```jsonc
{
  "providers": {
    "nvidia": {
      "models": {
        "my-reasoner": {
          "modelID": "nvidia/nemotron-3-ultra-550b-a55b",
          "compatibility": {
            "reasoningField": "reasoning_content",
          },
        },
      },
    },
  },
}
```

---

## 6. Свой/self-hosted NVIDIA NIM

Если вы поднимаете NIM локально или в своём кластере, добавьте отдельного провайдера с OpenAI-совместимым пакетом.

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "model": "nim/nemotron",
  "providers": {
    "nim": {
      "name": "NVIDIA NIM (self-hosted)",
      "env": ["NVIDIA_API_KEY"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "http://localhost:8000/v1",
      },
      "models": {
        "nemotron": {
          "modelID": "nvidia/llama-3.3-nemotron-super-49b-v1",
          "name": "Nemotron Super 49B",
          "capabilities": {
            "tools": true,
            "input": ["text"],
            "output": ["text"],
          },
          "limit": {
            "context": 131072,
            "output": 16384,
          },
        },
      },
    },
  },
}
```

- `baseURL` обязательно с `/v1`.
- `modelID` — имя модели, которое отдаёт ваш NIM (см. `GET http://localhost:8000/v1/models`).
- Если сервер без авторизации, уберите `env` и не задавайте `NVIDIA_API_KEY`.
- Для удалённого NIM замените `baseURL` на `https://<host>/v1`.

Переопределить endpoint для встроенного провайдера (например, через прокси) можно так:

```jsonc
{
  "providers": {
    "nvidia": {
      "settings": {
        "baseURL": "https://my-proxy.example.com/v1",
      },
    },
  },
}
```

---

## 7. Проверка и диагностика

```powershell
opencode auth list          # какие провайдеры подключены
opencode models             # все доступные модели
opencode debug config       # какие конфиги реально загружены
opencode service status     # состояние фонового сервера
```

Быстрый тест без TUI:

```powershell
opencode run --model nvidia/nvidia/nemotron-3.5-lightning-30b-a3b "Скажи OK"
```

### Таск
- Попробуйте создать лендинг с 3D-анимацией любого предмета, это может быть прокрутка или разбор видеокарты, можете выбрать любой предмет. После найдите в коде откуда взят эта 3D модель

### Частые проблемы

| Симптом | Причина и решение |
| --- | --- |
| `Model unavailable: nvidia/...` | Опечатка в ID модели или провайдер не активен. Сверьте ID в `opencode models`, помните про двойной `nvidia/`. |
| `401 Unauthorized` | Неверный или отозванный ключ. Переподключите: `opencode auth login nvidia --method key`. |
| `404 Not Found` | Модель недоступна вашему аккаунту или ID устарел. Проверьте build.nvidia.com. |
| `429 Too Many Requests` | Лимиты бесплатного API Catalog. Подождите, уменьшите параллельность или перейдите на платный NIM. |
| Агент не вызывает инструменты | Модель без function calling. Выберите модель с `tools: true`. |
| Пустые/обрезанные ответы reasoning-модели | Задайте `compatibility.reasoningField` (см. раздел 5) или смените модель. |
| Модель есть в `/models`, но запрос падает | Проверьте `opencode debug config` — возможно, проектный конфиг переопределяет провайдера. |
| После правки конфига ничего не изменилось | Выполните `/reload` или `opencode reload`. |

---

## Ссылки

- Провайдеры OpenCode: <https://opencode.ai/docs/providers>
- Модели и переопределения: <https://opencode.ai/docs/models>
- CLI-аутентификация: <https://opencode.ai/docs/cli/providers>
- NVIDIA API Catalog: <https://build.nvidia.com>
- Документация NVIDIA NIM: <https://docs.api.nvidia.com/nim/>
- Каталог моделей models.dev: <https://models.dev>
