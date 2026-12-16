# API de gestão esportiva

API REST em **PHP 8.2+ e Laravel 11** para organizar modalidades esportivas, treinadores, competidores e locais. O projeto usa Eloquent para persistência e retorna dados em JSON.

[Rotas da API](routes/api.php) · [Controlador de modalidades](app/Http/Controllers/SportController.php) · [Migrações](database/migrations)

## Recursos

| Caminho | Recurso |
| --- | --- |
| `/api/sports` | Modalidades esportivas |
| `/api/trainers` | Treinadores |
| `/api/competitor` | Competidores |
| `/api/location` | Locais |

As rotas seguem o padrão `apiResource` do Laravel. Use GET e POST na coleção. Para consultar, alterar ou excluir um registro, acrescente o identificador à rota e use GET, PUT/PATCH ou DELETE.

## Execução local

Instale PHP, Composer e o driver PHP do banco que pretende usar. Na raiz do repositório, prepare a aplicação em um terminal Bash.

~~~bash
git clone https://github.com/mateusoliiveiira/api-trabalho.git
cd api-trabalho
# Em uma cópia nova, prepare um ambiente de desenvolvimento local.
if [ ! -e .env ]; then
  cat > .env <<'ENV'
APP_NAME=Esportes
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000
DB_CONNECTION=sqlite
SESSION_DRIVER=file
CACHE_STORE=file
QUEUE_CONNECTION=sync
ENV
fi
touch database/database.sqlite
composer install
php artisan key:generate
~~~

O exemplo usa SQLite e requer a extensão PDO SQLite. Se preferir outro banco local, ajuste a conexão no arquivo `.env` antes de migrar. Em seguida, aplique as migrações e confira as rotas antes de iniciar o servidor.

~~~bash
php artisan migrate
php artisan route:list --path=api
php artisan serve
~~~

## Exemplo de uso

Para cadastrar uma modalidade no servidor local, envie um nome de até 255 caracteres. A categoria é opcional.

~~~bash
curl -i -X POST http://127.0.0.1:8000/api/sports \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{"name":"Vôlei","category":"Coletivo"}'
~~~

A criação deve retornar HTTP 201 e o registro em JSON. Para consultar os dados, use o identificador retornado no cadastro no lugar de 1.

~~~bash
curl -i -H 'Accept: application/json' http://127.0.0.1:8000/api/sports
curl -i -H 'Accept: application/json' http://127.0.0.1:8000/api/sports/1
~~~

Se o identificador não existir, o controlador retorna HTTP 404. Para conferir a validação, repita o POST sem o campo `name` e verifique o erro de campo obrigatório.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
