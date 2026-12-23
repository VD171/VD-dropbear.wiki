**Languages:** [English](CONTRIBUTING) | العربية | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

---

<!--
  ======================================================================
   VD Dropbear  ::  standalone, configurable rooted SSH daemon
   A private SSH server for KernelSU/APatch/Magisk. No invasive ADB exposure.
   Contributing guide.

   Copyright (C) 2026  VD171
   SPDX-License-Identifier: Apache-2.0

   Licensed under the Apache License, Version 2.0; you may obtain a copy at
   http://www.apache.org/licenses/LICENSE-2.0

   Site           : https://vd171.ru
   Site           : https://vd.priv8.ru
   Site           : https://vd171.github.io/VD-Modules/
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


# المساهمة في VD Dropbear

شكراً لاهتمامك. هذا مشروع صغير حسّاس أمنياً (فهو يمنح صلاحية الجذر)، لذا تُراجَع التغييرات مع وضع ذلك
في الحسبان.

## بنية المستودع

```
module/     the installable KernelSU / APatch / Magisk module (scripts, WebUI, config, installer)
patches/    the patch set applied on top of upstream Dropbear (the only changes to the SSH server)
src/        where CI unpacks upstream Dropbear to build (not committed)
scripts/    build and maintenance helpers
.github/    CI workflows and issue/PR templates
docs/       documentation (mirrored to the wiki)
```

## البناء

يُبنى الملف الثنائي من **[mkj/dropbear](https://github.com/mkj/dropbear) الأصلي** بالإضافة إلى
التصحيحات الموجودة في `patches/`، ويُودَع تحت `module/bin/`، ويعيد الـ CI بناءه فقط لإثبات قابلية
إعادة الإنتاج. وللبناء محلياً تحتاج إلى Android NDK:

```sh
scripts/build.sh            # fetches the tracked upstream, applies patches, builds all four ABIs
```

مجموعة التصحيحات مُصمَّمة عمداً لتكون بالحد الأدنى وقابلة للتدقيق: سلسلة هوية محايدة/قابلة للضبط،
ومسارات تُحدَّد عبر الإعدادات لـ `authorized_keys` وملف كلمة المرور، وتصحيح للدليل الرئيسي للجلسة
وصدفة الدخول. من فضلك أبقِ التصحيحات الجديدة صغيرة وموثَّقة ومبرَّرة في الـ PR.

## طلبات الدمج

- تغيير منطقي واحد لكل PR؛ واوصف الدافع والأثر الأمني.
- التزم بأسلوب الصدفة القائم (POSIX `sh` / Android `mksh`؛ دون bashisms).
- كل ملف يحمل ترويسة SPDX قصيرة. أبقِها.
- حدّث [`CHANGELOG.md`](https://github.com/VD171/VD-dropbear/blob/main/CHANGELOG.md) تحت `[Unreleased]` عند أي تغيير حقيقي يراه المستخدم.
- بتقديمك PR فإنك توافق على ترخيص مساهمتك بموجب رخصة [Apache-2.0](https://github.com/VD171/VD-dropbear/blob/main/LICENSE) الخاصة بالمشروع.

## الترجمات

يُصان ملف README والوثائق بعدة لغات (`README.<lang>.md`). الإنجليزية هي المصدر الموثوق؛ والترجمات
تتبعها. إذا حسّنت ترجمة أو أضفت لغة، فأبقِ البنية ومراسي الأقسام مطابقة للنسخة الإنجليزية.

## الإبلاغ عن العلل والمشكلات الأمنية

استخدم قوالب المشكلات للعلل وطلبات الميزات. وبالنسبة لأي شيء قد يُعرّض جهازاً للخطر، اتّبع
[`SECURITY.md`](ar-SECURITY) وأبلِغ بسرّية بدلاً من فتح مشكلة علنية.

<!-- doc-footer -->

---

> _تم إنشاء هذا التوثيق باستخدام Claude (Anthropic) ويتولى صيانته VD171. التصحيحات والتحسينات مرحّب بها، راجع [CONTRIBUTING.md](ar-CONTRIBUTING)._
