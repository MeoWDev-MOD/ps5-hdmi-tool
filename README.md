<p align="center">
  <img src="images/banner.png" alt="PS5 HDMI Tool by Tech MeoW: conversor de NOR grátis que acompanha a Interposer Tech MeoW, do Realtek RTD2175P para o Nuvoton/Panasonic MN864739" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Versão" src="https://img.shields.io/github/v/release/MeoWDev-MOD/ps5-hdmi-tool?label=vers%C3%A3o&color=7c3aed"></a>
  <img alt="Windows 10 e 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4">
  <a href="../../releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/MeoWDev-MOD/ps5-hdmi-tool/total?label=downloads&color=5a3cf0"></a>
  <a href="../../graphs/contributors"><img alt="Contribuidores" src="https://img.shields.io/github/contributors/MeoWDev-MOD/ps5-hdmi-tool?label=contribuidores&color=a78bfa"></a>
  <a href="../../issues"><img alt="Issues" src="https://img.shields.io/github/issues/MeoWDev-MOD/ps5-hdmi-tool?label=issues&color=c026d3"></a>
  <a href="https://techmeow.app/ps5-hdmi-tool/termos/"><img alt="Licença: freeware" src="https://img.shields.io/badge/licen%C3%A7a-freeware-2563eb"></a>
</p>

<p align="center">
  <a href="https://github.com/MeoWDev-MOD/ps5-hdmi-tool/releases/latest/download/PS5_HDMI_Tool.exe"><b>⬇️ Baixar o PS5 HDMI Tool</b></a> ·
  <a href="https://techmeow.app/ps5-hdmi-tool/">Site</a> ·
  <a href="#-interposer-tech-meow">Interposer</a> ·
  <a href="#-comprar-a-interposer">Comprar</a> ·
  <a href="README.en.md">English</a>
</p>

O **PS5 HDMI Tool** é o programa **grátis** para Windows que acompanha a **Interposer Tech MeoW**. Ele converte o arquivo da NOR (`.bin`) do **PS5 Slim** entre os chips HDMI **Realtek RTD2175P** e **Nuvoton/Panasonic MN864739**, mantendo todos os dados do console.

Desenvolvido por **Tech MeoW** · [techmeow.app](https://techmeow.app/) · Instagram [@tech_meow.oficial](https://www.instagram.com/tech_meow.oficial) · Técnico criador: **Jefferson Honorio**

> **Programa gratuito.** Se você pagou por ele, você foi enganado.

## 🔍 Sintoma clássico: Realtek com defeito

O PS5 **liga**, acende a **luz azul**, passa para a **luz branca**, mas **não dá imagem**. O técnico troca o conector HDMI e, mesmo assim, **continua sem imagem**.

Se a placa tem o CI HDMI **Realtek RTD2175P**, esse é o sintoma clássico de que ele pode ser o principal causador do defeito. A solução é remover o Realtek, aplicar a **Interposer Tech MeoW** com um chip **Nuvoton** ou **Panasonic** (MN864739) e converter a NOR com este programa.

## 🔧 Interposer Tech MeoW

A peça que faz o MN864739 entrar no lugar do RTD2175P. Por baixo, ela tem a pinagem do Realtek; por cima, a do Nuvoton/Panasonic. O técnico solda a peça na placa, solda o chip em cima e converte a NOR.

<table>
  <tr>
    <td width="33%" align="center">
      <img src="docs/img/interposer-ps5-flex-transparente-na-placa.webp" width="100%" alt="Foto real: Interposer Tech MeoW de flex transparente sobre a placa do PS5 Slim">
      <br><sub>Foto real: a placa aparece através do flex.</sub>
    </td>
    <td width="33%" align="center">
      <img src="docs/img/ci-hdmi-nuvoton-mn864739-soldado-na-interposer.webp" width="100%" alt="Foto real: chip Nuvoton MN864739 soldado na Interposer Tech MeoW, já na placa do PS5 Slim">
      <br><sub>Foto real: MN864739 soldado na placa.</sub>
    </td>
    <td width="33%" align="center">
      <img src="docs/img/interposers-ps5-flex-frente-e-verso.webp" width="100%" alt="Foto real: várias Interposers Tech MeoW, frente e verso">
      <br><sub>Foto real: a peça, frente e verso.</sub>
    </td>
  </tr>
</table>

| Na peça | O que muda na bancada |
|---|---|
| 🔍 **Flex transparente** | Dá para ver os pads da placa por baixo e alinhar olhando, sem adivinhar. |
| ⚡ **Regulador de 1,8 V já soldado** | O U1 (TI TLV71318) usa os 3,3 V do ponto do Realtek e entrega os 1,8 V do MN864739. |
| 🧵 **Nenhum fio na placa** | O 1,8 V não sai de outro ponto da placa. Uma sobrecarga no setor de vídeo fica contida na peça. |
| 🔋 **Sequência de energia** | O EN do regulador vai na trilha de 0,9 V: o 1,8 V só sobe depois que o 0,9 V já está lá. |
| 🧩 **Passivos montados** | Os capacitores C1 a C7 já vêm na peça. É soldar e seguir. |
| 📍 **Pino 1 marcado** | Triângulo nas duas faces e seta para o chip novo, para não montar invertido. |

**A conta do reparo:** só a peça, o Realtek RTD2175P sai por cerca de **R$ 1.700**, e o MN864739 por cerca de **R$ 80** em média. Com a mão de obra, o reparo com o Realtek chega perto de R$ 3.000 para o cliente. A interposer é o que permite usar o chip mais barato nessa placa. *Valores de referência: mudam conforme o mercado.*

- 🌐 **[Conheça a interposer no nosso site](https://techmeow.app/ps5-hdmi-tool/)** (com modelo 3D da peça)
- 📘 **[Guia de instalação](https://techmeow.app/ps5-hdmi-tool/guia/)** (para técnicos de bancada e microssoldagem)

## ✨ O programa

![Tela principal do PS5 HDMI Tool](docs/assets/screenshot.png)

| Destaque | O que muda para você |
|---|---|
| 🔁 **Converte nos dois sentidos** | Realtek para **Nuvoton** ou **Panasonic**, e de volta para o **Realtek** se precisar. |
| 🛡️ **Original intocado** | O arquivo convertido é salvo ao lado do original. Serial, MAC, modelo e região continuam iguais. |
| ✅ **Confere a NOR antes** | Checa tamanho, assinatura e os dois checksums, e mostra os dados da placa para comparar com a etiqueta. |
| 🎮 **Tipo de console** | Também troca o tipo do console: Disco, Digital ou Slim Edition. |
| 💼 **Portátil** | Não precisa instalar: é baixar e abrir. Avisa sozinho quando sai uma versão nova. |
| 🌎 **4 idiomas** | Português, inglês, espanhol e russo: as bandeirinhas no canto da tela trocam na hora. |

## ⬇️ Baixar

### **[Baixar o PS5_HDMI_Tool.exe (última versão)](https://github.com/MeoWDev-MOD/ps5-hdmi-tool/releases/latest/download/PS5_HDMI_Tool.exe)**

- **Programa portátil:** não precisa instalar. É baixar e abrir (Windows 10 ou 11, 64 bits).
- O Windows pode mostrar o aviso *"O Windows protegeu o computador"*, porque o programa não tem assinatura digital paga. Clique em **Mais informações → Executar assim mesmo**.
- Versões anteriores e novidades de cada uma: [página de versões](https://github.com/MeoWDev-MOD/ps5-hdmi-tool/releases).

## 🛠️ Como usar

1. **Leia a NOR** do console com a sua gravadora (ex.: CH341A com o programa dela) e guarde esse arquivo original como backup. Dica: leia duas vezes e compare os dois arquivos; se forem diferentes, a garra ou o soquete está com mau contato.
2. **Abra o `.bin`** no PS5 HDMI Tool. Ele confere o arquivo (tamanho, assinatura e os dois checksums da NOR) e mostra os dados da placa: chip HDMI atual, modelo, família da placa, seriais e MAC. Confira com a etiqueta do console.
3. **Escolha o chip novo:** **Nuvoton**, **Panasonic** ou **Realtek** (para voltar ao original).
4. O arquivo convertido é salvo **ao lado do original**, com o chip no nome (ex.: `PS5 Slim_NUVOTON.bin`). O arquivo original nunca é alterado.
5. **Grave o arquivo novo** na NOR com a sua gravadora.

![Arquivo convertido, pronto para gravar](docs/assets/screenshot-pronto.png)

## 📍 Antes de mexer na NOR: mapa de pontos

Confira se todos os pontos da interposer têm continuidade, conforme o esquemático. O mapa tem 10 páginas, com fotos em alta resolução e o código de cores de cada sinal.

**[📄 Mapa de pontos da interposer (PDF)](https://techmeow.app/ps5-hdmi-tool/pdf/mapa-de-pontos-interposer-pt.pdf)**

No programa, o botão **"Mapa de pontos"** abre o PDF no idioma da tela.

## 🛒 Comprar a Interposer

- **[Comprar na Shopee](https://shopee.com.br/product/1363007318/54670119610)**
- **[Comprar no Mercado Livre](https://produto.mercadolivre.com.br/MLB-7912493932-interposer-ps5-realtek-rtd2175p-novoton-mn864739-_JM)**

## ⚠️ Console ficou sem vídeo com uma versão antiga?

Se você converteu a NOR com uma versão anterior à **1.1.0** e o console ficou sem vídeo, baixe a versão nova e converta de novo **a partir da leitura original do console** (o backup), não de um arquivo gerado pela versão antiga.

Quem instalou uma versão antiga pelo instalador: baixe o `PS5_HDMI_Tool.exe` pelo link acima e use direto. A versão antiga pode ser desinstalada pelo Windows.

## 📋 Antes de usar

- Sempre guarde a leitura original da NOR antes de gravar qualquer coisa.
- A conversão envolve retrabalho de hardware e é para técnicos com experiência em bancada. Use só em placa sua ou com autorização do dono, por sua conta e risco.
- A modificação anula a garantia de fábrica do console.

## 🛡️ Aviso legal

PS5 e PlayStation são marcas da Sony Interactive Entertainment. Realtek, Nuvoton e Panasonic pertencem aos respectivos donos. Este projeto não é afiliado a essas empresas. Leia os [termos de uso](https://techmeow.app/ps5-hdmi-tool/termos/).

## 🙏 Créditos e licença

O PS5 HDMI Tool é **gratuito (freeware)** e de código fechado. O programa é oferecido como está, sem garantia, conforme os [termos de uso](https://techmeow.app/ps5-hdmi-tool/termos/).

Usa a fonte Inter (SIL Open Font License 1.1) e a biblioteca Pillow (licença MIT-CMU).

---

**Busca relacionada:** conserto PS5 HDMI, PS5 Slim sem vídeo, PS5 liga luz azul e depois branca sem imagem, troquei o conector HDMI e continua sem imagem, troca de chip HDMI PS5, Realtek RTD2175P sem estoque, substituir RTD2175P por MN864739, Nuvoton MN864739, Panasonic MN864739, interposer HDMI PS5 Slim, patch de NOR PS5, conversão de NOR PS5, gravadora CH341A PS5.

<p align="center"><sub>Feito com 💜 pela <a href="https://techmeow.app/">Tech MeoW</a> · MeoWDev MOD</sub></p>
