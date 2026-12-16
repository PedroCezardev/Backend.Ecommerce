# Backend.Ecommerce — API da loja virtual

API do e-commerce full stack que desenvolvi entre julho e agosto de **2024**, a partir de um tutorial no YouTube. Usei o projeto para praticar uma API HTTP em Node.js, persistência em MongoDB, autenticação de clientes e upload de arquivos para duas aplicações React independentes.

A API centraliza o catálogo. O painel envia os dados dos produtos e a loja consulta esses mesmos registros para montar a vitrine e o carrinho.

## Repositórios do projeto

| Repositório | Responsabilidade |
| --- | --- |
| [Backend.Ecommerce](https://github.com/PedroCezardev/Backend.Ecommerce) | API Express e persistência, documentadas aqui. |
| [Frontend.Ecommerce](https://github.com/PedroCezardev/Frontend.Ecommerce) | Loja pública que consulta os produtos e usa os fluxos de conta e carrinho. |
| [Admin.Session](https://github.com/PedroCezardev/Admin.Session) | Painel que envia imagens, cadastra, lista e remove produtos. |

## Tecnologias e arquitetura

**Node.js**, **Express 4**, **MongoDB**, **Mongoose 8**, **Multer**, **JWT**, **bcrypt** e **Stripe Checkout** como experimento de integração.

```mermaid
flowchart LR
    Loja["Loja React"] -->|"Catálogo e carrinho"| API["API Express"]
    Painel["Painel React"] -->|"Produtos e imagens"| API
    API -->|"Mongoose"| Banco[("MongoDB")]
    API -->|"Multer"| Uploads["Imagens no disco"]
    API -->|"Checkout experimental"| Stripe["Stripe"]
```

| Arquivo ou diretório | Responsabilidade |
| --- | --- |
| [app.js](app.js) | Inicializa o Express e reúne as rotas, o middleware de autenticação, o upload e o experimento de checkout. |
| [config/db.js](config/db.js) | Abre a conexão no Mongoose. |
| `config/index.js` | Fornece a porta, o host usado nas URLs de imagens e a configuração do banco. |
| [src/models/Product.js](src/models/Product.js) | Define os campos do produto, como ID numérico, nome, categoria, imagem e preços. |
| [src/models/User.js](src/models/User.js) | Define a conta do cliente e o carrinho, que associa IDs de produtos às quantidades. |
| [upload/images](upload/images) | Guarda imagens no disco e alimenta a rota estática `/images`. |

O painel envia a imagem primeiro, recebe uma URL e a inclui no cadastro do produto. O MongoDB guarda o registro com a URL. Depois, a loja lê a lista de produtos e carrega as imagens diretamente pela API.

## Endpoints

As rotas locais usam a base `http://localhost:4000`.

| Método e rota | Comportamento |
| --- | --- |
| `GET /ping` | Retorna `pong` e confirma que o servidor HTTP está respondendo. |
| `GET /allproducts` | Lista os produtos salvos. |
| `GET /newcollections` | Retorna um recorte de até oito produtos para a vitrine. |
| `GET /popularInWomen` | Retorna até quatro produtos da categoria `women`. |
| `POST /upload` | Recebe a imagem em `multipart/form-data` no campo `product` e devolve `image_url`. |
| `GET /images/:arquivo` | Serve um arquivo salvo em `upload/images`. |
| `POST /addproduct` | Registra `name`, `category`, `image`, `new_price` e `old_price`. |
| `POST /removeproduct` | Exclui um produto pelo campo `id`. |
| `POST /signup` | Recebe `username`, `email` e `password`, cria a conta com hash de senha e devolve um JWT. |
| `POST /login` | Rota protótipo que recebe `email` e `password` e tenta validar a conta. |
| `POST /getcart` | Busca o carrinho associado ao cliente. |
| `POST /addtocart`, `POST /removeItemCart` | Incrementam ou decrementam a quantidade do `itemId` enviado. |
| `POST /checkout` | Experimento que recebe `items` e solicita uma sessão ao Stripe Checkout. |
| `GET /complete`, `GET /cancel` | Rotas de retorno do experimento de checkout. |

As três rotas de carrinho esperam um JWT no cabeçalho `auth-token`. No painel original, cadastro, upload e remoção foram desenvolvidos como operações de um protótipo para uso local.

## Rodar localmente

Use Node.js, npm e um banco MongoDB dedicado a testes. Inicie o MongoDB na porta 27017 ou use uma instância isolada de desenvolvimento. [Instalação do MongoDB Community](https://www.mongodb.com/docs/manual/administration/install-community/)

```bash
git clone https://github.com/PedroCezardev/Backend.Ecommerce.git
cd Backend.Ecommerce
npm ci
```

Crie um arquivo `.env` local na raiz do backend com estes valores de exemplo.

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/ecommerce_portfolio
BASE_URL=http://localhost:4000
```

O código original monta a conexão em `config/index.js`. Para usar o banco de teste, ajuste o arquivo **na sua cópia local** para carregar a URI do `.env`.

```js
require("dotenv").config();

const dbUri = process.env.MONGODB_URI;
if (!dbUri) {
  throw new Error("Defina MONGODB_URI no .env local.");
}

module.exports = {
  serverConfig: { port: 4000, hostname: "localhost" },
  dbConfig: { dbUri },
};
```

Em `app.js`, configure a escuta local passando `"127.0.0.1"` como segundo argumento de `app.listen` e mantendo o callback como terceiro argumento. Preserve a porta 4000 para que os dois frontends encontrem a API e as imagens.

A demonstração do catálogo funciona com o MongoDB de teste. Se quiser explorar também o endpoint experimental de checkout, configure `STRIPE_SECRET_KEY` no `.env` com uma chave de sandbox. Mantenha as chaves e URIs com credenciais fora do Git. [Chaves de teste do Stripe](https://docs.stripe.com/keys)

```bash
npm run start
```

O comando inicia a API com Nodemon. Em outro terminal, verifique o servidor e a consulta ao banco.

```bash
curl http://localhost:4000/ping
curl http://localhost:4000/allproducts
```

A primeira resposta deve ser `pong`. Em um banco vazio, a segunda deve ser `[]`. Para ver o fluxo completo, cadastre um produto no [painel administrativo](https://github.com/PedroCezardev/Admin.Session#rodar-localmente) e abra a categoria correspondente na [loja](https://github.com/PedroCezardev/Frontend.Ecommerce#rodar-localmente).

## Limites e evolução

A demonstração cobre o catálogo, o upload local e a integração entre as aplicações. O login de clientes tem uma limitação de implementação na verificação de senha e as operações de gestão do protótipo carecem de autenticação administrativa. Use dados fictícios e um ambiente isolado. A persistência é via Mongoose e MongoDB. O script histórico `migrate-deploy` e a configuração Vercel do repositório estão fora do fluxo local acima.

Na evolução para o Template E-commerce, a API está sendo reestruturada em módulos NestJS e a loja encaminha o carrinho para o WhatsApp.
