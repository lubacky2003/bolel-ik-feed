# News feed aggregator

Збирає новини з кількох джерел (RSS або HTML-сторінки) в один RSS-фід
`news_feed.xml` з повним текстом, фото, `content:encoded`, `media:content`.
Працює на GitHub Actions кожні 10 хв, публікується на GitHub Pages.

## Запуск на GitHub

1. Створіть **публічний** репозиторій (для приватного Pages потрібен платний план) і залийте файли:
   ```bash
   git init && git add . && git commit -m "init"
   git branch -M main
   git remote add origin git@github.com:USERNAME/REPO.git
   git push -u origin main
   ```
2. **Settings → Actions → General → Workflow permissions** → `Read and write permissions` → Save.
3. **Actions → Build news feed → Run workflow** (перший запуск створить гілку `gh-pages`).
4. **Settings → Pages** → Source: `Deploy from a branch`, Branch: `gh-pages` / `(root)` → Save.
5. Фід: `https://USERNAME.github.io/REPO/news_feed.xml`
   (впишіть цю адресу в `feed.self_url` у `sources.yaml`).

Службові файли на Pages: `state/last_run.json` (що додано за останній запуск, помилки джерел),
`state/items.json` (стан).

## Налаштування джерел - `sources.yaml`

Блок `defaults` діє на всі джерела, будь-який параметр можна перевизначити в конкретному джерелі.

| Параметр | Що робить |
|---|---|
| `enabled` | `false` - джерело вимкнене, його новини зникнуть з фіду |
| `type` | `rss` або `html` (парсинг сторінки-списку через `list:`) |
| `url` | адреса RSS або сторінки-списку |
| `max_items` | скільки свіжих новин брати з джерела за запуск |
| `full_text` | заходити на сторінку і брати повний текст |
| `content_selector` | CSS-селектор тексту статті; порожньо = автоекстракція (trafilatura) |
| `title_selector`, `image_selector`, `date_page_selector` | заголовок / фото / дата зі сторінки статті |
| `remove_selectors` | що вирізати з тексту (реклама, блоки "читайте також") |
| `strip_phrases`, `strip_regex` | видаляє абзаци з цими фразами (промо Telegram, підписки) |
| `include_keywords` / `exclude_keywords` | фільтр за словами в заголовку/тексті |
| `exclude_url_patterns` | regex по URL, напр. `"/video/"` |
| `min_text_length` | якщо текст коротший - вважається збоєм, береться опис з RSS |
| `categories` | `<category>` для новин джерела (+ автоматично `source:<id>`) |
| `links_nofollow` / `remove_links` | nofollow на зовнішні посилання / прибрати посилання взагалі |
| `encoding` | примусове кодування, напр. `windows-1251` |
| `user_agent`, `timeout`, `delay` | параметри запитів |

Для `type: html`:
```yaml
list:
  item_selector: ".news-item"
  link_selector: "a"
  title_selector: ".title"
  date_selector: "time"
  date_attr: "datetime"
  image_selector: "img"
```

Глобально (`feed:`): `max_items` - розмір фіду, `max_age_hours` - старші новини випадають.

## Локальна перевірка джерела

```bash
pip install -r requirements.txt
python feedgen/build.py --only suspilne --out /tmp/test --debug
```
У кожній новині є `<category>extraction:ok|short|failed|error|skipped</category>` -
якщо бачите не `ok`, підберіть `content_selector` для цього джерела.

## Імпорт у WordPress
Фід підходить для WP Automatic / News Auto Parser / WP RSS Aggregator: повний текст у
`content:encoded`, головне фото в `enclosure` і `media:thumbnail`, фільтр за джерелом
через категорію `source:<id>`.
