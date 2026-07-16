# AIDA — Genomika studiyasi 🧬

**AIDA** — genetika va bioinformatika uchun native desktop ilova (macOS · Windows · Linux).
Sekvensiya tahlili, populyatsiya genetikasi, GWAS, SSR marker–trait assotsiatsiyasi,
RIL ANOVA/RPC tahlili, Claude orqali tushuntirish va professional hisobot eksporti —
bitta ilovada.

> ⚠️ Faqat ma'lumot uchun. Tashxis qo'ymaydi. Klinik/ilmiy qaror mutaxassis bilan.

Bu repozitoriy **rasmiy relizlar** (yuklab olish) va **fikr-mulohaza / xatolik xabarlari**
(Issues) uchun. Ilovaning manba kodi alohida saqlanadi.

---

## ⬇️ Yuklab olish

Eng so'nggi versiyani **[Releases](../../releases/latest)** bo'limidan yuklang:

| Platforma | Fayl |
|-----------|------|
| 🍎 macOS | `AIDA-macOS.zip` → ochib `AIDA.app` ni `/Applications` ga ko'chiring |
| 🪟 Windows | `AIDA-Windows.zip` → ochib `AIDA.exe` ni ishga tushiring |
| 🐧 Linux | `AIDA-Linux.zip` → ochib `AIDA` ni ishga tushiring |

macOS'da "ochib bo'lmadi" desa: **o'ng tugma → Open**, yoki
`xattr -cr AIDA.app`. Ilova imzolanmagan (Apple Developer sertifikatisiz).

Ilova ichida **avto-update** bor — yangi versiya chiqsa o'zi xabar beradi.

---

## 🧩 Modullar

1. **Sekvensiya** — DNK/RNK tahlili, oqsil, ORF, restriksiya, primer sifati
2. **Populyatsiya** — Hardy-Weinberg, geterozigotlik, Punnett, irsiyat, Fst/LD
3. **Genomika** — GWAS assotsiatsiya, Manhattan/QQ, Bonferroni, PRS
4. **Assotsiatsiya** — SSR marker–trait xaritalash (QC/PIC, kinship, MTA, FDR)
5. **ANOVA / RPC** — RIL bir tomonlama ANOVA, LSD, ahamiyat harflari, tasnif
6. **Tushuntirish** — Claude orqali izoh, fayl yuklash, variant qidirish
7. **Hisobot** — Excel · PDF · Word eksport

Grafiklar interaktiv: kursor bilan surish (pan), g'ildirak bilan zoom, alohida saqlash.

---

## 🐛 Xatolik yoki 💡 taklif

- **[Yangi Issue oching](../../issues/new/choose)** — xatolik (bug) yoki fikr/taklif (feedback) uchun tayyor shablonlar bor.
- Xatolik uchun: qaysi modul, operatsion tizim va qadamlarni yozing.
