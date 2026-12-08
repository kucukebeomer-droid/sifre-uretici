# Şifre Üretici & Kasa API

Node.js ve Express ile geliştirilmiş, arayüz destekli bir şifre üretici ve şifre kasası REST API projesidir.

## Özellikler
- Özelleştirilebilir şifre üretimi (uzunluk, büyük/küçük harf, rakam, sembol)
- Şifre güç seviyesi analizi (Zayıf / Orta / Güçlü)
- Şifre kasası için tam CRUD desteği (POST, GET, PUT, DELETE)
- Güç seviyesine ve anahtar kelimeye göre filtreleme (?strength=Güçlü&keyword=insta)
- İstek özet raporu (GET /passwords/summary)
- Her isteği konsola ve logs/requests.log dosyasına yazan Logger middleware

## Kurulum ve Çalıştırma
- `npm install`
- `npm start`
Tarayıcıdan http://localhost:3000 adresine gidebilirsiniz.

## API Endpoint Listesi
| Method | Adres | Açıklama |
|---|---|---|
| GET | /passwords | Tüm kayıtlı şifreleri listeler |
| GET | /passwords/summary | Güç seviyesine göre özet rapor döner |
| GET | /passwords/:id | Tek bir kaydın detayını döner |
| POST | /passwords | Yeni şifre kaydı ekler |
| PUT | /passwords/:id | Mevcut kaydı günceller |
| DELETE | /passwords/:id | Kaydı siler |
