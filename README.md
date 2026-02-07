# 🤖 Aiogram Universal Telegram Bot (v3+)

Bu loyiha **aiogram 3+** asosida yozilgan **universal, kengaytiriladigan
va production'ga tayyor Telegram bot structure** hisoblanadi.\
Yangi boshlovchi uchun ham, katta bot qilmoqchi bo'lganlar uchun ham
mos.

------------------------------------------------------------------------

## 🚀 Texnologiyalar

-   Python 3.10+
-   Aiogram 3+
-   AsyncIO
-   FSM (Finite State Machine)
-   PostgreSQL / SQLite
-   SQLAlchemy (ixtiyoriy)

------------------------------------------------------------------------

## 📁 Project Structure

    bot/
    ├── app/
    │   ├── __init__.py
    │   ├── main.py
    │   ├── config.py
    │   ├── handlers/
    │   ├── keyboards/
    │   ├── middlewares/
    │   ├── filters/
    │   ├── services/
    │   ├── database/
    │   └── states/
    ├── .env
    ├── .env.example
    ├── requirements.txt
    └── README.md

------------------------------------------------------------------------

## ⚙️ O'rnatish

``` bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

------------------------------------------------------------------------

## ▶️ Botni ishga tushirish

``` bash
python app/main.py
```

------------------------------------------------------------------------

## 🧠 Asosiy qoidalar

-   Handlerlar faqat javob qaytaradi
-   Logika `services/` da bo'ladi
-   Tugmalar `keyboards/` da bo'ladi
-   Token `.env` da saqlanadi

------------------------------------------------------------------------

## 👨‍💻 Muallif

Kamoliddin\
Python Backend & Telegram Bot Developer 🚀