**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](in-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | Русский | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

---

<!--
  ======================================================================
   VD Dropbear  ::  standalone, configurable rooted SSH daemon
   A private SSH server for KernelSU/APatch/Magisk. No invasive ADB exposure.
   AI agents on your device.

   Copyright (C) 2026  VD171
   SPDX-License-Identifier: Apache-2.0

   Licensed under the Apache License, Version 2.0; you may obtain a copy at
   http://www.apache.org/licenses/LICENSE-2.0

   Site           : https://vd171.ru
   Site           : https://vd.priv8.ru
   Source         : https://github.com/VD171/VD-dropbear
   GitHub         : @VD171 https://github.com/VD171
   XDA-Developers : @VD171 https://xdaforums.com/m/vd171.4699873/
   XDA thread     : https://xdaforums.com/t/VD-Dropbear.4808524/
   Telegram       : @VD_Priv8 https://t.me/VD_Priv8
   Channel        : @Priv8_VD https://t.me/Priv8_VD
   Discord        : @VD.Priv8 https://discord.com/users/1296831918989639721
   E-mail         : vd.priv8@pm.me
  ======================================================================
-->

> **Languages:** [English](ru-AI-AGENTS) · [العربية](ru-AI-AGENTS) · [Čeština](ru-AI-AGENTS) · [Deutsch](ru-AI-AGENTS) · [Español](ru-AI-AGENTS) · [فارسی](ru-AI-AGENTS) · [Français](ru-AI-AGENTS) · [हिन्दी](ru-AI-AGENTS) · [Bahasa Indonesia](ru-AI-AGENTS) · [Italiano](ru-AI-AGENTS) · [日本語](ru-AI-AGENTS) · [한국어](ru-AI-AGENTS) · [Nederlands](ru-AI-AGENTS) · [Polski](ru-AI-AGENTS) · [Português](ru-AI-AGENTS) · Русский · [Svenska](ru-AI-AGENTS) · [ไทย](ru-AI-AGENTS) · [Türkçe](ru-AI-AGENTS) · [Українська](ru-AI-AGENTS) · [Tiếng Việt](ru-AI-AGENTS) · [中文](ru-AI-AGENTS)

---

# Агенты ИИ на вашем устройстве

Постоянно доступная точка SSH превращает ваш телефон в то, чем **автономный ИИ-агент может управлять
напрямую**. Любой агент, способный работать с шеллом или SSH-соединением (Claude Code, aider, скрипт
с LLM в цикле, ваша собственная автоматизация) получает настоящую root-сессию на устройстве по сети,
без USB-кабеля и без каких-либо самораскрывающихся флагов отладки ADB.

Эта страница развивает идею, представленную в README.

## Почему для агентов SSH, а не ADB

ADB сам себя выдаёт: `adb_enabled` и `development_settings_enabled` доступны для чтения всем,
соединение логируется, и нет поддерживаемого способа скрыть, что отладка включена (или была включена).
Агент, работающий через ADB, оставляет на устройстве этот след, который может прочитать любое
приложение или антифрод-SDK. VD Dropbear является приватной альтернативой: обычный вход по SSH, с учётными
данными, которые контролируете вы, и баннером, не раскрывающим ничего.

## Что может делать агент

В рамках одного соединения агент видит обычный Linux-подобный шелл и может:

- читать и редактировать файлы, менять настройки и управлять модулями, пакетами и службами;
- разбирать логи, выгружать артефакты и по запросу запускать диагностику или форензику;
- перемещать и синхронизировать файлы в обе стороны через `scp` / `sftp` / `rsync`: резервные копии, миграции, провижининг;
- управлять целым парком root-устройств из одного места, причём к каждому можно обратиться по собственному ключу.

Поскольку проект создан так, чтобы быть **дружелюбным к ИИ** (документированный файл конфигурации,
явный [контракт окружения](../../patches/README.md) времени выполнения, предсказуемые пути и статус в
виде обычного текста) агент может сам разобраться, как им пользоваться, без догадок.

## Как делать это безопасно

Это root, поэтому относитесь к нему как к root:

- выдайте агенту его **собственные учётные данные**, а не ваши личные, и направьте его на учётную запись с меньшими привилегиями (`shell`), если хотите ограничить его охват;
- ограничьте привязки сетями, которым вы доверяете: loopback или VPN вместо открытого Интернета
  (см. [Конфигурация](ru-CONFIGURATION));
- держите аутентификацию по паролю выключенной; ключ можно отозвать, и его никогда не вводят;
- вы можете отозвать ключ или остановить демон в любой момент из WebUI;
- помните, что соединение по умолчанию представляет собой полноценную root-сессию: давайте агенту ровно тот доступ, который ему нужен.

## Минимальная настройка

1. Сгенерируйте пару ключей специально для агента.
2. Добавьте его публичный ключ в WebUI (**Authorized keys**).
3. Выполните привязку только к loopback или вашему VPN, на нестандартном порту.
4. Укажите в SSH-конфигурации агента адрес устройства и дайте ему работать.


<!-- doc-footer -->

---

> Эта документация создана с помощью Claude (Anthropic) и поддерживается VD171. Исправления и улучшения приветствуются; см. [CONTRIBUTING.md](ru-CONTRIBUTING).
