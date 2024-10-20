## Baixando e compreendendo a estrutura da Aplicação

Acesse a [guia de lançamentos](https://github.com/igorquintaes/BotDeScans/releases), aqui mesmo no GitHub. Lá os lançamentos serão listados do mais novo ao mais antigo, podendo ser rotulados de `Pre-release` ou `Release`. As versões Pre-release (também conhecidas como beta) contém novas funcionalidades, mas podem apresentar bugs. As versões Release são as consideradas estáveis e contém a maioria de suas correções já realizadas.

Escolha a versão que desejar e clique para baixar o arquivo .zip, conforme imagem abaixo:
![image](https://github.com/user-attachments/assets/c87378ac-e63b-48a6-bd30-d489f1921c35)

Você irá baixar o arquivo compactado com a versão escolhida da aplicação. Extraia-o para alguma pasta de sua preferência, e você verá a seguinte estrutura:
![image](https://github.com/user-attachments/assets/d3dc392a-2faa-4820-ad23-9d568c58f80d)

- **BotDeScans.App.exe**: É o arquivo executável, você precisará abrir ele para iniciar o Bot de Scans (apenas após o término das configurações)
- **BotDeScans.App.pdb**: É um arquivo que ajuda a rastrear problemas técnicos, providenciando mais detalhes nos erros. Recomenda-se mantê-lo.
- **imageflow.dll**: É uma biblioteca também de [código aberto](https://github.com/imazen/imageflow) utilizada para manipulação de imagens. Com ela conseguimos diminuir o tamanho de imagens com parâmetros de qualidade configuráveis, através de uma técnica chamada [quantização](https://pt.wikipedia.org/wiki/Quantiza%C3%A7%C3%A3o_de_cores). 
- **config**: É a pasta na qual iremos armazenar os arquivos de configurações

Dentro da pasta config, haverá um único arquivo chamado `config.json`, e futuramente haverá outros junto a ele de acordo conforme você prosseguir na configuração. Abaixo, um exemplo de como a pasta poderia ficar de acordo com os passos opcionais escolhidos.

![image](https://github.com/user-attachments/assets/f2fca63c-c4e3-4e74-a5d5-1e79be9cec67)

Abra o arquivo `config.json` usando o bloco de notas ou outro editor de texto de sua preferência, assim iniciaremos a configuração da aplicação. Esse arquivo segue uma formatação chamada _JavaScript Object Notation_. Caso tenha problemas em editá-lo (é bem simples, na verdade), sugiro entender um pouco mais sobre suas regras de formatação por onde achar mais adequado, Youtube, Google etc.

## Configurações iniciais do config.json

Primeiro vamos configurar as notificações e os passos de publicação. Procure pela seguinte seção, por volta da linha 20 do arquivo: Settings_Publish.
![image](https://github.com/user-attachments/assets/43d5ecd9-428e-40d2-b46b-48602766c6af)

Aqui, temos três chaves: `PingType`, `GlobalRole` e `Steps`.

### PingType
É o tipo de alerta que o bot emitirá para as pessoas. São as opções:

- **Everyone**, marcando todos do servidor
- **Global**, marcando o cargo do título lançado e um cargo global customizado
- **Role**, marcando apenas o cargo do título lançado
- **None**, sem marcações

### GlobalRole
Preencha apenas caso tenha escolhido a opção Global em PingType. O cargo global é uma role que sempre será mencionada nos lançamentos dos mais diversos títulos. Por exemplo, vamos supor que você tenha publicações de lançamentos para o título A e para o título B. Com o PingType Global, ambas publicações irão mencionar os cargos de cada título e um cargo único, que possa ser de interesse aos leitores que acompanham todos os lançamentos do grupo, mas querem silenciar o @everyone.

Neste campo, preencha com o nome igual ao cadastrado no Discord.

### Steps
Contém a lista de todos os passos configurados para suas publicações. As possibilidades são:

- **Download**: o bot baixa o arquivo da internet para iniciar a publicação
- **Compress**: diminui o tamanho dos arquivos de imagem, sem afetar a qualidade da imagem (ou afetando de acordo com a parametrização escolhida)
- **ZipFiles**: constrói um arquivo .zip com as imagens
- **PdfFiles**: constrói um arquivo .pdf com as imagens
- **UploadZipMega**: disponibilizará um link para download no Mega no formato .zip
- **UploadPdfMega**: disponibilizará um link para download no Mega no formato .pdf
- **UploadZipBox**: disponibilizará um link para download no Box no formato .zip
- **UploadPdfBox**: disponibilizará um link para download no Box no formato .pdf
- **UploadZipGoogleDrive**: disponibilizará um link para download no Google Drive no formato .zip
- **UploadPdfGoogleDrive**: disponibilizará um link para download no Google Drive no formato .pdf
- **UploadMangadex**: disponibilizará um link para leitura online na MangaDex
- **UploadTsuki**: disponibilizará um link para leitura online na MangaDex
- **PublishBlogspot**: disponibilizará um link para uma publicação no Blogspot

Existe alguns exigências ao adicionar os passos:
- Download: Passo obrigatório, exigido apenas por semântica
- ZipFiles ou PdfFiles: É necessário escolher ao menos um, que será o formato da publicação. Caso queira, pode colocar ambos valores para que a publicação seja feita tanto em .pdf quanto .zip
- Caso queira uma disponibilização de link para download no formado .zip (ex. UploadZipMega´), espera-se adicionar o passo ZipFiles. A mesma coisa serve para formatos .pdf
- Caso queira disponibilizar os links para leitura online, as opções exigem o passo ZipFiles.

Observação: Podemos considerar remover as exigência dos passos Download, ZipFiles e PdfFiles em futuras versões da aplicação, tornando o bot inteligente para saber o que fazer e quando fazer de acordo com os passos escolhidos. Esse desenvolvimento foi pensado apenas recentemente e, como exige tempo, não está sendo priorizado por enquanto.

### Compress

Este passo não é obrigatório, apenas caso queira mudar a pré-configuração da compressão das imagens. No fim do arquivo `config.json`, procure pela seção `Compress`. Você verá as opções:

- **Grayscale**: O bot decectará quando são páginas preto e branco e aplicará a compressão desta seção.
- **Colorful**: O bot detectará quando são páginas coloridas e aplicará a compressão desta seção.

Os valores pré-configurados já se baseiam em uma otimização para as imagens com baixa perda de qualidade. Caso ainda queira alterar as chaves de "Quality" e "MinimumQuality", você pode colocar valores maiores/menores de acordo com sua preferência, ou se basear no algoritmo do [ImageFlow](https://github.com/imazen/imageflow), caso queira uma abordagem mais técnica.