# YAROVISION. — Повна специфікація та контент сайту

> Єдиний консолідований файл із усією інформацією сайту-портфоліо **YAROVISION.** (тексти, посилання, структура секцій, дизайн-система, медіаактиви та конфігурація збірки).

---

## 1. Загальна інформація про проєкт

| Параметр | Значення |
|---|---|
| **Бренд / назва** | `YAROVISION.` |
| **Позиціонування** | `3D Motion Designer` / студія 3D motion-відеопродакшну |
| **Заголовок сторінки (`<title>`)** | `YAROVISION. 3D Motion Designer` |
| **Мова сторінки** | `en` (`<html lang="en" class="dark">`) |
| **Мета-опис (`description`)** | `YAROVISION is a 3D motion design studio creating commercial animation, product films, and digital visual systems.` |
| **Open Graph (`og:title`)** | `YAROVISION. 3D Motion Designer` |
| **Open Graph (`og:description`)** | `3D motion video products for advertising, product launches, and websites.` |
| **Open Graph (`og:type`)** | `website` |
| **Домен / автор (`package.json`)** | `YAROVISION <yarovision.com>` |
| **Репозиторій** | `https://github.com/djtopolevskiy/yarovision20240513.git` |
| **Ліцензія** | `MIT` |

---

## 2. Інформаційна архітектура та навігація

### Порядок секцій на сторінці (`src/index.html`)

1. **Header & Mobile Drawer** (`src/html/header.html`, `src/html/mobile-nav.html`)
2. **Hero / 3D Motion** (`src/html/3dmotion.html`)
3. **Partners / Trusted Clients** (`src/html/parthners.html`)
4. **Advantages of 3D Motion Design** (`src/html/advant.html`, `src/html/advantblocks/advant_block_1..3.html`)
5. **Portfolio Header & Showcase** (`src/html/portfolio.html`, `src/html/video.html`, якір `#video_portfolio`)
6. **Project Pipeline** (`src/html/project.html`, `src/html/artdirection.html`, якір `#pipeline`)
7. **Ecosystem & Platform Services** (секція `#ecosystem` в `index.html`: `Paperclip`, `DeepSeek`, `Telegram Bridge`, `Vaudio`, `VoiceStudio`, `ArcReel`, `OpenReel`, `FFmpeg + QA Gate`, `Upscayl`, `Scale-to-Zero + Beszel`)
8. **About & Contacts** (`src/html/aboutme.html`, якір `#aboutme_contact`)
9. **Footer** (`src/html/footer.html`)

### Пункти навігації (Desktop + Mobile)

| Пункт меню | Якір / URL | Дія |
|---|---|---|
| `YAROVISION.` (логотип) | `#` | Повернення на початок сторінки |
| `About` | `#aboutme_contact` | Прокрутка до секції опису студії та контактів |
| `Portfolio` | `#video_portfolio` | Прокрутка до портфоліо відеопроєктів |
| `Pipeline` | `#pipeline` | Прокрутка до 5 етапів виробництва |
| `Contacts` | `#aboutme_contact` | Прокрутка до контактів і соцмереж |
| Перемикач теми (`.theme-toggle`) | — | Перемикання `.dark` / `.light` зі збереженням у `localStorage` (`theme`) |

---

## 3. Повний контент сайту по секціях

### 3.1. Hero (`src/html/3dmotion.html`)

- **Заголовок (`<h1>`):** `3D MOTION DESIGNER`
- **Підзаголовок (`<p>`):** `A worthy brand deserves worthy promotion.`
- **Основна CTA-кнопка:** `Contact me` → `#aboutme_contact`
- **Візуальні ресурси (responsive `<picture>` із класом `.chrome-red-art`):**
  - `min-width: 1024px`: `images/3dmotion1230.png`
  - `min-width: 769px`: `images/3dmotion1024.png`
  - `min-width: 641px`: `images/3dmotion768.png`
  - `min-width: 0px`: `images/3dmotion640.png`
  - Fallback `<img>`: `images/3dmotion1230.png` (`alt="3D chrome motion ribbon sculpture"`)

---

### 3.2. Partners / Клієнти (`src/html/parthners.html`)

| № | Клієнт (`alt`) | Файл логотипу | Режим відображення |
|---|---|---|---|
| 1 | `Discord` | `images/discord.png` | Прозорий білий у темній темі / інвертований у світлій |
| 2 | `Fenix` | `images/Fenix.png` | `.partner-logo--solid-bg` (`mix-blend-mode: lighten` у темній / `invert(1)` + `multiply` у світлій) |
| 3 | `ILSy` | `images/isy.png` | Прозорий білий у темній темі / інвертований у світлій |
| 4 | `Immutable` | `images/immutable.png` | `.partner-logo--solid-bg` (`mix-blend-mode: lighten` у темній / `invert(1)` + `multiply` у світлій) |
| 5 | `Bosy Coys` | `images/bosy_coys.png` | Прозорий білий у темній темі / інвертований у світлій |

---

### 3.3. Advantages of 3D motion design (`src/html/advant.html` + `src/html/advantblocks/`)

- **Заголовок секції (`<h2>`):** `Advantages of 3D motion design`
- **Вступний текст:** `Precision visuals built to hold attention and clarify complex brand stories.`
- **Декоративний 3D-рендер зліва (`.chrome-red-art`):**
  - `min-width: 1024px`: `images/cards1230_553.png`
  - `min-width: 0px`: `images/cards1024_461.png`

| № | Заголовок (`<h3>`) | Іконка (`.chrome-red-art`) | Текст |
|---|---|---|---|
| 1 | `Visual appeal` | `images/card_icon_1.png` | `3D motion design adds a visually captivating element to your website, making it more engaging and memorable for visitors. It can help you stand out in a crowded digital landscape.` |
| 2 | `Enhanced storytelling` | `images/card_icon_2.png` | `3D motion design allows you to tell your brand's story in a dynamic and immersive way. You can convey complex ideas or concepts more effectively through animated visuals, improving audience comprehension.` |
| 3 | `Brand differentiation` | `images/card_icon_3.png` | `3D motion design sets you apart from competitors by showcasing your commitment to innovation and creativity. It helps establish a unique brand identity in the minds of your audience.` |

---

### 3.4. Portfolio (`src/html/portfolio.html` + `src/html/video.html`, `#video_portfolio`)

- **Заголовок секції (`<h2>`):** `Portfolio`
- **Підзаголовок:** `Selected commercial 3D motion projects and showreels.`
- **Сітка (12 колонок, асиметрична):**

| № | Назва проєкту | Макет сітки | Обкладинка (`<img>`) | Зовнішнє посилання (`target="_blank"`) |
|---|---|---|---|---|
| 1 | `Discord` | Wide (7 col) | `images/discord_img.png` | `https://vimeo.com/656502337` |
| 2 | `Phoenixcore` | Narrow (5 col) | `images/phoenixcore.png` | `https://vimeo.com/719868813` |
| 3 | `Immutable X` | Narrow (5 col) | `images/immutable_img.png` | `https://vimeo.com/859359045` |
| 4 | `ILSy` | Wide (7 col) | `images/ilsy.png` | `https://vimeo.com/859364997` |
| 5 | `Eagle` | Half (6 col) | `images/eagle.png` | `https://vimeo.com/859366521` |
| 6 | `Reels` | Half (6 col) | `images/reels.png` | `https://www.instagram.com/jshot27/reels/` |

---

### 3.5. Project pipeline (`src/html/artdirection.html`, `#pipeline`)

- **Заголовок секції (`<h2>`):** `Project pipeline`
- **Вступний текст:** `Five structured production stages from first visual concept to final master.`
- **Індикатор активного етапу:** `Stage 01 / 05` .. `05 / 05` (`#pipeline-stage-readout`) із вертикальною шкалою прогресу (`#pipeline-progress-fill`).

| Етап | Назва (`<h3>`) | Опис |
|---|---|---|
| `01` | `Art Direction` | `At this stage, we define the overall look and style of the project. This includes selecting colors, textures, key aesthetic decisions, and creating a concept that will serve as the foundation for further work. The goal is to determine how the project will look as a whole.` |
| `02` | `Blocking` | `During this stage, we develop the basic structure of the animation. We determine the movements and positions of objects on the scene, creating a motion plan. This helps us understand how objects will interact in the animation and the primary motion paths.` |
| `03` | `Asseting` | `At this stage, we create all the necessary resources for the animation, such as characters, objects, backgrounds, and other elements. Resources may be created in vector programs or modeled in 3D environments. This is a crucial stage because the quality of resources affects the appearance of the animation.` |
| `04` | `Look Development` | `During this stage, we give visual style to the assets. This includes texturing, lighting, material adjustments, and color correction. The goal is to make all resources vibrant, attractive, and in line with the art direction concept.` |
| `05` | `Compositing` | `On the final stage, we combine all previous stages and create the final animation. We add special effects, adjust colors, fix errors, and add sound if necessary. The result is a finished motion design project ready for presentation to the client.` |

---

### 3.6. About & Contacts (`src/html/aboutme.html`, `#aboutme_contact`)

- **Заголовок (`<h2>`):** `YAROVISION.`
- **Текст про студію:** `The company provides services for creating 3D motion videoproducts for advertising or designing your website. Connect directly on social networks.`
- **Контакти / соціальні мережі:**

| Платформа | Посилання | Візуал |
|---|---|---|
| `Telegram` | `https://t.me/jshot27` | Монохромна SVG-іконка + текстова кнопка |
| `Instagram` | `https://www.instagram.com/jshot27` | Монохромна SVG-іконка + текстова кнопка |
| `Behance` | `https://www.behance.net/jshot27` | Монохромна SVG-іконка + текстова кнопка |

---

### 3.7. Footer (`src/html/footer.html`)

- **Логотип:** `YAROVISION.`
- **Навігація у футері:** `About` (`#aboutme_contact`), `Portfolio` (`#video_portfolio`), `Pipeline` (`#pipeline`)
- **Копірайт:** `All rights reserved.`

---

## 4. Дизайн-система та візуальні токени

### 4.1. Кольорова палітра (Architectural Cool Gray + Studio Crimson Red)

#### Темна тема (`.dark`, за замовчуванням)

| Токен | Значення | Призначення |
|---|---|---|
| `--bg-canvas` | `#1B1C1E` | Основний графітово-сірий фон сторінки |
| `--bg-surface` | `#242629` | Вторинні поверхні (смуга партнерів, картки етапів, секція контактів) |
| `--bg-surface-alt` | `#2D3035` | Активний/hover-стан поверхонь |
| `--bg-elevated` | `rgba(27, 28, 30, 0.84)` | Напівпрозорий фон фіксованої шапки з `backdrop-filter: blur(16px)` |
| `--border-subtle` | `#35383E` | Базові тонкі рамки й роздільники |
| `--border-strong` | `#4A4E57` | Посилені рамки (зокрема при скролі шапки) |
| `--text-primary` | `#F2F3F5` | Основний світло-сірий текст |
| `--text-secondary` | `#A1A6B0` | Вторинний текст описів і навігації |
| `--text-muted` | `#7C828D` | Приглушені номери етапів та копірайт |
| `--accent` | `#D9323B` | Єдиний акцентний червоний колір |
| `--accent-hover` | `#BF262F` | Акцентний червоний при наведенні |
| `--accent-soft` | `rgba(217, 50, 59, 0.14)` | М'яка червона тінь при hover |
| `--on-accent` | `#FFFFFF` | Текст поверх червоного фону |

#### Світла тема (`.light`)

| Токен | Значення | Призначення |
|---|---|---|
| `--bg-canvas` | `#E6E8EB` | Основний бетонно-сірий фон сторінки |
| `--bg-surface` | `#F2F3F5` | Світлі поверхні секцій і карток |
| `--bg-surface-alt` | `#D8DCE1` | Активний/hover-стан поверхонь |
| `--bg-elevated` | `rgba(230, 232, 235, 0.88)` | Напівпрозорий фон шапки |
| `--border-subtle` | `#C2C7CF` | Базові рамки й роздільники |
| `--border-strong` | `#9DA4B0` | Посилені рамки |
| `--text-primary` | `#181A1D` | Основний темно-графітовий текст |
| `--text-secondary` | `#4E545F` | Вторинний текст |
| `--text-muted` | `#686F7C` | Приглушений текст |
| `--accent` | `#C4232C` | Акцентний червоний (адаптований під світлий фон для контрасту WCAG AA) |
| `--accent-hover` | `#A31B23` | Акцентний червоний при наведенні |
| `--accent-soft` | `rgba(196, 35, 44, 0.10)` | М'яке червоне підсвічування |
| `--on-accent` | `#FFFFFF` | Текст поверх червоного фону |

### 4.2. Типографіка, геометрія та інтерактивність

- **Дисплейний шрифт (`--font-display`):** `"Integral CF Bold", "Integral CF DemiBold", sans-serif` (локальні `.woff2` у `src/fonts/`).
- **Основний шрифт (`--font-body`):** `"Plus Jakarta Sans", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif` (підключається через Google Fonts із `display=swap`).
- **Масштаб заокруглень (`src/scss/config/root.scss`):** `--radius-xs: 2px`, `--radius-sm: 4px`, `--radius-md: 8px`.
- **Контейнер і брейкпоїнти (`src/scss/config/vars.scss`):** `$container-width: 1280px`, `$main-offset: 24px`, `$header-height: 72px`, `$min-width: 320px`.
- **Доступність та анімації:**
  - Глобальний `:focus-visible` (`2px solid var(--accent)`, `outline-offset: 3px`).
  - Повна підтримка `@media (prefers-reduced-motion: reduce)`.
  - Клас `.chrome-red-art` (`filter: hue-rotate(142deg) saturate(1.18) contrast(1.06)`) переводить наявні 3D-ілюстрації з синього в металево-сірий + червоний спектр.
  - Інтерактивні модулі JS (`src/js/`):
    - `ChangeTheme` (`src/js/modules/theme.js`) — керування темою `.dark`/`.light`, збереження у `localStorage`, оновлення `<meta name="theme-color">`.
    - `BurgerMenu` (`src/js/modules/burger-menu.js`) — відкриття/закриття мобільного меню, `aria-expanded`, закриття по `Escape` та кліку по пункту меню.
    - `StudioMotion` (`src/js/modules/studio-motion.js`) — підсвітка шапки при скролі, паралакс hero-візуалу за курсором (`requestAnimationFrame`), відстеження активного етапу пайплайна через `IntersectionObserver` та шкала прогресу скролу.

---

## 5. Технічний стек і структура активів

### 5.1. Стек збірки (`package.json`, `gulpfile.js`, `webpack.config.js`)

- **Збирач:** `Gulp 4` (`gulp`, `gulp-file-include`, `gulp-htmlmin`, `gulp-version-number`, `browser-sync`)
- **Стилі:** `Dart Sass` (`sass`, `gulp-sass`, `gulp-clean-css`, `autoprefixer`, `postcss-preset-env`, `postcss-sort-media-queries`, `stylelint`)
- **JavaScript:** `Webpack 5` (`webpack-stream`, `esbuild-loader`, target `ES6`)
- **Основні npm-скрипти:**
  - `npm run dev` — режим розробки з live-reload (`gulp`)
  - `npm run build` — продакшн-збірка у `./dist` (`gulp build --build`)
  - `npm run preview` — збірка та локальний перегляд (`npm run build && npx serve ./dist`)
  - `npm run lint:scss` — перевірка та автовиправлення стилів (`stylelint src/scss/**/*.scss --fix`)
  - `npm run deploy` — деплой `./dist` на GitHub Pages (`gh-pages -d dist`)
  - `npm run zip` / `npm run deployFTP` — архівування або FTP-вивантаження

### 5.2. Шрифти (`src/fonts/`)

- `IntegralCF-Regular.woff2` (400)
- `IntegralCF-Medium.woff2` (500)
- `IntegralCF-DemiBold.woff2` (600)
- `IntegralCF-Bold.woff2` (700)
- `IntegralCF-ExtraBold.woff2` (800)
- `IntegralCF-Heavy.woff2` (900)

### 5.3. Зображення (`src/images/`)

- **Використовуються у поточній версії сайту:**
  - Hero 3D-графіка: `3dmotion1230.png`, `3dmotion1024.png`, `3dmotion768.png`, `3dmotion640.png`
  - Логотипи партнерів: `discord.png`, `Fenix.png`, `isy.png`, `immutable.png`, `bosy_coys.png`
  - Секція переваг: `cards1230_553.png`, `cards1024_461.png`, `card_icon_1.png`, `card_icon_2.png`, `card_icon_3.png`
  - Портфоліо (обкладинки відео): `discord_img.png`, `phoenixcore.png`, `immutable_img.png`, `ilsy.png`, `eagle.png`, `reels.png`
  - Іконки сайту: `src/favicon.ico`, `images/favicon.ico`, `images/favicon.png`
- **Спадкові / невикористовувані файли, що залишаються в `src/images/` (копіюються в `dist/images/`):**
  - Старі декоративні фони та логотипи: `YAROVISIONLOGO.png`, `YARO_VISION_LOGO.svg`, `YARO_VISION_LOGO_1.svg`, `logo.svg`, `svg-6.svg`, `Ellipse 11.png`, `Ellipse 12.png`, `cardbg_1.png`, `cardbg_2.png`, `cardbg_3.png`, `cards768_346.png`, `video_art.png`
  - Старі декоративні елементи пайплайна: `artdir_art.svg`, `artdir_line.svg`, `artdir_snake.png`, `artdir_snake_small.png`, `artdir_snake_smaller.png`, `artdir_snake_smallest.png`, `ellipce_1.png`–`ellipce_5.png`, `ellipce_pipeline.png`, `numeric_1.png`–`numeric_5.png`
  - Старі 3D-іконки соцмереж: `telegram.png`, `Instagram.png`, `Behance.png`
