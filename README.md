# Chat web

Разработка Angular переехала в [yxngxr1/chat → frontend/web](https://github.com/yxngxr1/chat/tree/main/frontend/web). Там же описана [генерация HTTP-клиента](https://github.com/yxngxr1/chat/blob/main/frontend/web/README.md) из общего снимка OpenAPI.

В этом репозитории сохранены история, прежние PR и команда генерации для старой версии.

### Generate
openapi-generator-cli generate -i openapi.yaml -g typescript-angular -o src/app/api
