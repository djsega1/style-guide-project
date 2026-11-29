# style-guide-project

Руководство по стилю документации Gitea, оформленное по методологии Docs as Code.

- Исходники страниц — в папке `docs/`.
- Сайт собирается MkDocs (тема Material) и публикуется на GitHub Pages.
- Проверки: markdownlint-cli2 (разметка), Vale (стиль текста), `mkdocs build --strict` (ссылки и навигация).

## Быстрый старт

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Сайт откроется по адресу <http://127.0.0.1:8000>.

Как предложить изменение — см. [CONTRIBUTING.md](CONTRIBUTING.md).

## Авторы

- Кижваткин Н.М. (К3441)
- Бочарников М.А. (К3441)
- Кутуков Д.А. (К3439)
