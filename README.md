# ReFusion

**[English](#why-refusion-exists) · [Українською](#українською)**

Parametric 3D CAD for modeling and 3D printing, built from scratch in the image of Autodesk Fusion: light, ready to work with AI agents, and with no cloud of its own.

**[Open in Chrome](https://refusion.web.app/app/)** · [Downloads](../../releases) · [What it can do](https://refusion.web.app/readme.en.html) · [What's new](https://refusion.web.app/history.en.html) · [Privacy](https://refusion.web.app/privacy.html#en)

![An assembly in ReFusion](https://refusion.web.app/docs/img/assembly.jpg)

## Why ReFusion exists

Fusion is a powerful tool, and its way of working is worth keeping. But for everyday modeling and printing, five things got in the way:

- **It is too heavy for slow computers.** A simple part should not need a powerful machine.
- **It has no Linux version.**
- **It has no Ukrainian interface.**
- **It lacks tools for real work with AI agents**, where an agent sees the model, changes it, and a person checks the result.
- **It brings one more cloud**, when you already have others.

So ReFusion appeared: familiar to anyone who knows Fusion, but written anew.

## What it does differently

- **Its own core, from scratch.** The geometry kernel, constraint solver, interface and file formats are written in Rust without third-party libraries. No Fusion code is used: only the approach is similar – sketches, a history you can edit at any step, components and joints, the same mouse navigation.
- **In Ukrainian and English.** Menus, dialogs, hints and error messages; the language is switched in the program.
- **Light.** The whole program is a single web page of about 9 MB or a small application. It opens right in Chrome, with nothing to install.
- **Mac, Windows, Linux and the browser** – one program with the same features at its core.
- **An agent inside the program.** Talk to Claude next to the model: point at a face or an edge with a mark, set conditions such as "do not touch this", and accept or reject the changes as a whole. You need your own Anthropic API key; without an agent everything works too.
- **Your own agent through MCP.** Claude Code and other MCP clients can work with the open design, only with your permission: the desktop application accepts them on your computer, and the browser version connects them through a relay (**Discuss → Connect an Agent**).
- **Your own tools.** Describe an operation in words, and the agent builds it as a tool with fields that you can run again, edit and share. For example, [Body Wrap](https://github.com/EugeneTurkulevich/refusion-releases/releases/latest/download/Body_Wrap.rftool) makes a closed shell around any body with a set gap and wall thickness: download the file and add it with **MY TOOLS → Import Tool…**.
- **The cloud you already have.** Documents can be kept on your Google Drive, and the program sees only its own files there. It is available in the applications and on the website; the downloaded browser page works with files only. On Windows and Linux it has not yet been tried with real Google. Signing in is optional: files on your computer are enough.
- **Ready for 3D printing.** Print Check finds thin walls, overhangs and open meshes; there are tools for plastic enclosures (screw bosses, lips and grooves, snap fits) and mesh repair. Projects are saved as `.3mf`, which slicers read; STEP, STL and other formats are supported.

![The agent asks a question on the model](https://refusion.web.app/docs/img/agent.jpg)

## Good to know

- This repository holds **ready-to-run builds only**; there is no source code here.
- ReFusion is young. It does not replace all of Fusion: there is no CAM, simulation, electronics or drawings.
- The applications are not signed with a paid certificate, so on first launch the system will warn you. [How to open them](https://refusion.web.app/readme.en.html).

---

# Українською

Параметричний 3D CAD для моделювання й 3D-друку, розроблений з нуля за образом Autodesk Fusion: легкий, готовий до роботи з ШІ-агентами й без власної хмари.

**[Відкрити в Chrome](https://refusion.web.app/app/)** · [Завантажити](../../releases) · [Опис](https://refusion.web.app/readme.html) · [Що нового](https://refusion.web.app/history.html) · [Приватність](https://refusion.web.app/privacy.html)

![Інтерфейс українською: агент питає, яке ребро заокруглити](https://refusion.web.app/docs/img/agent-uk.jpg)

## Чому зʼявився ReFusion

Fusion – потужний інструмент, і його спосіб роботи вартий того, щоб його зберегти. Але для щоденного моделювання й друку заважали пʼять речей:

- **Він надважкий для повільних компʼютерів.** Проста деталь не повинна вимагати потужної машини.
- **Його немає для Linux.**
- **У ньому немає українського інтерфейсу.**
- **У ньому бракує інструментів для повноцінної роботи з ШІ-агентами**, коли агент бачить модель, змінює її, а людина перевіряє результат.
- **Він додає ще одну хмару**, хоча у вас уже є інші.

Саме тому зʼявився ReFusion: звичний для тих, хто знає Fusion, але написаний заново.

## Що в ньому інакше

- **Власне ядро з нуля.** Геометричне ядро, розвʼязувач обмежень, інтерфейс і формати файлів написано на Rust без сторонніх бібліотек. Коду Fusion тут немає, подібний лише підхід: ескізи, історія, у якій можна змінити будь-який крок, компоненти й зʼєднання, та сама навігація мишею.
- **Українською й англійською.** Меню, вікна, підказки й повідомлення про помилки; мова перемикається в самій програмі.
- **Легкий.** Уся програма – одна вебсторінка приблизно на 9 МБ або невеликий застосунок. Відкривається просто в Chrome, без встановлення.
- **Mac, Windows, Linux і браузер** – одна програма зі спільною основою.
- **Агент просто в програмі.** Розмовляйте з Claude поруч із моделлю: покажіть грань чи ребро позначкою, поставте умову на зразок «цього не чіпати», а зміни прийміть або відхиліть цілком. Потрібен власний ключ Anthropic API; без агента все теж працює.
- **Власний агент через MCP.** Claude Code та інші клієнти MCP можуть працювати з відкритою моделлю лише з вашого дозволу: застосунок приймає їх на вашому компʼютері, а версія в браузері – крізь посередника (**Обговорити → Зʼєднати агента**).
- **Власні інструменти.** Опишіть операцію словами, і агент складе з неї інструмент із полями, який можна запускати знову, змінювати й передавати іншим. Наприклад, [Body Wrap](https://github.com/EugeneTurkulevich/refusion-releases/releases/latest/download/Body_Wrap.rftool) робить замкнену обгортку навколо будь-якого тіла із заданими зазором і товщиною стінок: завантажте файл і додайте його через **МОЇ ІНСТРУМЕНТИ → Імпортувати інструмент…**.
- **Хмара, яка у вас уже є.** Документи можна тримати на своєму Google Drive, і програма бачить там лише власні файли. Це є в застосунках і на сайті; завантажена сторінка для браузера працює лише з файлами. У Windows і Linux це ще не пробували зі справжнім Google. Вхід необовʼязковий: досить і файлів на компʼютері.
- **Готовий до 3D-друку.** Print Check знаходить тонкі стінки, нависання й незамкнені сітки; є інструменти для пластикових корпусів (бобишки під гвинти, гребінь і паз, защіпки) та ремонт сіток. Проєкт зберігається у `.3mf`, який читають слайсери; підтримуються STEP, STL та інші формати.

## Варто знати

- Тут лежать **лише готові версії**, вихідного коду немає.
- ReFusion ще молодий. Усього Fusion він не замінює: немає CAM, симуляції, електроніки й креслеників.
- Застосунки не підписано платним сертифікатом, тож під час першого запуску система попередить. [Як їх відкрити](https://refusion.web.app/readme.html).

---

Autodesk and Fusion are trademarks of Autodesk, Inc.; ReFusion is not affiliated with it. All rights reserved. · Autodesk і Fusion – торгові марки Autodesk, Inc.; ReFusion із нею не повʼязаний. Усі права застережено.
