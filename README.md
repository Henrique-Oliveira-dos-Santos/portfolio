# Henrique Oliveira — Portfólio

Portfólio pessoal de **Henrique Oliveira dos Santos**, desenvolvedor de software independente. O site reúne projetos, tecnologias em uso, experimentos e canais de contato.

## Identidade

A direção visual combina minimalismo editorial, referências discretas à impressão/fanzine e uma paleta de preto, off-white, cinza concreto, vermelho queimado e verde-musgo. A referência Boom Bap é exclusivamente estética: o site é sobre desenvolvimento de software.

## Recursos

- Apresentação e navegação por seções.
- Projetos com links para repositórios e demonstração.
- Seções sobre, tecnologias e laboratório.
- Contato por GitHub, Instagram e WhatsApp.
- Navegação mobile com botão acessível e suporte a Escape.
- Layout responsivo, foco visível e respeito a `prefers-reduced-motion`.
- Metadados básicos para mecanismos de busca e compartilhamento.

## Tecnologias

- HTML5 semântico
- CSS3 (layout responsivo, custom properties e media queries)
- JavaScript nativo
- Google Fonts: Archivo e IBM Plex Mono

Não há backend: o conteúdo é estático e os contatos direcionam para serviços externos. Não há banco de dados, autenticação ou formulário que colete dados.

## Estrutura

```text
.
├── index.html
├── assets/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── main.js
├── .gitignore
└── README.md
```

## Requisitos

- Navegador moderno.
- Git (opcional, para clonar).
- Um servidor HTTP local é recomendado para testar como hospedagem estática.

## Instalação e execução

### Windows (PowerShell)

```powershell
git clone https://github.com/Henrique-Oliveira-dos-Santos/portfolio.git
cd portfolio
python -m http.server 8080
```

Abra http://localhost:8080.

Se o comando `python` não estiver disponível, instale Python 3 ou use a extensão Live Server do VS Code.

### Linux

```bash
git clone https://github.com/Henrique-Oliveira-dos-Santos/portfolio.git
cd portfolio
python3 -m http.server 8080
```

Abra http://localhost:8080.

### Termux (Android)

```bash
pkg update
pkg install git python
git clone https://github.com/Henrique-Oliveira-dos-Santos/portfolio.git
cd portfolio
python -m http.server 8080
```

Abra http://localhost:8080 no navegador do Android. Para encerrar o servidor, pressione `Ctrl+C` no Termux.

## Build e publicação

Não existe etapa de build nem dependências npm. Os arquivos podem ser publicados diretamente como site estático.

### GitHub Pages

1. Abra **Settings → Pages** no repositório.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/ (root)`.
4. Salve e aguarde a publicação do GitHub Pages.
5. Confirme a URL exibida em Settings → Pages e teste os caminhos e links.

A URL final só deve ser divulgada depois de aparecer como publicada nas configurações do GitHub Pages.

## Testes e validação

O projeto não possui suíte automatizada neste momento. Verificações manuais recomendadas antes de cada publicação:

- Abrir a página em viewport mobile e desktop.
- Testar menu com mouse, toque, teclado e tecla Escape.
- Percorrer todos os links externos.
- Verificar foco visível e navegação por teclado.
- Conferir console do navegador e carregamento de fontes.
- Testar com movimento reduzido ativado.
- Verificar título, descrição e idioma no HTML.

Não são declaradas notas Lighthouse ou resultados de scanners sem execução documentada.

## Segurança

- Site estático, sem endpoints próprios, banco de dados, login ou segredos de aplicação.
- Links externos abertos em nova aba usam `rel="noopener noreferrer"`.
- O JavaScript não injeta conteúdo fornecido pelo usuário no DOM.
- Não há formulário nem coleta local de dados.
- Google Fonts é um recurso de terceiros; caso prefira não fazer requisições externas, hospede as fontes localmente e atualize o CSS.
- GitHub Pages fornece HTTPS quando a publicação está ativa e a configuração do domínio está correta. Verifique o estado real em Settings → Pages.
- Faça revisão de links e dependências externas antes de cada publicação.

## Conteúdo e precisão

As descrições são resumidas e devem ser revisadas à medida que os repositórios evoluírem. A seção NineCast mantém descrição ampla para não atribuir funcionalidades não verificadas. A lista de tecnologias indica presença nos projetos, não nível de domínio.

## Contato

- GitHub: https://github.com/Henrique-Oliveira-dos-Santos
- Instagram: https://www.instagram.com/henriq_ycler
- WhatsApp: https://wa.me/558387627361

## Licença

Nenhuma licença de código foi definida neste repositório. Não presuma permissão de redistribuição ou reutilização até que uma licença seja escolhida e adicionada.
