# 📚 Wiki de Repositórios do GitHub com React

Projeto do Módulo 2 da Formação React Developer da DIO. A aplicação permite buscar repositórios pelo formato `usuario/repositorio` e montar uma lista para consulta.

O projeto foi desenvolvido a partir do código-base da aula, em um fork. A remoção dos itens usa `filter()` para atualizar a lista pelo ID de cada repositório.

## Demonstração

![Wiki em funcionamento com uma lista de repositórios e links para abrir ou remover cada item](./docs/wiki-repositorios.png)

## Funcionalidades

- Buscar um repositório pelo nome completo, como `brunomfs/git-find-react`.
- Adicionar o resultado à lista e evitar itens duplicados.
- Abrir o repositório no GitHub.
- Remover itens da lista sem excluir o repositório no GitHub.

## Tecnologias

- **React** e **JavaScript** para os componentes e o estado da lista.
- **styled-components** para os estilos.
- **Axios** para consultar a API do GitHub.
- **Create React App** para os scripts de desenvolvimento e build.

## Como rodar

Com Node.js e npm instalados, rode na pasta do projeto.

```bash
npm ci
npm start
```

Abra `http://localhost:3000` no navegador. Para gerar um build de produção, use `npm run build`.

## Estrutura do projeto

| Caminho | Responsabilidade |
| --- | --- |
| `src/pages/App.js` | Busca, estado da lista e remoção dos repositórios. |
| `src/components/ItemRepo/` | Exibição de cada repositório e ações da lista. |
| `src/services/api.js` | Configuração do Axios para acessar o GitHub. |
