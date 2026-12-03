# PS5 HDMI Tool

🌐 **[Read in English](README.en.md)**

Desenvolvido por **Tech MeoW** — [techmeow.app](https://techmeow.app/) ·
Instagram [@tech_meow.oficial](https://www.instagram.com/tech_meow.oficial)
Técnico criador: **Jefferson Honorio**

Programa **grátis** para Windows que converte o arquivo da NOR (`.bin`) do
**PS5 Slim** entre os chips HDMI **Realtek RTD2175P** e
**Nuvoton/Panasonic MN864739**, mantendo todos os dados do console.

## 🔍 Sintoma clássico: Realtek com defeito

O PS5 **liga**, acende a **luz azul**, passa para a **luz branca**, mas
**não dá imagem**. O técnico troca o conector HDMI e, mesmo assim,
**continua sem imagem**.

Se a placa tem o CI HDMI **Realtek RTD2175P**, esse é o sintoma clássico de
que ele pode ser o principal causador do defeito. A solução é remover o
Realtek, aplicar o **[Interposer Tech MeoW](https://techmeow.app/ps5-hdmi-tool/)**
com um chip **Nuvoton** ou **Panasonic** (MN864739) e converter a NOR com
este programa.

![Tela principal do PS5 HDMI Tool](docs/assets/screenshot.png)

## ⬇️ Baixar

### **[Baixar o PS5_HDMI_Tool.exe (última versão)](https://github.com/MeoWDev-MOD/ps5-hdmi-tool/releases/latest/download/PS5_HDMI_Tool.exe)**

- **Programa portátil:** não precisa instalar. É baixar e abrir (Windows 10
  ou 11, 64 bits).
- O Windows pode mostrar o aviso *"O Windows protegeu o computador"*, porque
  o programa não tem assinatura digital paga. Clique em **Mais informações →
  Executar assim mesmo**.
- O programa avisa sozinho quando sai uma versão nova.
- Versões anteriores e novidades de cada uma: [página de versões](https://github.com/MeoWDev-MOD/ps5-hdmi-tool/releases).

## 🎯 Para que serve

Quando o chip HDMI **Realtek RTD2175P** do PS5 Slim queima e não se acha
para repor, dá para colocar no lugar um **MN864739** (Nuvoton/Panasonic)
com o **[Interposer Tech MeoW](https://techmeow.app/ps5-hdmi-tool/)**. Mas a
NOR de fábrica só conversa com o Realtek: sem a conversão, o console não dá
vídeo com o chip novo.

O PS5 HDMI Tool faz essa conversão **no arquivo**: você lê a NOR com a sua
gravadora, converte aqui e grava de volta. Serial, MAC, modelo, região e
todo o resto do console continuam iguais.

## 🛠️ Como usar

1. **Leia a NOR** do console com a sua gravadora (ex.: CH341A com o programa
   dela) e guarde esse arquivo original como backup. Dica: leia duas vezes e
   compare os dois arquivos; se forem diferentes, a garra ou o soquete está
   com mau contato.
2. **Abra o `.bin`** no PS5 HDMI Tool. Ele confere o arquivo (tamanho,
   assinatura e os dois checksums da NOR) e mostra os dados da placa: chip
   HDMI atual, modelo, família da placa, seriais e MAC. Confira com a
   etiqueta do console.
3. **Escolha o chip novo:** **Nuvoton**, **Panasonic** ou **Realtek** (para
   voltar ao original).
4. O arquivo convertido é salvo **ao lado do original**, com o chip no nome
   (ex.: `PS5 Slim_NUVOTON.bin`). O arquivo original nunca é alterado.
5. **Grave o arquivo novo** na NOR com a sua gravadora.

![Arquivo convertido, pronto para gravar](docs/assets/screenshot-pronto.png)

O programa também troca o **tipo de console** (Disco / Digital / Slim
Edition).

## 📍 Antes de mexer na NOR: mapa de pontos

Confira se todos os pontos do interposer têm continuidade, conforme o
esquemático:

**[📄 Mapa de pontos do interposer (PDF)](https://techmeow.app/ps5-hdmi-tool/pdf/mapa-de-pontos-interposer-pt.pdf)**

No programa, o botão **"Mapa de pontos"** abre o PDF no idioma da tela.

## 🔧 Interposer Tech MeoW

A troca física do chip é feita com o Interposer Tech MeoW, uma placa feita
sob medida para o MN864739 entrar no lugar do RTD2175P.

- 🌐 **[Conheça o interposer no nosso site](https://techmeow.app/ps5-hdmi-tool/)**
- 📘 **[Guia de instalação](https://techmeow.app/ps5-hdmi-tool/guia/)** (para técnicos de bancada e microssoldagem)

### 🛒 Comprar

- **[Comprar na Shopee](https://shopee.com.br/product/1363007318/54670119610)**
- **[Comprar no Mercado Livre](https://www.mercadolivre.com.br/interposer-ps5--realtek-rtd2175p--novoton-mn864739/up/MLBU5753776340?pdp_filters=item_id:MLB7912493932)**

## 🌎 Idiomas

Português, inglês, espanhol e russo: as bandeirinhas no canto da tela trocam
o idioma na hora.

## ⚠️ Console ficou sem vídeo com uma versão antiga?

Se você converteu a NOR com uma versão anterior à **1.1.0** e o console
ficou sem vídeo, baixe a versão nova e converta de novo **a partir da
leitura original do console** (o backup), não de um arquivo gerado pela
versão antiga.

Quem instalou uma versão antiga pelo instalador: baixe o
`PS5_HDMI_Tool.exe` pelo link acima e use direto. A versão antiga pode ser
desinstalada pelo Windows.

## 📋 Avisos

- Programa gratuito. Se você pagou por ele, foi enganado.
- Sempre guarde a leitura original da NOR antes de gravar qualquer coisa.
- A conversão envolve retrabalho de hardware e é para técnicos com
  experiência em bancada. Use por sua conta e risco.

Usa a fonte Inter (SIL Open Font License 1.1) e a biblioteca Pillow
(licença MIT-CMU).

**Busca relacionada:** conserto PS5 HDMI, PS5 Slim sem vídeo, PS5 liga luz
azul e depois branca sem imagem, troquei o conector HDMI e continua sem
imagem, troca de chip
HDMI PS5, Realtek RTD2175P sem estoque, substituir RTD2175P por MN864739,
Nuvoton MN864739, Panasonic MN864739, interposer HDMI PS5 Slim, patch de NOR
PS5, conversão de NOR PS5, gravadora CH341A PS5.
