<div align="center">

# Marvel Character Explorer

**Каталог персонажей Marvel с поиском, портретами, биографиями и характеристиками.**

![React](https://img.shields.io/badge/React-18-087EA4?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6951C8?logo=vite&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?logo=sass&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)

[Открыть каталог](https://goldlexx.github.io/marvel/) · [Демо-режим](https://goldlexx.github.io/marvel/?demo=true)

</div>

![Интерфейс Marvel Character Explorer](docs/interface.jpg)

## О проекте

Marvel Character Explorer — клиентский каталог персонажей, который получает биографические данные и характеристики через внешний SuperHero API. Для опубликованного frontend запросы проходят через Cloudflare Worker.

Если внешний сервис недоступен, интерфейс можно изучить в деморежиме с локальным набором демонстрационных данных.

## Возможности

- Стартовая подборка персонажей с постраничной подгрузкой.
- Поиск по имени.
- Фильтрация результатов по издателю Marvel Comics.
- Карточка персонажа с биографией и доступными характеристиками.
- Состояния загрузки, ошибки и резервное изображение.
- Локальный Demo Mode для просмотра без внешнего API.

Доступность отдельных характеристик зависит от данных, которые возвращает внешний API.

## Архитектура

```mermaid
flowchart LR
    UI[React application] -->|ID / search query| Worker[Cloudflare Worker]
    Worker --> API[SuperHero API]
    Demo[Local demo data] -->|Demo Mode| UI
```

| Компонент | Назначение |
| --- | --- |
| `src/components/` | Список, карточки, описание персонажа, загрузка и ошибки |
| `src/services/MarvelService.js` | Запросы, нормализация и кеширование данных в памяти |
| `src/services/demoCharacters.js` | Локальные демонстрационные данные |
| `worker/index.js` | Прокси-маршруты к внешнему API |
| `worker/wrangler.toml` | Конфигурация Cloudflare Worker |

Worker принимает запросы по маршрутам `/api/characters/:id` и `/api/search/:name`. Секрет `SUPERHERO_API_TOKEN` хранится на стороне Worker и не должен попадать в frontend.

## Технологии

- React и JavaScript.
- Vite для локальной разработки и production-сборки.
- Sass для стилей компонентов.
- Vitest для модульных тестов.
- Cloudflare Workers для серверного прокси.
- SuperHero API как внешний источник данных.

## Установка и запуск

Требуется Node.js и npm.

```sh
npm ci
npm start
```

Откройте локальный адрес Vite с параметром `?demo=true`, чтобы использовать локальные данные. Альтернативно задайте `VITE_MARVEL_DEMO_MODE=true` в `.env.local`.

## Проверки и сборка

```sh
npm test
npm run build
```

Тесты проверяют обработку ответов сервиса, фильтрацию и выбор карточек. Production-сборка создаётся в каталоге `dist/`.

## Конфигурация API

Для собственного окружения задайте `VITE_SUPERHERO_API_PROXY_URL` с адресом совместимого прокси и путём `/api`. Не размещайте API-токены в переменных frontend: значения, попадающие в браузерную сборку, доступны пользователю.

## Статус

Демонстрационный frontend и интеграция с внешним API. Demo Mode позволяет исследовать интерфейс независимо от доступности стороннего сервиса.
