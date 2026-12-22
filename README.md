# Cadastro de Usuários | Front-end React

Interface de estudo para praticar formulários, navegação e integração com uma API de usuários. Este repositório contém o front-end, não o banco de dados nem o servidor.

| Tela | Fluxo implementado |
| --- | --- |
| `/` | Envia nome, idade e e-mail via `POST /usuarios`. |
| `/lista-de-usuarios` | Lista registros via `GET /usuarios`; exclui via `DELETE /usuarios/{id}` e atualiza a lista após o pedido. |

O código não oferece edição nem autenticação. A tela de cadastro não exibe confirmação ao usuário nesta versão.

## Tecnologias e execução

React 19, Vite 7, React Router, styled-components e Axios. Em ambiente Node.js 22.12+ com npm:

```bash
npm ci
npm run dev
```

Abra o endereço que o Vite mostrar. A [demonstração da interface](https://project-cadastro-de-usuarios.vercel.app) não comprova o funcionamento do cadastro.

**Limitação da versão atual:** a URL em [src/services/api.js](src/services/api.js) aponta para o painel da Vercel, não para um endpoint JSON. É possível abrir a interface, mas cadastrar, listar e excluir exigem uma URL pública de API compatível ou uma API local, configurada no cliente. Use dados fictícios de teste.

**Licença:** consulte o [arquivo do projeto](LICENSE).

## Projeto relacionado

[API Node.js e banco de dados](https://github.com/diegovieiradv/cadastro-usuarios-api). A integração publicada não foi validada de ponta a ponta; use ambiente de teste e dados fictícios.
