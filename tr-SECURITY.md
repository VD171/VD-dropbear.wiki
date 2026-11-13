**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](in-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | Türkçe | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

<!--
  ======================================================================
   VD Dropbear  ::  standalone, configurable rooted SSH daemon
   A private SSH server for KernelSU/APatch/Magisk. No invasive ADB exposure.
   Security policy.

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

> **Languages:** [English](tr-SECURITY) · [العربية](tr-SECURITY) · [Čeština](tr-SECURITY) · [Deutsch](tr-SECURITY) · [Español](tr-SECURITY) · [فارسی](tr-SECURITY) · [Français](tr-SECURITY) · [हिन्दी](tr-SECURITY) · [Bahasa Indonesia](tr-SECURITY) · [Italiano](tr-SECURITY) · [日本語](tr-SECURITY) · [한국어](tr-SECURITY) · [Nederlands](tr-SECURITY) · [Polski](tr-SECURITY) · [Português](tr-SECURITY) · [Русский](tr-SECURITY) · [Svenska](tr-SECURITY) · [ไทย](tr-SECURITY) · Türkçe · [Українська](tr-SECURITY) · [Tiếng Việt](tr-SECURITY) · [中文](tr-SECURITY)

---

# Güvenlik Politikası

## Anlaşılması gereken tek şey

VD Dropbear bir SSH sunucusu başlatır ve **başarıyla kimlik doğrulayan her bağlantı bir root kabuğu
alır**. Dolayısıyla cihazınızın güvenliği, bu sunucunun yapılandırmasının ve kimlik bilgilerinin
güvenliğine eşittir. Lütfen:

- **Parolalar yerine genel anahtarları tercih edin.** Parolayla oturum açma varsayılan olarak kapalıdır.
- Parola kullanmanız gerekiyorsa güçlü bir parola kullanın. WebUI bir asgari değer dayatır ve yalnızca bir karma saklar.
- **Bağlantı noktasını kamuya açık internete açmayın.** Loopback'e veya güvenilir bir LAN'a bağlayın
  ya da bir VPN / tünel üzerinden erişin.
- **BFU takasını** anlayın: kilit açılmadan başlatmayı etkinleştirmek, host key'i ve kimlik bilgilerini
  cihaz kilidi açılmadan önce okunabilen device-encrypted depoya yerleştirir. Kilit açılışı öncesi SSH'ye
  ihtiyacınız yoksa kapalı bırakın.
- İhtiyacınız olmadıkça yönlendirmeyi kapalı tutun (varsayılan olarak kapalıdır).

## VD Dropbear yardımcı olmak için neler yapar

- Ağ tarayıcılarının tam sunucu ve sürümü parmak izleyememesi için nötr, bilgi vermeyen bir sürüm
  banner'ı.
- Varsayılan olarak credential-encrypted depoda kimlik bilgileri (yalnızca kilidi açtıktan sonra şifresi çözülür).
- Telemetri yok, kendine ait ağ çağrıları yok, analitik yok. Tamamen cihazınızda çalışır.

## Desteklenen sürümler

Güvenlik düzeltmeleri en son sürüme iner. Sunucu ikilisi upstream Dropbear'ı izler; upstream güvenlik
sürümleri, CI onları aldığı anda yeniden derlenir ve gönderilir.

## Bir güvenlik açığını bildirme

Lütfen güvenlik sorunlarını kamuya açık bir sorun olarak değil, özel olarak bildirin:

- **E-posta:** vd.priv8@pm.me
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)

Sürümü, bir açıklamayı ve (ideal olarak) bir yeniden üretim adımını ekleyin. Bir onay alacaksınız ve
sizinle bir düzeltme ve açıklama zaman çizelgesini koordine edeceğiz. Dropbear'ın kendisindeki güvenlik
açıkları için lütfen <https://matt.ucc.asn.au/dropbear/> adresinden upstream'e de bildirin.


<!-- doc-footer -->

---

> Bu belgeler Claude (Anthropic) ile oluşturulmuş olup VD171 tarafından yürütülmektedir. Düzeltmeler ve iyileştirmeler memnuniyetle karşılanır; bkz. [CONTRIBUTING.md](tr-CONTRIBUTING).
