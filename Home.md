Welcome to the shoppvel wiki!

## Criar o banco

Criar um arquivo vazio, pode ser no bloco de notas, com o nome **shoppvel.sqlite** na pasta `storage`

## Criando as migrations

    php artisan make:migration create_categorias_table --create=categorias

### Executando as migrações

    php artisan migrate:install
    php artisan migrate

## Criando os modelos

 php artisan make:model Models\\Categoria

## Variáveis compartilhadas em todas as visões

Para ter variáveis que são compartilhadas em todas as visões crie injete-as pela função `__construct` da classe `Controller.php`.

    public function __construct() {
        $categorias = \Shoppvel\Models\Categoria::all();

        View::share ( 'categorias', $categorias );
    }

## PagSeguro

Documentação auxiliando o entendimento da integração com o serviço [[PagSeguro]].