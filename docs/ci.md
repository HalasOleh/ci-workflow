# CI

CI (GitHub Actions) автоматично перевіряє код при кожному pull request.
Поки перевірки червоні, PR не можна злити в `main`.

Налаштування: `.github/workflows/test.yml` (workflow `CI Workflow`).

## Що перевіряється

| Job | Кроки |
|---|---|
| `backend` | встановлює залежності з `requirements.txt` → лінтер `ruff` → тести `pytest` |
| `frontend` | встановлює залежності (`npm ci`) → збирає фронтенд (`npm run build`) |

Jobs виконуються паралельно й незалежно: якщо впав один, інший усе одно покаже свій результат.

## Коли запускається

- для кожного pull request (і після кожного нового push у його гілку);
- після кожного push у `main` (зазвичай після merge).

## Де дивитися результат

- **У PR** — блок перевірок унизу сторінки: `CI Workflow / backend` і `CI Workflow / frontend`.
  Позначка `Required` означає, що без зеленої перевірки merge заблоковано.
- **Усі запуски** — вкладка **Actions** у репозиторії.

## Як знайти помилку

1. У PR натисніть на червону перевірку (наприклад, `CI Workflow / backend`).
2. Відкриється лог job. Крок, що впав, позначено червоним хрестиком, і він уже розгорнутий.
3. Кроки після нього пропущені (перекреслене коло), їх можна не дивитися.
4. Сама помилка — у кінці логу кроку. Рядок `Error: Process completed with exit code N` лише підсумовує її.

## Як читати помилки

### pytest (крок «Запустити тести»)

Читайте знизу вгору:

```
FAILED test_math.py::test_add - assert 5 == 6   ← файл і назва тесту
test_math.py:5: AssertionError                  ← рядок у файлі
E       assert 5 == 6                           ← що отримали і що очікували
```

- `exit code 1` — тести запустились, але якийсь не пройшов.
- `exit code 5` — тестів не знайдено (`collected 0 items`).

### ruff (крок «Запустити лінер»)

```
F401 `os` imported but unused     ← код правила і опис
 --> test_math.py:1:8             ← файл:рядок:символ
help: Remove unused import        ← як виправити
```

Опис будь-якого правила: `ruff rule F401`.

### npm (job `frontend`)

Шукайте рядки з `ERR!` або текст помилки над рядком `Error: Process completed`.

## Як перевірити локально перед push

```bash
pip install -r requirements.txt
ruff check .          # лінтер
ruff check . --fix    # виправити те, що ruff уміє виправити сам
pytest                # тести

npm ci --prefix frontend
npm run build --prefix frontend
```

Якщо локально все зелене, а в CI ні — причина зазвичай у різниці середовищ (CI працює на Linux).

## Як перезапустити

На сторінці запуску: **Re-run jobs → Re-run failed jobs**.
Це допомагає лише при випадкових збоях (мережа, тимчасова недоступність сервісу). Якщо падає код, перезапуск нічого не змінить.

## Часті проблеми

| Що в лозі | Причина | Що зробити |
|---|---|---|
| `collected 0 items`, exit code 5 | тестовий файл не знайдено | файл має називатися `test_*.py`, функція — `test_*`, і лежати не в прихованій папці (`.github`) |
| помилка про налаштування Django | `pytest` не знає, де settings | перевірити `pytest.ini` (`DJANGO_SETTINGS_MODULE = config.settings`) |
| `EXE001 Shebang is present but file is not executable` | файл створено на Windows без прапорця «виконуваний» | `git update-index --chmod=+x <файл>`, потім commit і push |
| `npm ci` скаржиться на lock-файл | `package-lock.json` відсутній або не збігається з `package.json` | `npm install --prefix frontend` і закомітити `package-lock.json` |
| кнопка merge неактивна | перевірки червоні або ще виконуються | дочекатися завершення й виправити помилку |
