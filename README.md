# JezzBall

**Аркада с захватом территории · браузерная демоверсия**

[Играть в браузере](https://laubakhmilena.github.io/JezzBall/) · [Запуск](#запуск) · [Портфолио](https://github.com/laubakhmilena/laubakhmilena/blob/portfolio-design/README.md)

Я разделила два исхода строительства линии. Завершённая отсекает свободный участок, а попадание шара по незавершённой стоит жизни.

![Захват территории: игровой уровень](docs/screenshots/03-level-play.webp)

## Игровое решение

Игрок следит за траекторией шара, выбирает направление и момент начала линии. Чем дольше строится линия, тем дольше она уязвима. Цель первого уровня — захватить 70% поля.

<details>
<summary>Другие экраны исходной версии</summary>

![Главное меню JezzBall в Chromium](docs/screenshots/start.webp)

![Выбор главы и уровня](docs/screenshots/02-chapter-map.webp)

![Достижения уровня](docs/screenshots/04-level-achievements.webp)

</details>

## Управление

Мышь или касания: нажмите на поле для линии. Направление и усиления выбираются игровыми элементами. Для навигации по кнопкам доступны Tab, Enter и Пробел.

## Проверка 14 декабря 2026 года

В демо Codex открыл первую главу и отсёк вертикальной линией 29% поля. Уровень до победы не проходился. В исходной версии прошли 10 из 10 автоматических проверок данных и структуры.

[Отчёт проекта](QA/19_TEST_EXECUTION_REPORT.md) · [Общий отчёт](https://github.com/laubakhmilena/laubakhmilena/blob/portfolio-design/projects/QA.md)

Проверки данных запускаются командой `node --test Тесты/full-game-data-audit.test.mjs`.

## Запуск

В корне репозитория выполните `python -m http.server 8000` и откройте `http://localhost:8000/`. Для запуска без платформенного SDK используйте [ветку демоверсии](https://github.com/laubakhmilena/JezzBall/tree/portfolio-demo). В ней прогресс хранится в браузере. Интеграции Яндекс Игр в демо отключены.

## Файлы проекта

`index.html`, `style.css`, `script.js` — игра; `objects/` — графика; [`QA/`](QA/README.md) и [`Тесты/`](%D0%A2%D0%B5%D1%81%D1%82%D1%8B/README.md) — материалы проверок; `Релиз/` — архив.

## Автор и лицензия

[Милена Лаубах (laubakhmilena)](https://github.com/laubakhmilena). Отдельная лицензия не указана.
