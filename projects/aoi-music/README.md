# Aoi Music

Музыкальный сервис для Android и Windows. В работе с марта 2026 года.
В плеере есть текст с заливкой по словам, темы, эквалайзер,
совместное прослушивание и таймер сна.

## Плеер и настройка звука

<p>
  <img src="assets/aoi-music-lyrics-word-by-word.jpg" alt="В текущей строке заливка доходит до середины слова" width="46%">
  <img src="assets/aoi-music-lyrics-theme-gold.jpg" alt="Тема с золотой подсветкой строки в плеере" width="46%">
</p>

Видно, какая часть слова уже прозвучала. В соседних строках
подсветка приглушена, а под текстом остаются кнопки воспроизведения.

<img src="assets/aoi-music-equalizer.jpg" alt="Эквалайзер с выбранным пресетом для баса и включённым объёмным звуком" width="62%">

На экране эквалайзера можно выбрать пресет или настроить полосы
вручную. У нормализации громкости и объёмного звука отдельные
переключатели. Внизу виден мини-плеер.

## Архитектура

Схема показывает состав сервиса и общий код двух клиентов.

```mermaid
flowchart TD
    M["Aoi Music"] --- Apps["Приложения"]
    Apps --- A["Android · Kotlin, Jetpack Compose, Media3"]
    Apps --- W["Windows · Compose Desktop"]
    A --- K["Общий код · Kotlin Multiplatform"]
    W --- K
    M --- B["Бэкенд · NestJS"]
    B --- DB[("PostgreSQL")]
    M --- P["Отдельный сервис · Python, FastAPI"]
    M --- V["Админка · Vue 3, Capacitor"]
```

Android и Windows используют общий код Kotlin Multiplatform.
Для интерфейса на Android выбран Jetpack Compose, на Windows — Compose
Desktop. За воспроизведение на Android отвечает Media3.

**Исходный код закрыт.**
