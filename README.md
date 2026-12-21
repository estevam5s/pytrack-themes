<p align="center">
  <img src="media/icon.png" alt="Logo PyTrack Themes" width="128">
</p>

<h1 align="center">PyTrack Themes</h1>

<p align="center">Cinco temas para o VS Code desenhados para quem programa em Python.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack-themes"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Marketplace-1.0.1-0078D4"></a>
  <a href="https://github.com/estevam5s/pytrack-themes/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/estevam5s/pytrack-themes/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-1.85.0%2B-2C2C32">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-2C2C32">
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack-themes">Marketplace</a> ·
  <a href="https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.pytrack-themes">Encaixe</a> ·
  <a href="CHANGELOG.md">Mudanças</a> ·
  <a href="https://github.com/estevam5s/pytrack-themes/issues">Problemas</a>
</p>

## Índice

- [Instalação](#instalação)
- [Os 5 temas](#os-5-temas)
- [Como instalar](#como-instalar)
- [Como ativar um tema](#como-ativar-um-tema)
- [Para desenvolvedores (build)](#para-desenvolvedores-build)
- [FAQ](#faq)
- [Ecossistema PyTrack](#ecossistema-pytrack)
- [Temas](#temas)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Instalação

No VS Code, abra o painel de extensões (`Ctrl+Shift+X`), procure por **PyTrack Themes, 5 temas para Python** e clique em **Instalar**. Pelo terminal:

```bash
code --install-extension EstevamSouza.pytrack-themes
```

Também dá para baixar o `.vsix` nas [releases](https://github.com/estevam5s/pytrack-themes/releases) ou na [página da extensão na Encaixe](https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.pytrack-themes) e usar **Instalar do VSIX** no menu do painel de extensões.

## Os 5 temas

A paleta da PyTrack (roxo `#8257E5`, verde `#04D361` e o gradiente neon da marca) levada para o editor, com **realce de sintaxe afinado para Python**: f-strings, decorators, `self`/`cls`, type hints, docstrings e chamadas de função têm tratamento próprio.

| Tema | Tipo | Personalidade |
|------|------|---------------|
| **PyTrack Dark** | escuro | O tema principal da marca. Roxo elegante sobre cinza-grafite. Equilibrado para o dia a dia. |
| **PyTrack Midnight** | escuro | Preto profundo (ótimo para telas OLED), com acentos azul-índigo. Foco e baixo brilho. |
| **PyTrack Neon** | escuro | Vibrante: magenta e verde-água saltando sobre um fundo violeta-escuro. Energia máxima. |
| **PyTrack Forest** | escuro | Verde e teal sobre um preto esverdeado. Calmo, natural, fácil para os olhos. |
| **PyTrack Light** | claro | Versão clara, limpa e de alto contraste. Roxo sobre branco para ambientes iluminados. |

Todos incluem:

- **Syntax highlighting para Python**, keywords, strings, números, classes, funções, decorators, `self`, type hints e f-strings com cores distintas e semânticas.
- **Bracket Pair Colorization** usando o gradiente da marca (roxo → verde → azul → magenta).
- **Workbench completo**, activity bar, sidebar, tabs, status bar, terminal (cores ANSI), painéis, widgets de sugestão, git decorations e mais (115+ tokens de UI por tema).
- **Contraste cuidado**, pensado para legibilidade em sessões longas.
- **Semantic highlighting** habilitado (usa as informações do Pylance/Python para colorir com precisão).

## Como instalar

### Pela loja do VS Code
1. Abra o VS Code → **Extensions** (`Ctrl+Shift+X` / `⌘⇧X`).
2. Busque por **PyTrack Themes**.
3. Clique em **Install**.

Ou pela linha de comando:

```bash
code --install-extension EstevamSouza.pytrack-themes
```

### Pelo arquivo `.vsix`
```bash
code --install-extension pytrack-themes-1.0.0.vsix
```

## Como ativar um tema

1. Abra a paleta de comandos: **`Ctrl+K Ctrl+T`** (`⌘K ⌘T` no macOS).
   > _Preferences: Color Theme_
2. Escolha um dos temas **PyTrack** na lista.
3. Pronto! A troca é instantânea.

Você também pode ir em **Settings → Workbench → Appearance → Color Theme**, ou definir direto no `settings.json`:

```jsonc
{
  "workbench.colorTheme": "PyTrack Dark"
}
```

### Dica: tema claro/escuro automático

O VS Code troca de tema conforme o sistema (claro de dia, escuro de noite). Combine o **PyTrack Light** com qualquer um dos escuros:

```jsonc
{
  "window.autoDetectColorScheme": true,
  "workbench.preferredDarkColorTheme": "PyTrack Midnight",
  "workbench.preferredLightColorTheme": "PyTrack Light"
}
```

### Dica: aproveite ao máximo o highlight de Python

```jsonc
{
  "editor.bracketPairColorization.enabled": true,
  "editor.semanticHighlighting.enabled": true,
  "python.analysis.typeCheckingMode": "basic"
}
```

## Para desenvolvedores (build)

Os temas são **gerados** a partir de paletas compactas, assim os 5 ficam coerentes e fáceis de manter.

```bash
npm run gen        # gera os JSONs em themes/ a partir de scripts/gen-themes.mjs
npm run package    # gera + empacota o .vsix
npm run publish    # gera + publica no Marketplace (requer VSCE_PAT)
```

Quer um tema customizado? Edite a paleta em [`scripts/gen-themes.mjs`](./scripts/gen-themes.mjs) e rode `npm run gen`. Cada paleta define cerca de 20 cores (fundos em camadas, acento, e as cores de sintaxe) e o gerador expande para o tema completo.

## FAQ

**É de graça mesmo?**
Sim. Os temas são **100% gratuitos**, sem login e sem conta. Fazem parte do ecossistema PyTrack.

**Funciona com outras linguagens?**
Sim, o realce funciona para qualquer linguagem. Mas as cores foram **afinadas para Python** (f-strings, decorators, `self`, type hints).

**Preciso do Pylance?**
Não é obrigatório, mas com o **Pylance/Python** instalado o _semantic highlighting_ deixa as cores ainda mais precisas.

**Como volto ao tema padrão?**
`Ctrl+K Ctrl+T` e escolha _Dark+_ ou qualquer outro.

## Ecossistema PyTrack

- **Plataforma:** [www.pytrack.com.br](https://www.pytrack.com.br), trilhas, +5.000 exercícios, IDE no navegador, IA.
- **Extensão PyTrack** (Suprema): leve projetos, aulas, exercícios e IA para dentro do editor.
- **PyTrack Autocomplete** (Completo): autocomplete profissional de Python + 20+ scaffolds de projeto.

## Temas

![Prévia dos temas](docs/temas.png)

| Tema | Tipo |
|---|---|
| PyTrack Dark | escuro |
| PyTrack Midnight | escuro |
| PyTrack Neon | escuro |
| PyTrack Forest | escuro |
| PyTrack Light | claro |

## Desenvolvimento

```bash
git clone https://github.com/estevam5s/pytrack-themes.git
cd pytrack-themes
node scripts/verificar.mjs   # confere arquivos, JSON, comandos e chaves esquecidas
npm run empacotar             # gera o .vsix
```

Para testar no editor, abra a pasta no VS Code e aperte `F5`, ou instale o `.vsix` gerado com `code --install-extension pytrack-themes-1.0.1.vsix`.

## Publicação e CI

Cada envio para a `main` passa pelo [GitHub Actions](.github/workflows/ci.yml): confere a extensão e gera o pacote.

Uma tag de versão publica:

```bash
npm version patch            # sobe a versão e cria a tag
git push --follow-tags
```

Se a versão do `package.json` ainda não saiu, crie só a tag: `git tag v1.0.1 && git push origin v1.0.1`.

O fluxo envia o `.vsix` e o código para a [Encaixe](https://lojaextensoes.sysresearch.com.br), que publica no Visual Studio Marketplace, e cria a release aqui com o pacote anexado. O repositório não guarda senha: a loja confere a identidade que o próprio GitHub assina em cada execução e só aceita a extensão deste repositório. Antes de criar a tag, escreva a versão nova no [CHANGELOG.md](CHANGELOG.md).

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/pytrack-themes/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

[MIT](LICENSE).
