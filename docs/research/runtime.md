# Что можно проверить в браузере для JavaScript, TypeScript и React?

## JavaScript и алгоритмы

[CodeMirror](https://codemirror.net/examples/lint/) отображает диагностику, которую подключает разработчик. В Sandpack за сборку и запуск отвечает [клиент, загружающий среду в iframe](https://sandpack.codesandbox.io/docs/advanced-usage/client).

Для задач без DOM можно создавать [выделенный Web Worker](https://html.spec.whatwg.org/multipage/workers.html) на каждый запуск, передавать входные данные через `postMessage` и сравнивать результат с ожидаемым значением вне Worker. При зацикливании родительская страница может вызвать [terminate()](https://html.spec.whatwg.org/multipage/workers.html#dom-worker-terminate).

[Стандарт HTML не гарантирует точность таймера](https://html.spec.whatwg.org/dev/timers-and-user-prompts.html). Локальный тайм-аут полезен для восстановления интерфейса, сравнивать по нему скорость кандидатов ненадёжно. Worker [может обращаться к сети](https://fetch.spec.whatwg.org/#fetch-method). Для пользовательского кода нужен изолированный источник без доступа к сессии приложения. Один Worker всех ограничений не обеспечивает.

## TypeScript

[Преобразование одного файла](https://www.typescriptlang.org/tsconfig/isolatedModules.html) пропускает проверки, требующие информации о других файлах. Для задач на типы можно собрать решение, декларации и тестовые файлы в [виртуальной файловой системе TypeScript](https://www.typescriptlang.org/dev/typescript-vfs/), затем получить диагностику проекта через [Compiler API](https://github.com/microsoft/TypeScript/wiki/Using-the-Compiler-API). Для воспроизводимости стоит закрепить версию компилятора, параметры strict, набор стандартных библиотек и версии деклараций.

Пример — функция должна принимать строку и отклонять число. Перед вторым вызовом в тесте ставят [@ts-expect-error](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-9.html). Если ошибка исчезнет, компилятор сообщит о неиспользованной директиве. Поведение функции при выполнении проверяют отдельно.

## React

[SandpackTests](https://sandpack.codesandbox.io/docs/advanced-usage/components) запускает тесты компонентов в браузере через обёртку над Jest с ограниченными возможностями настройки. С [React Testing Library](https://testing-library.com/docs/react-testing-library/example-intro/) можно отрисовать компонент, нажать кнопку и проверить текст появившегося заголовка.

[Sandpack размещает среду в iframe на отдельном поддомене](https://sandpack.codesandbox.io/docs/guides/hosting-the-bundler). [HTML не гарантирует отдельный процесс каждому фрейму](https://html.spec.whatwg.org/dev/webappapis.html). Если компонент зациклится при рендеринге, таймер внутри фрейма может не сработать. Для гарантированной остановки нужен внешний контроль процесса.

## Какие тесты действительно закрыты

Опция [hideTestsAndSuppressLogs](https://sandpack.codesandbox.io/docs/advanced-usage/components) скрывает тесты и логи в интерфейсе. Пользователь сохраняет возможность [просмотреть полученные файлы](https://developer.chrome.com/docs/devtools/network) и [локально изменить ответы сервера](https://developer.chrome.com/docs/devtools/overrides). Если тесты конфиденциальны или результат должен быть независимо подтверждён, проверку следует повторить вне браузера кандидата в изолированной среде под контролем платформы.

Для воспроизводимости на таком исполнителе стоит закрепить [дерево зависимостей](https://docs.npmjs.com/cli/configuring-npm/package-lock-json/) и [версию браузера](https://playwright.dev/docs/browsers), использовать [чистый контекст](https://playwright.dev/docs/api/class-fixtures) и [подменять внешние API](https://playwright.dev/docs/mock). Также придётся определить [лимиты ресурсов](https://docs.docker.com/engine/containers/resource_constraints) и [сетевые ограничения](https://docs.docker.com/engine/network/drivers/none/).

Выводы основаны на документации. Совместимость конкретных версий и поведение при зависаниях нужно проверить на выбранных заданиях.
