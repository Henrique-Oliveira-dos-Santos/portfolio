<div align="center">

# HENRIQUE OLIVEIRA

**Desenvolvedor independente · Portfólio de software**

[**ABRIR PORTFÓLIO ↗**](https://henrique-oliveira-dos-santos.github.io/portfolio/)

*Projetos, ferramentas e experimentos feitos com código, curiosidade e intenção.*

</div>

---

## Sobre

Sou **Henrique Oliveira dos Santos**. Aprendo programação construindo projetos e explorando como as ferramentas funcionam por dentro.

Este repositório contém meu portfólio pessoal: uma página estática que apresenta alguns projetos, tecnologias presentes no meu trabalho e canais de contato. A direção visual mistura design editorial, impressão independente e referências discretas à estética Boom Bap underground — sem tirar o foco do desenvolvimento de software.

## Prévia

A versão publicada está disponível em:

**https://henrique-oliveira-dos-santos.github.io/portfolio/**

> A captura de tela real do redesign será adicionada após a validação visual da versão publicada. Não uso mockup como se fosse screenshot do site.

## Projetos em destaque

### 01 — J.A.R.V.I.S.

Assistente pessoal com IA conectado ao WhatsApp. Aplicação local com automação, ferramentas de conversa e persistência em SQLite.

**Tecnologias verificadas no README:** Node.js 22.13+, JavaScript ES Modules, Baileys, SQLite e integração com FreeLLMAPI. A integração com WhatsApp usa biblioteca não oficial e depende de serviços e ferramentas externas.

[**Ver repositório J.A.R.V.I.S. ↗**](https://github.com/Henrique-Oliveira-dos-Santos/J.A.R.V.I.S)

### 02 — RAWBEAT

Player musical para Android focado em biblioteca local, playlists, reprodução em segundo plano e organização da coleção. O backup preserva metadados e referências sem copiar os arquivos de áudio.

**Versão identificada no README consultado:** 0.6.11.

**Tecnologias verificadas:** Kotlin, Jetpack Compose, AndroidX Media3 / ExoPlayer, MediaSessionService, Room, DataStore e Gradle.

[**Ver repositório RAWBEAT ↗**](https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT)

### 03 — PIXEL2ASCII

Ferramenta de terminal que converte imagens, GIFs e vídeos em arte ASCII, com prévias animadas, modos de cor e opções de aceleração nativa.

**Versão identificada no README consultado:** 1.2.0.

**Tecnologias verificadas:** Python, Cython / C, OpenCV / C++, NumPy, Pillow e FFmpeg / FFprobe.

[**Ver repositório PIXEL2ASCII ↗**](https://github.com/Henrique-Oliveira-dos-Santos/PIXEL2ASCII)

### 04 — NineCast

Projeto web relacionado a uma plataforma multimídia. A descrição permanece intencionalmente ampla enquanto os detalhes técnicos públicos são confirmados.

[**Visitar NineCast ↗**](https://ninecast.netlify.app)

## Tecnologias

Lista baseada nos READMEs e arquivos de configuração consultados dos projetos em destaque e deste próprio portfólio. Não representa níveis de proficiência.

- **Web e automação:** HTML5, CSS3, JavaScript, Node.js, Baileys.
- **Android:** Kotlin, Jetpack Compose, AndroidX Media3, Room, DataStore, Gradle.
- **Processamento de mídia:** Python, Cython, C/C++, OpenCV, NumPy, Pillow, FFmpeg.
- **Dados e versionamento:** SQLite, Git e GitHub.

## Estrutura do repositório

```text
portfolio/
├── index.html
├── assets/
│   ├── images/
│   │   └── favicon.svg
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── main.js
│   └── images/
│       └── favicon.svg
├── .gitignore
├── SECURITY.md
└── README.md
```

## Executar localmente

O portfólio é estático: não precisa de backend, banco de dados, Node.js ou etapa de build. Basta ter Git e Python 3 para iniciar um servidor local simples.

### Windows (PowerShell)

Pré-requisitos: [Git](https://git-scm.com/download/win) e [Python 3](https://www.python.org/downloads/).

```powershell
git clone https://github.com/Henrique-Oliveira-dos-Santos/portfolio.git
cd portfolio
py -m http.server 8080
```

Abra http://localhost:8080 no navegador. Se `py` não estiver disponível, tente `python -m http.server 8080`.

### Linux

Em Debian, Ubuntu e derivados:

```bash
sudo apt update
sudo apt install -y git python3
git clone https://github.com/Henrique-Oliveira-dos-Santos/portfolio.git
cd portfolio
python3 -m http.server 8080
```

Abra http://localhost:8080. Em outras distribuições, instale Git e Python 3 pelo gerenciador de pacotes correspondente.

### Termux (Android)

```bash
pkg update
pkg install git python
git clone https://github.com/Henrique-Oliveira-dos-Santos/portfolio.git
cd portfolio
python -m http.server 8080
```

Abra http://localhost:8080 no navegador do Android. Para encerrar o servidor, pressione `Ctrl+C` no Termux.

## Publicação — GitHub Pages

O projeto não exige build. Para publicar pela branch principal:

1. Abra **Settings → Pages** no repositório.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch `main` e a pasta `/(root)`.
4. Salve e aguarde o GitHub Pages concluir a publicação.
5. Verifique a URL em Settings → Pages e teste a página e os recursos.

URL pública esperada: [henrique-oliveira-dos-santos.github.io/portfolio](https://henrique-oliveira-dos-santos.github.io/portfolio/).

## Acessibilidade e experiência

- HTML semântico e idioma definido como português brasileiro.
- Link para pular diretamente ao conteúdo.
- Navegação por teclado e foco visível.
- Menu mobile com estado expandido anunciado e fechamento por Escape.
- Layout fluido com CSS Grid, Flexbox e `clamp()`.
- Respeito à preferência de movimento reduzido.
- Imagens com texto alternativo, carregamento tardio e decodificação assíncrona.

## Segurança e privacidade

Consulte também a [política de segurança](SECURITY.md).

- Site estático, sem autenticação, formulário, API própria ou banco de dados.
- Nenhuma chave privada ou token é necessário para executar o site.
- Links externos abertos em nova aba usam `rel="noopener noreferrer"`.
- O JavaScript não processa entradas externas nem injeta conteúdo fornecido por visitantes no DOM.
- As imagens dos projetos são carregadas dos respectivos repositórios públicos no GitHub; fontes tipográficas são servidas pelo Google Fonts.
- Não há licença de software definida neste repositório. A ausência de licença não concede permissões adicionais de reutilização.
- A revisão estática do código não substitui uma auditoria dinâmica completa nem uma avaliação dos serviços de terceiros.

## Testes

Este repositório ainda não contém uma suíte automatizada. Antes de publicar alterações, verifique manualmente:

- Menu mobile, navegação por teclado e Escape.
- Todos os links externos e âncoras internas.
- Carregamento das imagens, fontes, CSS e JavaScript.
- Layout em larguras de 320, 360, 390, 430, 768, 1024, 1280, 1366, 1440 e 1920 px.
- Ausência de rolagem horizontal e conteúdo cortado.
- Console do navegador e preferência por movimento reduzido.

Não são publicadas notas Lighthouse, resultados de scanners ou aprovação de segurança sem medição correspondente.

## Contribuição

Sugestões e correções são bem-vindas. Para propor uma mudança:

1. Abra uma [Issue](https://github.com/Henrique-Oliveira-dos-Santos/portfolio/issues) descrevendo a ideia ou o problema.
2. Para contribuir com código, faça um fork e crie uma branch específica.
3. Mantenha o escopo da alteração claro e evite adicionar dependências sem necessidade.
4. Envie um Pull Request com resumo e passos de validação.

## Contato

- **GitHub:** [Henrique-Oliveira-dos-Santos](https://github.com/Henrique-Oliveira-dos-Santos)
- **Instagram:** [@henriq_ycler](https://www.instagram.com/henriq_ycler)
- **WhatsApp:** [Falar comigo](https://wa.me/558387627361)

---

<div align="center">

**HENRIQUE OLIVEIRA DOS SANTOS**

*Desenvolvimento independente · Brasil*

</div>
