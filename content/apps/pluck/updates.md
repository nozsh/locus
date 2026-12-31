---
# draft: true
weight: 20
# url: "" # slug
title: "♻️ Обновления"
description: "Как работают обновления."
summary: "Как работают обновления."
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
- Проверка новых версий работает для Pluck, Lampac и .NET.
- Для .NET и Lampac хранятся 3 последние версии с возможностью отката, 4-я удаляется автоматически.
- `init.conf` обновляется отдельно в разделе «Конфиг», без автопроверки. Скачивание сотрет ваши ручные правки.
{{% /tldr %}}

---

**Обновления и откат версий.**

Pluck умеет проверять наличие новых версий для себя, Lampac и .NET -- обновляется все на странице «Обновления».

Для .NET и Lampac приложение хранит три последние версии. Если после обновления что-то перестало работать, всегда можно откатиться на предыдущую. При появлении четвертой версии самая старая удаляется сама -- чистить ничего вручную не нужно.

**Актуальный `init.conf`.**

В разделе «Конфиг» есть кнопка «Скачать актуальный init.conf».

Этот файл может обновляться отдельно, даже если новой версии самого приложения еще не выходило -- поэтому время от времени его тоже имеет смысл обновлять. Автоматической проверки актуальности для `init.conf` нет, так что нажимать кнопку нужно вручную.

{{< callout/warn >}}
Если вы вносили свои изменения в `init.conf`, скачивание актуальной версии их сотрет. Если правили конфиг под себя, сохраните нужные настройки отдельно перед обновлением.
{{< /callout/warn >}}
