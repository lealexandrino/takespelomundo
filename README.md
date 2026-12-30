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

V2.4: mapa-múndi de países visitados, fundo cartográfico no hero, pinos interativos, zoom Europa e lista de destinos por país. Lista inicial em `scripts/make-travel-map.mjs`. Os mapas são imagens transparentes de fronteiras ilustrativas da Natural Earth, distribuídas via world-atlas (dados em domínio público). A visão ampliada mantém pinos individuais na Europa. Para regenerar os mapas, instale as dependências e o Inkscape e execute `npm run map:generate`; em seguida, `npm run build`. A lista é estática, separada dos registros editáveis de viagem.

Na implantação plana da página, as referências `./images/` no bundle e `../images/` no CSS são ajustadas à raiz, assim como os caminhos em index.html.

V2.4.2: logotipo circular com fotografia autoral fornecida pelo proprietário, mesma identidade visual do Instagram, favicon atualizado e apresentação de Leandro Alexandrino. A migração altera somente a descrição anterior padrão; descrições personalizadas no painel são preservadas.

V2.4.3: adição de Vaticano, Colômbia (San Andrés) e Peru (Cusco), além de Londres e Edimburgo com pinos individuais na visão ampliada da Europa. Inglaterra e Escócia compõem o Reino Unido; o contador considera 23 países soberanos. Os mapas foram regenerados e as URLs versionadas para evitar imagens antigas em cache.

V2.4.4: vídeo autoral de Nova York como fundo da abertura, otimizado em MP4/H.264, marca d’água incorporada, reprodução automática silenciosa em looping, poster de reserva e controle de pausa. Respeita a preferência de movimento reduzido. O mapa interativo dos países visitados permanece na seção Mapa.
