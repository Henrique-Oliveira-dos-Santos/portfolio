# Segurança do portfólio

Este repositório publica um site estático em HTML, CSS e JavaScript. Não há backend próprio, autenticação, banco de dados, formulários, uploads ou endpoints de API.

## Reportar um problema

Abra uma Issue no repositório com uma descrição mínima e passos para reproduzir. Não inclua senhas, tokens, cookies ou outros dados pessoais. Se o relato exigir detalhes sensíveis, solicite primeiro um canal privado ao mantenedor.

## Controles presentes

- JavaScript local sem avaliação dinâmica de código e sem inserção de HTML fornecido por visitantes.
- Links externos abertos em nova aba usam `rel="noopener noreferrer"`.
- Política CSP por meta tag restringe scripts ao próprio site e limita fontes, imagens e recursos externos aos domínios necessários.
- `.gitignore` exclui arquivos de ambiente e artefatos locais comuns.
- Não são armazenados dados de visitantes.

## Limitações conhecidas

- GitHub Pages não permite configurar todos os cabeçalhos HTTP de segurança no nível do servidor por este repositório. A CSP por meta tag não substitui cabeçalhos como `Strict-Transport-Security`, `X-Content-Type-Options`, `Permissions-Policy` ou `frame-ancestors`.
- Google Fonts e os arquivos de identidade visual dos projetos são recursos de terceiros.
- A revisão do código-fonte não substitui testes dinâmicos em navegador nem uma auditoria externa independente.
- Não há formulário ou redirecionamento controlado por parâmetros de usuário neste site.
