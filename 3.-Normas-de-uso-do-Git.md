O sistema é construído por diferentes alunos. Para que ele possa seguir padrões, é necessário estabelecer algumas normas básicas usadas diariamente.

## 1 Criando branches

Uma branch é uma "cópia" dos arquivos do projeto. É como abrir o Windows Explorer, ir até à pasta do projeto, dar um CTRL+C em todos os arquivos, criar uma nova pasta chamada "Projeto (2)" e dar um CTRL+V dentro desta nova pasta.

Nós usamos o branch quando queremos implementar alguma coisa nova no projeto, mas não queremos mexer no código original (que já funciona) ainda.

Toda branch tem um nome. A forma como você nameia a sua branch deve obedecer às seguintes normas:

1. Toda branch deve possuir um prefixo, descrevendo seu tipo; e um nome, descrevendo o que ela faz. Ambos separados por uma barra simples. Um exemplo seria: `correc/emprestimo-livro-vencimento-incorreto`.
2. O prefixo deve ser `correc`, `funcio` ou `refat`. O significado de cada um é explicado mais abaixo.
3. O nome pode ser o que você preferir. Dê o máximo para que o nome seja claro e, ao mesmo tempo, não tão grande. Você pode omitir artigos e preposições do nome para deixá-lo mais curto.

### 1.1 Os prefixos das branches

Os prefixos ajudam o time a identificar qual o tipo do commit antes mesmo de precisar olhar o código que foi alterado pela branch. Isso pode facilitar muito no dia-a-dia, especialmente se você está procurando por um commit específico na lista de todos os commits do projeto (que pode ser bem grande).

Os prefixos têm os seguintes significados:

1. `correc` - quando a sua branch faz uma correção de algum código que estava incorreto
2. `funcio` - quando a sua branch adiciona uma nova funcionalidade - que não existia antes - no sistema
3. `refat` - quando a sua branch está apenas refatorando um código existente, sem tirar ou adicionar nenhuma funcionalidade
4. `planej` - quando a sua branch está apenas mudando algum arquivo isolado, referente ao planejamento do projeto (geralmente usado apenas pelo arquiteto)

Para exemplificar, supomos que a equipe percebeu que sempre que um livro é emprestado, a data de vencimento que é salva no banco de dados é sempre de 5 dias depois. Porém, foi acordado pela equipe que o correto é ser 7 dias depois. Se não está funcionando como deveria, é um bug. Sempre que um commit corrige um **bug**, você deve usar o prefixo `correc`.

## 2 Escrevendo mensagens de commits

As mensagens de commit devem seguir um padrão bem similar os nomes das branches. Uma mensagem de commit precisa começar um prefixo e, em seguida, uma breve descrição (de até 45 caracteres, sem contar o prefixo) do que o commit altera no código.

### 2.1 Os prefixos dos commits

Os prefixos **são os mesmos prefixos de nomeação de branches**. Ou seja, `correc`, `funcio`, `refat` e `planej`. A única diferença é que você não divide o prefixo e a mensagem com uma barra, mas com dois pontos.

O fato de você ter uma branch com o nome `correc/minha-correcao` **não impede** que você tenha vários commits com prefixos diferentes. Ou seja, você pode ter commits com prefixos `correc` e `refat` num mesmo branch.

`correc: altera vencimento de 5 para 7 dias depois`
`refat: aplica padrão Strategy`

### 2.2 As mensagens dos commits

Praticamente todo commit começa com um verbo. Esse verbo precisa estar sempre no **presente**, e não no passado. Ou seja, `altera` ao invés de `alterado`. Isso não é regra, mas é um bom padrão para mensagens de commit.