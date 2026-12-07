# CLAUDE.md — biletbulur.com

Bu dosya, bu depoda çalışan Claude Code oturumları içindir. Kısa ve net yanıt ver; gereksiz açıklama yapma.

## Proje

**biletbulur.com** — tek çatı altında 8 dikey servis sunan bilet/rezervasyon platformu.

### Dikey servisler (8)

Yılbaşı itibarıyla **yalnızca Uçak Bileti aktiftir**. Kalan 7 dikey **kapalı / "yakında"** durumundadır.

| Dikey | Durum |
|-------|-------|
| Uçak Bileti | **Aktif** |
| Diğer 7 dikey | Kapalı / Yakında |

- Kapalı dikeyler UI'da "yakında" olarak görünür; bunlara ait satın alma/ödeme akışları **canlı değildir**.
- Bir dikeyi "aç" diye bir istek gelmeden kapalı dikeyleri canlıya alma.
- Değişiklik yaparken etkinin yalnızca ilgili dikeyle sınırlı kaldığını doğrula; aktif Uçak Bileti akışını bozma.

## Ödeme & Biletleme

Üç ödeme sağlayıcısı / akışı vardır:

- **TKPay**
- **iyzico**
- **Garanti POS**

### Kritik kurallar (ödeme ve biletleme)

1. **Kart ve taksit ekranı sağlayıcıda alınır.** Kart verisi (PAN, CVV, son kullanma) ve taksit seçim ekranı sağlayıcı tarafında toplanır — bizim tarafta kart verisi tutulmaz/işlenmez.
2. **BIN lookup yapılmıyor.** Kart BIN sorgusu/çözümlemesi bizim tarafta yapılmaz; taksit/banka tespiti sağlayıcıya aittir. BIN lookup ekleme.
3. **Idempotency korunmalı.** Ödeme ve biletleme çağrıları idempotent olmalı; aynı isteğin tekrarı çift çekim/çift bilet üretmemeli. Mevcut idempotency anahtarı/mekanizmasını kaldırma veya zayıflatma.
4. **Timeout / void koruması korunmalı.** Sağlayıcıdan yanıt gelmeyen (timeout) ödemelerde void/iade/geri-alma koruması çalışır durumda kalmalı; bu koruma olmadan bilet kesilmemeli.
5. **PII log maskelemesi korunmalı.** TCKN, pasaport no vb. kişisel veriler loglarda **maskelenir**. Mevcut maskelemeyi kaldırma, log seviyesini düşürerek maskelenmemiş PII sızdırma.

## Ortam

- **Google Cloud VM** üzerinde çalışır.
- Üretim/ödeme ile ilgili işlemlerde ortamın canlı olabileceğini varsay; gerçek POS/ödeme sağlayıcılarına yan etkili çağrı yapmadan önce dur ve onay al.

## Çalışma kuralları (her değişiklikte)

1. **Önce analiz:** Kod değiştirmeden önce ilgili akışı (dikey + ödeme/biletleme adımları) oku ve analiz et. Idempotency, timeout/void ve PII maskeleme noktalarını tespit et.
2. **Koruma:** Ödeme ve biletlemede idempotency, timeout/void koruması ve PII (TCKN, pasaport vb.) log maskelemesini **her zaman koru**.
3. **Değişiklik sonrası rapor — madde madde:**
   - Değişen dosyalar
   - Çalıştırılan testler (ve sonuçları)
   - Kalan manuel adımlar
