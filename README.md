# Rota das Adegas

Site estático para GitHub Pages. O ficheiro `index.html` contém o protótipo visual do passaporte, mapa ilustrado e acessos aos fluxos de QR e resgate.

## Publicar no GitHub Pages

1. Criar um repositório novo no GitHub (por exemplo, `rota-das-adegas`).
2. Colocar `index.html` e este README na raiz do repositório.
3. Em **Settings → Pages**, escolher **GitHub Actions** como origem.
4. O workflow deste projeto publica automaticamente a raiz em cada push para `main`.

O endereço será `https://<utilizador>.github.io/<repositório>/`. Para usar um subdomínio de `vivermaismurcos.pt`, o responsável pelo DNS terá de configurar o CNAME depois de o repositório estar publicado.

## Estado das funcionalidades

- A página e os elementos visuais funcionam sem backend.
- Os nomes e posições das adegas no mapa são provisórios.
- O leitor de QR, autenticação anónima, saldo partilhado entre dispositivos e resgate seguro precisam de configuração Firebase e regras de segurança próprias. Não atribuir nem descontar pontos no browser sem essas regras: o estado local pode ser alterado pelo visitante.

## Antes de ativar pontos reais

Precisamos do identificador do projeto Firebase e da decisão de usar Firestore ou Realtime Database. Depois configuram-se Authentication (Anonymous para visitantes e Google para staff), os dados reais das adegas, as regras de validação e uma conta staff autorizada. Os segredos dos QR não devem ser incluídos neste repositório público.
