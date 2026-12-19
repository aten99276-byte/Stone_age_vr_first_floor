# Башня испытаний — Первый этаж: Первобытный мир

Образовательная 3D/WebXR-сцена на Babylon.js. Русский интерфейс, исследование пещеры, интерактивные экспонаты, очки знаний и тест.

## Запуск
1. Загрузите все файлы и папку `assets` в новый GitHub-репозиторий.
2. Откройте Settings → Pages.
3. В разделе Build and deployment выберите Deploy from a branch → `main` → `/ (root)` → Save.
4. Дождитесь публикации и откройте выданный HTTPS-адрес.
5. На ПК: нажмите «Начать исследование», используйте WASD и мышь. Наведитесь/нажмите на светящиеся маркеры или подойдите и нажмите E.
6. На Meta Quest: откройте HTTPS-адрес в Meta Quest Browser и нажмите «Войти в VR».

## 3D-модели и лицензии
Сцена загружает CC0-модели:
- Пещера с охристыми отпечатками: Innerscene, CC0 — https://www.innerscene.com/tools/library/3d-parts/shallow-cave-interior-with-ochre-hand-print-style-marks-dd39d4e2
- Костёр: Innerscene, CC0 — https://www.innerscene.com/tools/library/3d-parts/campfire-in-a-ring-of-stones-a4ebbdc0
- Набор каменного века: Primitive Crafting Workshop, 3DAssets.dev, CC0 — https://3dassets.dev/packs/primitive-crafting-workshop

Модели и движок загружаются из интернета, поэтому при первом запуске требуется подключение. Веб-страница должна открываться по HTTPS для WebXR.

## Управление
- WASD — движение
- Мышь — обзор (после начала исследования)
- E — взаимодействие с ближайшим маркером
- Кнопка «Испытание» — тест
- «Войти в VR» — WebXR

Это первая рабочая сборка-основа. Перед презентацией обязательно проверьте корректное положение внешних GLB-моделей и WebXR на целевом устройстве.
