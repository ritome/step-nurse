# Step Nurse

新入看護職員の教育・振り返りをサポートするLaravelアプリです。

## 開発環境
- Laravel 10/11/12
- Sail (Docker)
- MySQL
- Tailwind CSS

## セットアップ手順
```bash
composer install
npm install && npm run build
cp .env.example .env
./vendor/bin/sail up -d
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate
