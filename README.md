# Takes pelo Mundo — edição de teste

V2 — nova direção visual com imagens em destaque, fundos cromáticos derivados das fotografias, inclinação 3D e rota aérea ilustrativa animada (respeita preferência de movimento reduzido).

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


V2.3: portfólio autoral de cada viagem, com fotos ampliáveis e vídeos MP4 reproduzidos sob demanda; Londres inclui três fotos e dois vídeos enviados pelo proprietário. A imagem de capa ilustrativa permanece. O painel permite adicionar/remover registros e editar legendas (armazenamento local de teste).

V2.2: menu compacto, layout responsivo e prévia em mobile-preview.html. Na implantação plana, substituir referências `./images/` por `./` no bundle e ajustar caminhos de index.html.
