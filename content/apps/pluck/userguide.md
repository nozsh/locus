---
# draft: true
weight: 10
# url: "" # slug
title: "📦 Установка и запуск"
description: "Как начать пользоваться Pluck!"
summary: "Как начать пользоваться Pluck!"
# date: 2001-01-29
# lastmod: 2001-01-29
# categories: [""] # ["cat 1", "cat 2"]
# tags: [""] # ['tag 1', 'tag 2']
author: ["𝙓"] # ['Me', 'You'] multiple authors
# authorURL: [""] # ['link author 1', 'link author 2'], ex. ['', 'https://example.com']
# canonicalURL: "yourself"
# CanonicalLinkText: "Источник:"
# weight: 1
# robotsNoIndex: true

# sha1: "" # for giscus

showToc: true
# TocOpen: false
# hidemeta: true
# comments: false
# disableHLJS: true
# disableShare: true
# hideSummary: true
# hideFooter: true
# searchHidden: true
# ShowCodeCopyButtons: false
# ShowReadingTime: false
# ShowWordCount: false
hideAuthor: true
# ShowBreadCrumbs: true
# ShowPostNavLinks: false
# ShowRssButtonInSectionTermList: false
# ShowCanonicalLink: true
# UseHugoToc: false
# math: true
# byai: true
cover:
  # image: "image" # image url
  # width: "1920" # only for img from url; EX: 1920
  # height: "1080" # only for img from url; EX: 1080
  alt: "<Article_title> - Cover" # alt text
  # caption: "Photo by [Sajad Nori](#?sl) / [Unsplash](https://unsplash.com/?sl)" # display caption under cover
  relative: true # when using page bundles set this to true
  hidden: true # only hide on current single page
---

{{% tldr %}}
- Windows/Linux x64, портбл.
- На винде нужен WebView2, на линуксе webkitgtk.
- `start.sh` создает/обновляет `.desktop` и регает mime для deep-links (`--no-desktop` пропустить оба), а также делает `unset` прокси переменных перед запуском.
{{% /tldr %}}

---

Для начала скачайте версию Pluck для вашей операционной системы с лендинга или со страницы релизов (ссылки [тут](../pluck)).

**Что поддерживается:** Windows 10/11 и Linux с процессором **x64 (x86-64)**.

Если вашему компьютеру не 10 лет, скорее всего, у вас именно x64. Исключение -- некоторые совсем новые ультрабуки, они вполне могут оказаться на архитектуре ARM (такие не поддерживаются).

Если хочется проверить точно:

{{< callout/hint >}}
Для вставки команд:

- на Windows нажмите **ПКМ**
- в Linux <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>V</kbd>
{{< /callout/hint >}}

- **На Windows:** нажмите <kbd>Win</kbd> + <kbd>R</kbd>, введите `cmd` и нажмите Enter. В открывшемся окне вставьте команду ниже и нажмите Enter.

```cmd {linenos=false}
echo %PROCESSOR_ARCHITECTURE%
```

Если в ответе есть `AMD64` -- все подходит.

- **На Linux:** откройте терминал, вставьте команду ниже и нажмите Enter.

```bash {linenos=false}
uname -m
```

Если в ответе `x86_64` -- все подходит.

## Windows

Pluck -- портативное приложение, то есть привычной установки с "Далее -> Далее -> Готово" здесь нет. Программа просто лежит в одной папке и работает прямо из нее.

1. Откройте скачанный архив (двойным кликом).
2. Перетащите папку `pluck` в любое удобное место на компьютере.
   - Куда лучше: в отдельную папку на диске, например `C:\Apps` или `D:\Programs`, либо в папку "Документы".
   - Куда не стоит: не оставляйте папку в "Загрузках" или на "Рабочем столе", чтобы случайно не удалить. И **не кладите ее в системные папки** вроде `Program Files`, `Program Files (x86)` или `Windows` -- там у программы не будет прав на запись, и она не сможет нормально сохранять данные и настройки.
3. Запустите программу: откройте перенесенную папку `pluck` и дважды кликните по файлу `pluck.exe` (может отображаться просто как `pluck`).

**Если приложение не запускается:** обычно такое бывает, если в системе не установлен компонент Microsoft Edge WebView2. Скачайте и установите [WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download-section?sl) (Evergreen Bootstrapper), после чего попробуйте запустить Pluck снова.

**Чтобы каждый раз не искать папку с программой:**

1. Нажмите правой кнопкой мыши по `pluck.exe` -> Отправить -> Рабочий стол (создать ярлык). _(В Windows 11 перед "Отправить" может понадобиться нажать "Показать дополнительные параметры")._
2. Чтобы убрать приписку "- Ярлык", нажмите на него правой кнопкой мыши на рабочем столе -> **Переименовать** и напишите `Pluck`.
3. Чтобы добавить Pluck еще и в меню «Пуск» (и поиске), нажмите <kbd>Win</kbd> + <kbd>R</kbd>, введите `shell:programs` и нажмите Enter -- откроется папка с ярлыками программ. Просто скопируйте туда готовый ярлык с рабочего стола.

## Linux

Программа не требует привычной установки -- достаточно установить один системный пакет, распаковать архив и запустить скрипт.

Для работы интерфейса Pluck нужен системный пакет WebKitGTK. Откройте терминал и выполните команду для вашей системы.

{{% details/1 "Команды для установки WebKitGTK" %}}
**Debian** _(Ubuntu; Mint; Kali; Zorin OS; elementary OS; Pop!)_:

```bash {linenos=false}
sudo sh -c "apt update && apt install libwebkit2gtk-4.1-0"
```

**Arch** _(Manjaro; EndeavourOS; CachyOS; Garuda; SteamOS)_:

```bash {linenos=false}
sudo pacman -S --needed webkit2gtk-4.1
```

**openSUSE** _(Leap / Tumbleweed)_:

```bash {linenos=false}
sudo zypper in libwebkit2gtk-4_1-0
```

**Fedora** _(Bazzite; Nobara; Ultramarine)_:

```bash {linenos=false}
sudo dnf install webkit2gtk4.1
```
{{% /details/1 %}}

Откройте скачанный архив и перенесите папку `pluck` в удобное место внутри вашей домашней папки (например, `~/Programs` или `~/Applications`).

**Не перемещайте папку в системные директории** (такие как `/usr`, `/opt` или `/bin`) -- без прав администратора программа не сможет записывать туда свои файлы и настройки.

Рядом с основным исполняемым файлом в папке `pluck` лежит скрипт `start.sh`. Лучше всего запускать приложение именно через него: он сам создаст ярлык в меню приложений (файл `.desktop`).

1. Откройте папку `pluck` в терминале (можно просто кликнуть правой кнопкой внутри папки и выбрать "Открыть в терминале").
2. Запустите Pluck:

```bash {linenos=false}
chmod +x start.sh
```

```bash {linenos=false}
./start.sh
```

После первого запуска программа появится в вашем меню приложений -- в дальнейшем ее можно будет открывать как обычную программу или через поиск в вашем лаунчере приложений.


## Первый запуск

При первом запуске нужно один раз докачать дополнительные компоненты, без которых приложение не сможет работать.

1. Перейдите на страницу **"Обновления"**:

![Pluck to update page button](@img//updates-button.avif)

2. Нажмите **"Обновить .NET"** и дождитесь, пока все скачается и распакуется.
3. После этого нажмите **"Обновить Lampac"** и тоже дождитесь завершения скачивания и распаковки.

![Two buttons on Update page: Update .NET and Update Lampac](@img//update-dot-net-and-lampac.avif)

{{< callout/note >}}
Прогресс и статус скачивания можно увидеть в окне **OUTPUT** ниже.
{{< /callout/note >}}

4. Когда все будет готово, **запустите сервер** или перезапустите приложение:

![Update page: Start Lampac server button](@img//start-server-button.avif)

==Готово -- теперь можно пользоваться Pluck!==
