# QR Code Studio

Gerador de QR Code online, em um único arquivo HTML, sem build e sem backend. Personalize cores, padrões, logo e marca d'água, e baixe em **PNG** ou **SVG**.


🔗 **Versão online:** [https://rubenbruno89.github.io/QR-code-studio/](https://rubenbruno89.github.io/QR-code-studio/)

## Recursos

**Tipos de conteúdo**

- Link
- Localização (busca no Google Maps por endereço ou `lat,lng`)
- E-mail
- Texto
- Telefone
- SMS
- WhatsApp
- Acesso Wi-Fi
- vCard

**Personalização**

- Cor do primeiro plano e do fundo
- Fundo transparente
- 3 padrões de módulos, além do quadrado clássico: pontos, mais e chanfro
- Upload de imagem/logo no centro do QR Code
- Marca d'água em texto
- Cor do tema da interface

**Experiência**

- Sistema de modelos: 5 prontos e modelos próprios salvos no navegador (`localStorage`)
- Interface responsiva, com modo claro e escuro automático
- Multi-idiomas: Português, English e Español (detecta o idioma do navegador)
- Configuração fácil: não há nada para instalar

**Exportação**

| Formato | Marca d'água | Observação |
|---------|--------------|------------|
| PNG     | Sim, se preenchida | Fundo transparente preservado |
| SVG     | Não          | Formato vetorial, exportado sem marca d'água |

O logo central é incluído nos dois formatos. O QR Code usa correção de erro nível **H**, para continuar legível com o logo por cima.

## Como usar

Basta abrir o arquivo no navegador:

1. Baixe ou clone o repositório.
2. Renomeie `qr-generator.html` para `index.html` (opcional, mas facilita a hospedagem).
3. Abra `index.html` no navegador.

> A página carrega a biblioteca QR de uma CDN. É preciso ter conexão com a internet na primeira abertura.

## Publicar no GitHub Pages

1. Envie `index.html` para o repositório.
2. Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
3. Salve. O site fica disponível em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Personalização rápida

Tudo está no próprio `index.html`:

| O que mudar | Onde |
|-------------|------|
| Textos e idiomas | objeto `T`, no formato `pt\|en\|es` |
| Campos de cada tipo de QR | objeto `F` |
| Modelos prontos | lista `PRE` |
| Formato dos módulos | objeto `SH` |
| Cores e estilo | bloco `<style>` (variáveis CSS em `:root`) |

Para adicionar um idioma, inclua mais uma opção em cada texto de `T`, adicione o código em `L` e uma `<option>` no seletor `#lang`.

## Tecnologias

- HTML, CSS e JavaScript puro
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4, via cdnjs

## Observações

- Os modelos salvos ficam no navegador de cada pessoa e não são sincronizados entre dispositivos.
- Por segurança de leitura, use cores com bom contraste entre primeiro plano e fundo. Fundos escuros com módulos claros funcionam em muitos leitores, mas teste antes de imprimir.
- Teste sempre o QR Code com o celular antes de usar em material impresso, principalmente com logo grande.

## Licença

Defina a licença do projeto (por exemplo, [MIT](https://choosealicense.com/licenses/mit/)).
