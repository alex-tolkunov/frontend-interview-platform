# Что дают Next.js и статическая генерация на Vite для страниц задач?

## Публичное условие

Для страницы задачи стоит сразу отдавать в HTML заголовок, условие, примеры и ожидаемый результат. Из каталога должна вести обычная ссылка с href. [Googlebot извлекает ссылки из ответа и ставит страницу в очередь на выполнение JavaScript](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics). [Яндекс по умолчанию сам решает, выполнять ли JavaScript](https://yandex.ru/support/webmaster/ru/yandex-indexing/rendering). Готовый HTML позволяет прочитать условие до загрузки редактора.

Страницу стоит открыть для обхода без авторизации и возвращать 200 для существующих задач и 404 для отсутствующих. Выполнение [технических требований Google](https://developers.google.com/search/docs/essentials/technical) и [условий обхода Яндекса](https://yandex.ru/support/webmaster/ru/yandex-indexing/site-indexing) не гарантирует попадания в поиск. Для каждой задачи полезны уникальные title и description, [канонический адрес в HTML](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics) и запись в [карте сайта](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview).

## Два способа собрать каталог

**Next.js.** Для статического экспорта [generateStaticParams](https://nextjs.org/docs/app/api-reference/functions/generate-static-params) перечисляет опубликованные задачи для маршрута `app/tasks/[slug]/page.tsx`. Из тех же данных [generateMetadata](https://nextjs.org/docs/app/api-reference/functions/generate-metadata) формирует метаданные, а [app/sitemap.ts](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap) — карту сайта. На хостинг отправляется [содержимое каталога out](https://nextjs.org/docs/app/guides/static-exports).

**React с Vite.** [Vite поддерживает предварительную генерацию HTML для известных маршрутов](https://vite.dev/guide/ssr#pre-rendering-ssg). Можно подключить [плагин React Router для Vite](https://reactrouter.com/start/modes). Для статического размещения без сервера рендеринга функция [prerender](https://reactrouter.com/how-to/pre-rendering) должна перечислить адреса каталога и всех задач. Значение true пропустит динамические маршруты. [React 19 переносит title, meta и link в head](https://react.dev/blog/2024/12/05/react-19#support-for-document-metadata). Генерацию sitemap.xml из того же списка стоит добавить в сборку.

При обоих способах статического экспорта изменение условия требует новой сборки и выкладки. Если это затрудняет публикации, [Next.js с ISR](https://nextjs.org/docs/app/guides/incremental-static-regeneration) позволяет обновлять отдельные страницы. Понадобится серверная среда с поддержкой ISR. [Статический экспорт исключает ISR, чтение cookies на сервере и Server Actions](https://nextjs.org/docs/app/guides/static-exports#unsupported-features).

## Редактор и прогресс

Редактор можно загружать по нажатию «Решать» через [React.lazy](https://react.dev/reference/react/lazy). Если редактор обращается к window при импорте, в Next.js подойдёт [next/dynamic с отключённым SSR внутри клиентского компонента](https://nextjs.org/docs/app/guides/lazy-loading). В React с Vite импорт можно вызвать в [useEffect](https://react.dev/reference/react/useEffect).

После входа браузер может работать с Supabase через [публичный ключ и сессию пользователя](https://supabase.com/docs/guides/getting-started/api-keys). Для индивидуального прогресса нужны [политики RLS](https://supabase.com/docs/guides/database/postgres/row-level-security), проверяющие владельца при чтении, вставке и обновлении. Если результат подтверждает проверяющая система, запись такого результата стоит оставить доверенной серверной функции. [Секретные ключи Supabase обходят RLS](https://supabase.com/docs/guides/getting-started/api-keys).

## Критерий выбора

При публикации задач вместе с сайтом достаточно Vite с предварительной генерацией страниц. У Next.js есть готовые соглашения для метаданных и карты сайта. Переход на серверный режим даст возможность обновлять отдельные страницы. Для выбора стоит сравнить частоту редакторских правок, допустимую задержку публикации и стоимость сопровождения. Сам по себе приоритет SEO оставляет оба варианта открытыми.
