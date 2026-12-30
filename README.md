# Takes pelo Mundo — edição de teste

Versão de teste para GitHub Pages do portal de viagens Takes pelo Mundo.

## Testar

Abra o site, clique em **Painel**, cadastre ou edite uma viagem, um afiliado ou serviço, envie fotos e clique em **Salvar alterações**. A aba **Ver site** exibe as mudanças no mesmo navegador. Use **Exportar backup** para preservar os registros e fotos; **Importar backup** para restaurá-los.

**Importante:** GitHub Pages é hospedagem estática. O painel desta edição não usa autenticação nem servidor, e os dados são persistidos somente no IndexedDB do navegador. Os visitantes não podem alterar o conteúdo de outros navegadores ou o repositório. Não use esta edição para publicar informações sigilosas. A edição privada completa do ChatGPT Sites possui banco de dados e armazenamento de arquivos próprios.

As imagens iniciais são ilustrativas, geradas para demonstração, e podem ser trocadas no painel. Paris, Londres e Natal são registros demonstrativos.

## Código-fonte

`src/`: interface React, CSS e adaptador de armazenamento local.
`assets/`: bundle compilado usado pelo GitHub Pages.
`images/`: imagens demonstrativas.
`index.html`: entrada estática.

Para reconstruir a edição, instale as dependências com npm e execute `npm run build`.

A raiz contém os arquivos estáticos de implantação (index.html, app.js, app.css e as imagens). O arquivo `codigo-fonte.zip` mantém a estrutura React editável, dependências declaradas e a saída compilada para testes ou futuras alterações.
