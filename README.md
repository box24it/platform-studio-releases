# Platform Studio Desktop

**[Версии и план развития до 1.0 (PDF)](docs/platform-studio-versions.pdf)** · Сравнение Desktop и Server, история функций и ссылки на открытые сборки.

**[Скачать Desktop 0.7.1 для Mac с Apple Silicon · ZIP, 117,5 МиБ](https://github.com/box24it/platform-studio-releases/releases/download/platform-studio-v0.7.1/Platform-Studio-0.7.1-macOS-arm64.zip)** · [Файлы и описание версии](https://github.com/box24it/platform-studio-releases/releases/tag/platform-studio-v0.7.1) · [Все выпуски](https://github.com/box24it/platform-studio-releases/releases)

Распакуйте ZIP и перенесите папку **Platform Studio 0.7.1** целиком в «Программы». Откройте **Platform Studio 0.7.1.app**. Для работы в браузере на этом же Mac завершите приложение и откройте **Открыть веб-панель.command** рядом с ним. Этот комплект предназначен для процессоров Apple серии M.

Здесь публикуются готовые приложения Desktop и подписанные снимки каталога API. Server поставляется отдельно. В этом канале нет серверного установщика.

## Обновления и проверка подписи

Код и история разработки находятся в закрытых репозиториях. Каталог API — описание интерфейсов; наличие строки не означает готовность прошивки или проверку на машине.

Приложение загружает выпуски без токена и проверяет Ed25519-подпись версии, платформы и архива. Закрытый ключ находится только у издателя.

Открытый ключ издателя:

```text
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEA6RDIV3djl9oAu+AaVuXtJg/5OpsCda533LD9iMDahHg=
-----END PUBLIC KEY-----
```

Первая версия с новым механизмом устанавливается обычным способом. При недоступной сети сохраняются текущая программа, последняя проверенная редакция каталога и местные черновики.
