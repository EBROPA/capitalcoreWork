# CapitalCore

Премиальный веб-сайт для компании CapitalCore - эксперта по коммерческой недвижимости премиум-класса.

## Особенности

- 🎨 **Премиальный дизайн** с комплексными анимациями
- 📱 **Адаптивная верстка** для всех устройств
- ⚡ **Next.js 14** с App Router
- 🎭 **Интерактивные элементы** с hover-эффектами
- 📊 **ROI калькулятор** для инвестиционных расчетов
- 🏢 **Каталог объектов** с детальными страницами
- 📈 **Market Data** с актуальными показателями
- 💫 **Анимации** для повышения воспринимаемой ценности

## Технологии

- **Next.js 14** - React фреймворк
- **TypeScript** - типизированный JavaScript
- **Tailwind CSS** - utility-first CSS фреймворк
- **CSS Modules** - модульные стили
- **Intersection Observer API** - анимации при скролле
- **Next/Image** - оптимизация изображений

## Установка

```bash
# Клонирование репозитория
git clone https://github.com/EBROPA/CapitalCore.git
cd CapitalCore

# Установка зависимостей
npm install

# Запуск в режиме разработки
npm run dev

# Сборка для продакшена
npm run build
npm start
```

## Деплой

### Vercel (рекомендуется)
1. Подключите репозиторий к [Vercel](https://vercel.com)
2. Vercel автоматически определит Next.js и настроит сборку
3. Каждый push в main ветку будет автоматически деплоиться

### Netlify
1. Подключите репозиторий к [Netlify](https://netlify.com)
2. Build command: `npm run build`
3. Publish directory: `.next`

### Docker
```bash
# Сборка образа
docker build -t capitalcore .

# Запуск контейнера
docker run -p 3000:3000 capitalcore
```

## Структура проекта

```
├── app/                    # Next.js App Router
│   ├── about/             # Страница "О компании"
│   ├── catalog/           # Каталог объектов
│   ├── contacts/          # Контакты
│   ├── market/            # Market Data
│   ├── object/[slug]/     # Динамические страницы объектов
│   └── services/          # Услуги
├── components/            # React компоненты
├── data/                  # Данные и конфигурация
├── img/                   # Локальные изображения
└── public/               # Статические файлы
```

## Анимации и эффекты

- **Hero Glow** - свечение в hero секции
- **Sheen Slide** - блестящий эффект на кнопках
- **Rise In** - появление элементов снизу
- **Glow Pulse** - пульсирующее свечение
- **Float Pulse** - плавающие элементы
- **Interactive Cards** - динамические градиенты при наведении
- **Parallax Effects** - эффекты параллакса при скролле

## Контакты

- **Email**: deal@capitalcore.moscow
- **Телефон**: +7 (495) 032-21-99
- **Telegram**: https://t.me/capital_core

---

© 2024 CapitalCore. Все права защищены.
