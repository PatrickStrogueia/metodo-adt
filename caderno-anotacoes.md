# Etapa 1: Preparação

## Aula 3: Node.js com Yarnpkg

- Está utilizando o node na versão v24.19.0
- `node -v` para verificar qual é a versão do node instalada
- `npm -v` para verificar a versão do npm
- `corepack enable` no terminal para poder utilizar o Yarn
- `yarn -v` para verificar a versão do Yarn

---

Read 
Completed with input: {
  "path": "/home/ledes09/Documents/Projetos/metodo-adt/caderno-anotacoes.md"
}

Suas anotações estão **claras e objetivas**. Os comandos estão corretos e a sequência faz sentido: verificar o Node, verificar o npm, habilitar o Corepack e confirmar o Yarn. Como registro de consulta rápida, funcionam bem.

Algumas sugestões para deixá-las mais úteis no futuro:

1. **Anote o porquê de cada passo.** Por exemplo, `corepack enable` habilita o gerenciador de pacotes que já vem com o Node. Assim você não precisa instalar o Yarn globalmente com `npm i -g yarn`.
2. **Registre a saída esperada**, para comparar depois. Por exemplo: `yarn -v` deve mostrar algo como `4.x.x`.
3. **Anote possíveis problemas.** Em instalações do Node feitas pelo sistema, `corepack enable` pode falhar com erro de permissão (`EACCES`). Nesse caso, a solução é rodar com `sudo` ou usar um gerenciador de versões como `nvm` ou `fnm`.
4. **Esclareça a versão do Yarn.** Sem o campo `packageManager` no `package.json`, o Corepack pode usar o Yarn Classic (1.x), enquanto projetos modernos costumam usar o Yarn Berry (2+). Vale anotar que o campo `packageManager` define a versão exigida pelo projeto.
5. **Agrupe as verificações.** Os comandos `node -v`, `npm -v` e `yarn -v` ficam mais fáceis de achar em um bloco único de código.

Exemplo de como ficaria reorganizado:

```markdown
## Aula 3: Node.js com Yarnpkg

Versão utilizada: Node v24.19.0

Habilitar o Yarn sem instalação global (Corepack já vem com o Node):
```bash
corepack enable
```

Verificar as versões instaladas (esperado: Node v24.x, npm 10+ e Yarn 4.x):
```bash
node -v
npm -v
yarn -v
```

> Se `corepack enable` der erro de permissão, use `sudo corepack enable` ou um gerenciador de versões como `nvm`/`fnm`.
```

Se quiser, posso revisar também as próximas aulas quando você adicioná-las.

---
