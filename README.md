# 🔍 APK Analyzer Pro v4.0

**Har qanday zararli Android APK'ni** avtomatik kriminalistik tahlil qiluvchi dastur.
C&C serverlar, SMS/OTP o'g'irlash, obfuscatsiyalangan shifr kalitlari, xatti-harakatlar
(MITRE ATT&CK) va IOC'larni aniqlaydi hamda tahdid balini beradi.

> Bu ommaviy build **himoyalangan** (manba yashirilgan) va **bir martalik litsenziya kodi** talab qiladi.
> Har kod bilan **2 tagacha APK** tahlil qilinadi. Kodni muallifdan oling.

---

## Imkoniyatlar

| | |
|---|---|
| 🧩 **Ixtiyoriy APK** | Robust ZIP (anti-analiz hiylalarini chetlab), multidex, binar **AXML manifest** parseri |
| 🧠 **Xatti-harakat dvigateli** | SMS/OTP ushlash, NotificationListener, Accessibility, overlay-fishing, dropper, RAT... — ruxsatga bog'langan (kam yolg'on-pozitiv) |
| 🎯 **Aniq C2 aniqlash** | Standart/kutubxona URL'larini ajratadi, DGA/shubhali-TLD evristikasi bilan haqiqiy C2'ni topadi |
| 📊 **Tahdid bali + MITRE** | 0–100 ball, daraja (KRITIK/YUQORI/O'RTA/PAST) va MITRE ATT&CK xaritasi |
| 🔓 **Kampaniya imzolari** | Tanilgan kampaniya topilsa — aniq kalit/IOC (obfuscatsiyadan kalit tiklash) |
| 📦 **JSON / YARA / HTML** | Avtomatik IOC (JSON), YARA qoida, HTML hisobot (PDF uchun) |

---

## O'rnatish (platformaga qarab)

Dastur uchun **Python 3** va **cryptography** kutubxonasi kerak. Sertifikat tahlili uchun
`openssl` (ixtiyoriy, ko'p tizimlarda oldindan bor).

### 🐧 Linux (Ubuntu / Debian / Kali)

```bash
sudo apt update
sudo apt install -y python3 python3-pip git openssl
git clone <shu-repozitoriy> && cd apk-analyzer-pro
pip3 install -r requirements.txt          # yoki: pip3 install cryptography
python3 apk_analyzer_pro.py --version
```
> Agar `pip3` "externally-managed" xatosini bersa:
> `pip3 install -r requirements.txt --break-system-packages` yoki virtual muhit ishlating (pastga qarang).

### 🍎 macOS

```bash
# Homebrew bo'lmasa: https://brew.sh
brew install python git openssl
git clone <shu-repozitoriy> && cd apk-analyzer-pro
pip3 install -r requirements.txt
python3 apk_analyzer_pro.py --version
```

### 🪟 Windows (PowerShell)

1. Python 3'ni o'rnating: https://python.org/downloads (o'rnatishda **"Add python.exe to PATH"** ni belgilang).
2. PowerShell'da:
```powershell
git clone <shu-repozitoriy>; cd apk-analyzer-pro
pip install -r requirements.txt
python apk_analyzer_pro.py --version
```
> Windows'da `python3` o'rniga `python` ishlating. Ranglar to'g'ri ko'rinishi uchun **Windows Terminal** tavsiya etiladi.

### 🧪 Virtual muhit (barcha OS uchun, tavsiya etiladi)

```bash
python3 -m venv venv
# Linux/macOS:
source venv/bin/activate
# Windows:
venv\Scripts\activate

pip install -r requirements.txt
```

---

## Foydalanish

```bash
# To'liq tahlil (litsenziya kodi bilan):
python3 apk_analyzer_pro.py <ilova.apk> --license <KOD>

# + JSON/YARA/HTML eksport:
python3 apk_analyzer_pro.py <ilova.apk> --license <KOD> --all

# Kodni muhit-o'zgaruvchisi orqali ham berish mumkin:
#   Linux/macOS:
export AAP_LICENSE=<KOD>
#   Windows (PowerShell):
$env:AAP_LICENSE="<KOD>"
python3 apk_analyzer_pro.py <ilova.apk>
```

> Windows'da hamma joyda `python3` o'rniga `python` deб yozing.

Har litsenziya kodi **2 ta APK** va cheklangan muddatga amal qiladi. Limit tugagach yangi kod kerak —
**litsenziya kodi uchun muallifga murojaat qiling**.

---

## Namuna natijalar

`FORENSIC_testapkfor_work_interview_*` fayllari — real SMS-stealer troyanига qarshi
yaratilgan namuna hisobotlar (JSON / YARA / HTML). Natija: **85/100 KRITIK**.

## Talablar
- Python 3.x (build qaysi 3.x da yasalgan bo'lsa — pastdagi eslatmaga qarang)
- `cryptography`
- `openssl` (sertifikat tahlili uchun, ixtiyoriy)

---

*Faqat ta'lim va avtorizatsiyalangan kriminalistik maqsadlarda. Litsenziya kodi uchun muallifga murojaat qiling.*
