# Brasa Alta — Hamburgueria Artesanal

Projeto acadêmico de site institucional, desenvolvido inicialmente na Sprint 1 e revisado na Sprint 2.

## Arquivos
- `index.html`: estrutura e conteúdo do site.
- `style.css`: identidade visual, layout, responsividade e estados de acessibilidade.

## O que foi revisado na Sprint 2
- Correção de textos e pequenos problemas de conteúdo.
- Remoção de uma declaração CSS com endereço de imagem inválido (a regra correta já existia logo abaixo).
- Melhorias de acessibilidade: foco de teclado visível, texto alternativo nos elementos visuais já existentes e respeito à preferência por movimento reduzido.
- Preservação da identidade visual e do layout responsivo original.

## Como executar
1. Extraia o ZIP.
2. Abra esta pasta no Visual Studio Code.
3. Abra `index.html` no navegador ou use a extensão Live Server.
4. Teste a navegação, os links e a visualização em telas menores.

As fotografias e fontes são carregadas de serviços externos. É necessária conexão com a internet. Endereço, telefone, preços e informações comerciais são demonstrativos: a equipe deve substituí-los por dados reais antes de divulgar o site.

## Fluxo Git sugerido para a Sprint 2

Execute os comandos no terminal do VS Code, dentro desta pasta. Se o repositório já estiver clonado, faça as alterações na cópia local. Não execute `git init` se a pasta já for um repositório.

### 1. Conferir o estado e criar a branch
```bash
git status
git switch main
git pull origin main
git switch -c sprint2
```

Se a branch `sprint2` já existir:
```bash
git switch sprint2
```

### 2. Commit de conteúdo e acessibilidade
```bash
git add index.html
git commit -m "Revisa conteúdo e acessibilidade do site"
```

### 3. Commit de estilos
```bash
git add style.css README.md
git commit -m "Melhora acessibilidade e documenta Sprint 2"
```

### 4. Enviar a branch ao GitHub
```bash
git push -u origin sprint2
```

### 5. Revisão e integração
No GitHub, abra um Pull Request de `sprint2` para `main`. Peça a um colega para revisar os arquivos e testar o site. Após aprovação, faça o merge pelo GitHub.

Depois atualize sua cópia local:
```bash
git switch main
git pull origin main
```

### Observação importante
Os comandos acima são instruções para você executar no seu computador. Este pacote não cria nem envia commits para sua conta GitHub automaticamente. Para isso, é necessário executar os comandos com sua conta autenticada no Git/VS Code.

## Checklist de entrega presencial
- [ ] Abrir o site no navegador.
- [ ] Testar os links do menu.
- [ ] Conferir o cardápio e as imagens.
- [ ] Testar a página em uma largura de celular.
- [ ] Conferir `git status` e o histórico com `git log --oneline`.
- [ ] Enviar a branch `sprint2` ao GitHub.
- [ ] Solicitar revisão de um colega e apresentar o Pull Request.
- [ ] Demonstrar o site e explicar as melhorias realizadas.
