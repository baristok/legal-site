# legal-site

https://legal.baristok.com sitesinin kaynağı: Hermes'in Google OAuth uygulaması için ana sayfa, gizlilik politikası ve kullanım koşulları.

- `site/`: sayfaların kendisi (`/`, `/privacy/`, `/terms/`).
- `docker-compose.yml`: Coolify'daki servisin compose dosyası (Hermes → production → legal-site). Sayfalar bu dosyanın içine gömülü.

Bir sayfa değişince `docker-compose.yml` yeniden üretilip Coolify'a gönderilir ve servis yeniden başlatılır.
