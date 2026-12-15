# Revisão 01 | Git e GitHub

**Professor:** Éder Silva  
**Curso:** Desenvolvimento de Sistemas  
**Modalidade:** Exercício prático individual

## 1. Apresentação

Nesta atividade, vamos revisar os principais conceitos de Git e GitHub desenvolvendo a estrutura inicial de um sistema de cadastro de produtos e registro de vendas.

Nosso objetivo é praticar a criação de repositórios, o controle de versões, a criação e a navegação entre branches, a realização de commits e a publicação de um projeto no GitHub.

> **Atenção:** neste exercício não realizaremos merge entre branches, nem no computador nem no GitHub. Cada branch deverá permanecer independente até o final da atividade. Também não será necessário abrir Pull Requests.

Os formulários HTML serão fornecidos prontos. O foco da atividade é o versionamento dos arquivos, e não a programação das páginas.

## 2. Preparação do ambiente

1. Crie uma pasta no computador, preferencialmente na Área de Trabalho, com o nome `revisao01`.
2. Abra essa pasta no Visual Studio Code.
3. Abra o terminal integrado do Visual Studio Code.
4. Confirme que o terminal está dentro da pasta `revisao01`.
5. Transforme a pasta em um repositório Git local.
6. Altere o nome da branch principal para `main`. Caso ela já tenha esse nome, apenas confirme.
7. Verifique a situação do repositório antes de continuar.

## 3. Criando os arquivos iniciais na main

Ainda na branch `main`, crie os arquivos `README.md` e `.gitignore` com os conteúdos fornecidos a seguir.

### Arquivo README.md

Copie o conteúdo abaixo para o arquivo `README.md`.

```markdown
# Revisão 01 | Sistema de Produtos e Vendas

## Sobre o projeto

Projeto desenvolvido durante a atividade de revisão de Git e GitHub do curso de Desenvolvimento de Sistemas.

O sistema apresenta formulários de cadastro de produtos e registro de vendas em HTML e CSS.

## Objetivos

1. Criar e configurar um repositório Git.
2. Trabalhar com diferentes branches.
3. Registrar alterações por meio de commits.
4. Publicar as branches no GitHub.
5. Simular uma correção de código sem realizar merge.

## Estrutura das branches

| Branch | Finalidade |
| --- | --- |
| main | Estrutura inicial do projeto |
| develop | Base para o desenvolvimento |
| feature/Cadastro | Formulário de cadastro de produtos |
| feature/vendas | Formulário de vendas |
| fix/correcao | Correção do formulário de vendas |

## Tecnologias

HTML, CSS, Git e GitHub.

## Autor

Nome completo do aluno: PREENCHA SEU NOME
```

Substitua `PREENCHA SEU NOME` pelo seu nome completo.

### Arquivo .gitignore

Copie o conteúdo abaixo para o arquivo `.gitignore`.

```gitignore
# Configurações locais do editor
.vscode/
.idea/

# Arquivos temporários
*.tmp
*.log

# Arquivos do sistema operacional
.DS_Store
Thumbs.db

# Dependências e configurações privadas
node_modules/
.env
```

### Registrando as alterações

1. Verifique quais arquivos foram criados.
2. Adicione os dois arquivos à área de preparação do Git.
3. Realize o primeiro commit do projeto.
4. Utilize uma mensagem de commit que descreva os arquivos adicionados.
5. Confira o histórico e verifique se não existem alterações pendentes.

**Sugestão de mensagem:** `Criação do README e configuração do gitignore`

## 4. Criando a branch develop

1. Confirme que você está na branch `main`.
2. Crie uma branch chamada `develop` a partir da `main`.
3. Acesse a branch `develop`.
4. Verifique se os arquivos `README.md` e `.gitignore` estão presentes.

A branch `develop` será a base para a criação das duas funcionalidades do sistema. Não é necessário criar novos arquivos ou commits nela nesta etapa.

## 5. Criando a branch feature/Cadastro

1. Confirme que você está na branch `develop`.
2. Crie uma branch chamada `feature/Cadastro` a partir dela.
3. Acesse a nova branch.
4. Crie o arquivo `produto.html` na raiz do projeto.
5. Copie o código HTML abaixo.
6. Abra a página no navegador e confira o formulário.

> Respeite exatamente o nome `feature/Cadastro`, inclusive a letra C maiúscula.

### Arquivo produto.html

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cadastro de Produtos</title>
    <style>
        * { box-sizing: border-box; }
        body {
            font-family: Arial, sans-serif;
            background: #eef2f7;
            margin: 0;
            padding: 30px 15px;
            color: #243247;
        }
        .container {
            max-width: 560px;
            margin: auto;
            background: white;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 5px 20px #00000015;
        }
        h1 { color: #1e40af; margin-top: 0; }
        p { color: #526174; }
        label {
            display: block;
            font-weight: bold;
            margin: 16px 0 6px;
        }
        input, select {
            width: 100%;
            padding: 11px;
            border: 1px solid #cbd5e1;
            border-radius: 6px;
            font: inherit;
        }
        .botoes { display: flex; gap: 10px; margin-top: 24px; }
        button {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 6px;
            color: white;
            font-weight: bold;
            cursor: pointer;
        }
        .cadastrar { background: #15803d; }
        .limpar { background: #64748b; }
    </style>
</head>
<body>
    <main class="container">
        <h1>Cadastro de Produtos</h1>
        <p>Preencha os dados do produto.</p>

        <form>
            <label for="codigo">Código do produto</label>
            <input type="text" id="codigo" name="codigo" required>

            <label for="descricao">Descrição</label>
            <input type="text" id="descricao" name="descricao" required>

            <label for="categoria">Categoria</label>
            <select id="categoria" name="categoria" required>
                <option value="">Selecione</option>
                <option>Informática</option>
                <option>Eletrônicos</option>
                <option>Acessórios</option>
                <option>Outros</option>
            </select>

            <label for="estoque">Quantidade em estoque</label>
            <input type="number" id="estoque" name="estoque" min="0" required>

            <label for="preco">Preço de venda (R$)</label>
            <input type="number" id="preco" name="preco" min="0.01" step="0.01" required>

            <div class="botoes">
                <button type="submit" class="cadastrar">Cadastrar</button>
                <button type="reset" class="limpar">Limpar</button>
            </div>
        </form>
    </main>
</body>
</html>
```

### Registrando a funcionalidade

1. Confirme que você está na branch `feature/Cadastro`.
2. Verifique a situação do repositório.
3. Adicione o arquivo `produto.html` à área de preparação.
4. Realize um commit.
5. Confira se o arquivo foi versionado corretamente.

**Sugestão de mensagem:** `Criação do formulário de cadastro de produtos`

## 6. Criando a branch feature/vendas

1. Retorne para a branch `develop`.
2. Observe que o arquivo `produto.html` não está presente nessa branch.
3. Crie uma nova branch chamada `feature/vendas` a partir da `develop`.
4. Acesse a branch `feature/vendas`.
5. Crie o arquivo `vendas.html` na raiz do projeto.
6. Copie o código HTML fornecido abaixo.
7. Abra a página no navegador e teste os campos.

> A branch `feature/vendas` deve ser criada a partir da `develop`, e não da `feature/Cadastro`.

### Arquivo vendas.html

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Registro de Vendas</title>
    <style>
        * { box-sizing: border-box; }
        body {
            font-family: Arial, sans-serif;
            background: #eef2f7;
            margin: 0;
            padding: 30px 15px;
            color: #243247;
        }
        .container {
            max-width: 560px;
            margin: auto;
            background: white;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 5px 20px #00000015;
        }
        h1 { color: #0f766e; margin-top: 0; }
        p { color: #526174; }
        label {
            display: block;
            font-weight: bold;
            margin: 16px 0 6px;
        }
        input, select {
            width: 100%;
            padding: 11px;
            border: 1px solid #cbd5e1;
            border-radius: 6px;
            font: inherit;
        }
        .botoes { display: flex; gap: 10px; margin-top: 24px; }
        button {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 6px;
            color: white;
            font-weight: bold;
            cursor: pointer;
        }
        .registrar { background: #0f766e; }
        .limpar { background: #64748b; }
    </style>
</head>
<body>
    <main class="container">
        <h1>Registro de Vendas</h1>
        <p>Informe os dados da venda.</p>

        <form>
            <label for="cliente">Nome do cliente</label>
            <input type="text" id="cliente" name="cliente" required>

            <label for="produto">Produto</label>
            <select id="produto" name="produto" required>
                <option value="">Selecione</option>
                <option>Teclado</option>
                <option>Mouse</option>
                <option>Monitor</option>
                <option>Headset</option>
            </select>

            <label for="quantidade">Quantidade</label>
            <input type="number" id="quantidade" name="quantidade" min="1" required>

            <label for="valor">Valor unitário (R$)</label>
            <input type="number" id="valor" name="valor" min="0.01" step="0.01" required>

            <label for="pagamento">Forma de pagamento</label>
            <select id="pagamento" name="pagamento" required>
                <option value="">Selecione</option>
                <option>Pix</option>
                <option>Dinheiro</option>
                <option>Cartão de crédito</option>
                <option>Cartão de débito</option>
            </select>

            <div class="botoes">
                <button type="submit" class="registrar">Registrar venda</button>
                <button type="button" class="limpar">Limpar</button>
            </div>
        </form>
    </main>
</body>
</html>
```

### Registrando a funcionalidade

1. Confirme que você está na branch `feature/vendas`.
2. Adicione o arquivo `vendas.html` à área de preparação.
3. Realize um commit.
4. Confira o histórico e a situação do repositório.

**Sugestão de mensagem:** `Criação do formulário de registro de vendas`

### Identificando o problema

Preencha alguns campos do formulário de vendas e clique no botão Limpar. Você perceberá que os campos não são limpos.

Esse erro é intencional. Não corrija o botão na branch `feature/vendas`. Vamos realizar a correção em uma branch específica.

> Os formulários são apenas exemplos de interface. Não possuem integração com banco de dados, não registram produtos ou vendas de verdade e não precisam de JavaScript nesta atividade.

## 7. Criando a branch fix/correcao

Imagine que recebemos a tarefa de corrigir o botão Limpar do formulário de vendas. A correção deverá ser feita em uma branch independente, criada a partir da `main`.

### Preparando a branch de correção

1. Verifique se todas as alterações da branch `feature/vendas` foram registradas em commit.
2. Retorne para a branch `main`.
3. Crie uma branch chamada `fix/correcao` a partir da `main`.
4. Acesse a branch `fix/correcao`.
5. Observe que o arquivo `vendas.html` não existe nela, pois ainda não realizamos nenhum merge.

### Obtendo o arquivo original sem realizar merge

Para corrigir o formulário, precisamos disponibilizar uma cópia do arquivo `vendas.html` na branch atual. Execute o comando abaixo **somente depois de confirmar que está na branch `fix/correcao`**:

```bash
git restore --source=feature/vendas -- vendas.html
```

Esse comando recupera apenas o conteúdo do arquivo `vendas.html` a partir da branch `feature/vendas` e o coloca na pasta de trabalho da branch atual. Ele não realiza merge, não modifica a branch de origem e não integra o histórico dela.

1. Confira se o arquivo `vendas.html` apareceu na pasta.
2. Adicione o arquivo à área de preparação.
3. Realize um commit antes de corrigir o botão, para registrar a versão original separadamente.

**Sugestão de mensagem:** `Inclusão da versão original do formulário de vendas para correção`

### Corrigindo o botão Limpar

Abra o arquivo `vendas.html` na branch `fix/correcao` e localize a seguinte linha:

```html
<button type="button" class="limpar">Limpar</button>
```

Substitua por:

```html
<button type="reset" class="limpar">Limpar formulário</button>
```

O atributo `type="reset"` faz com que o navegador restaure os valores iniciais dos campos do formulário. Como os campos deste formulário começam vazios ou com a opção Selecione, o efeito será limpar os dados preenchidos.

### Registrando a correção

1. Salve o arquivo.
2. Abra a página no navegador.
3. Preencha alguns campos e clique no botão Limpar formulário.
4. Confirme que os campos retornaram ao estado inicial.
5. Verifique a alteração realizada antes de registrá-la no Git.
6. Adicione o arquivo modificado à área de preparação.
7. Realize um novo commit.
8. Confira o histórico da branch.

**Sugestão de mensagem:** `Correção do botão de limpeza do formulário de vendas`

> A versão original do botão deverá continuar na branch `feature/vendas`. Apenas a branch `fix/correcao` deverá possuir o botão corrigido.

## 8. Conferindo a estrutura do repositório local

Ao concluir as etapas anteriores, você deverá possuir exatamente cinco branches locais:

1. `main`
2. `develop`
3. `feature/Cadastro`
4. `feature/vendas`
5. `fix/correcao`

### Organização das branches

```mermaid
flowchart TD
    M[main] --> D[develop]
    D --> C[feature/Cadastro]
    D --> V[feature/vendas]
    M --> F[fix/correcao]
    V -. Cópia de vendas.html .-> F
```

As setas contínuas representam a origem das branches. A seta pontilhada representa somente a cópia do arquivo `vendas.html`, e não um merge. Este é um esquema de criação, não o grafo exato de commits do Git.

### Arquivos esperados em cada branch

| Branch | README.md | .gitignore | produto.html | vendas.html |
| --- | :---: | :---: | :---: | --- |
| `main` | ✅ | ✅ | ❌ | ❌ |
| `develop` | ✅ | ✅ | ❌ | ❌ |
| `feature/Cadastro` | ✅ | ✅ | ✅ | ❌ |
| `feature/vendas` | ✅ | ✅ | ❌ | Versão original |
| `fix/correcao` | ✅ | ✅ | ❌ | Versão corrigida |

### Histórico esperado

| Commit | Branch em que a alteração foi criada |
| --- | --- |
| Criação dos arquivos iniciais | `main` |
| Criação do formulário de produtos | `feature/Cadastro` |
| Criação do formulário de vendas | `feature/vendas` |
| Inclusão da versão original do formulário de vendas | `fix/correcao` |
| Correção do botão Limpar | `fix/correcao` |

A branch `develop` compartilha o commit inicial com a `main`, pois ainda não recebeu alterações próprias. As demais branches também possuem esse commit em seu histórico.

## 9. Criando o repositório no GitHub

1. Acesse sua conta no [GitHub](https://github.com/).
2. Crie um novo repositório com o nome `revisao01`.
3. Escolha a visibilidade conforme a orientação do professor. Se for privado, conceda acesso ao professor para avaliação.
4. Não selecione a criação automática do `README.md`, do `.gitignore` ou de uma licença. Nosso projeto local já possui os arquivos necessários.
5. Finalize a criação do repositório remoto vazio.
6. Copie a URL do repositório remoto.

## 10. Publicando as branches no GitHub

1. Retorne ao Visual Studio Code.
2. Acesse a branch `main`.
3. Configure o repositório remoto com o nome `origin`, utilizando a URL copiada do GitHub.
4. Confira se o endereço remoto está correto.
5. Publique primeiro a branch `main` no GitHub.
6. Publique também as outras quatro branches: `develop`, `feature/Cadastro`, `feature/vendas` e `fix/correcao`.
7. Verifique se a branch padrão do repositório no GitHub é a `main`.
8. Acesse o GitHub pelo navegador e confirme que as cinco branches estão disponíveis no seletor de branches.

Você poderá publicar as branches individualmente ou utilizar o recurso do Git para enviar todas as branches locais de uma só vez, após publicar a `main`. A escolha do comando faz parte da revisão.

> Publicar uma branch no GitHub não significa realizar merge. Não utilize a opção Compare & pull request nem integre as branches nesta atividade.

## 11. Validação final

Antes de entregar, marque cada item concluído.

- [ ] Criei a pasta `revisao01` e inicializei o repositório Git.
- [ ] A branch principal está com o nome `main`.
- [ ] Criei o `README.md` com meu nome e o `.gitignore`.
- [ ] Criei a branch `develop` a partir da `main`.
- [ ] Criei a branch `feature/Cadastro` a partir da `develop`.
- [ ] Criei e registrei o arquivo `produto.html` na branch correta.
- [ ] Criei a branch `feature/vendas` a partir da `develop`.
- [ ] Criei e registrei o arquivo `vendas.html` com o botão original.
- [ ] Criei a branch `fix/correcao` a partir da `main`.
- [ ] Registrei a versão original do arquivo de vendas e, em um novo commit, a correção do botão.
- [ ] Testei a limpeza dos campos na versão corrigida.
- [ ] Criei o repositório `revisao01` no GitHub.
- [ ] Publiquei as cinco branches no GitHub.
- [ ] Confirmei que os arquivos estão nas branches corretas.
- [ ] Não realizei nenhum merge nem Pull Request.
- [ ] O repositório local não possui alterações pendentes.

## 12. Entrega da atividade

Entregue o link do repositório `revisao01` criado na sua conta do GitHub.

Exemplo de formato:

```text
https://github.com/SEU_USUARIO/revisao01
```

O professor deverá conseguir acessar todas as cinco branches, consultar os commits e verificar o conteúdo de cada arquivo.

## 13. Questões de revisão

Após concluir a prática, reflita sobre as seguintes questões:

1. Qual é a diferença entre um repositório local e um repositório remoto?
2. Por que criamos as branches de funcionalidades a partir da `develop`?
3. Por que o arquivo `produto.html` não aparece na `main`?
4. Por que precisamos recuperar o arquivo `vendas.html` para realizar a correção na branch `fix/correcao`?
5. Qual é a diferença entre publicar uma branch e realizar merge entre branches?
6. Qual é a importância de registrar a versão original e a correção em commits separados?

## Considerações finais

O Git não serve apenas para guardar códigos. Ele nos permite organizar o desenvolvimento, acompanhar alterações e trabalhar em funcionalidades e correções de maneira independente.

Nesta revisão, o mais importante não é apenas chegar ao resultado final, mas compreender por que cada arquivo está em determinada branch e como podemos acompanhar a evolução de um projeto por meio dos commits.

**Bom trabalho e bons commits!**

**Prof. Éder Silva**
