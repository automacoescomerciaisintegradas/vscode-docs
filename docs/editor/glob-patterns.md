---
ContentId: c2d81f09-3c24-4659-8aa0-9ca24ef4950d
Data de aprovação: 07/08/2025
MetaDescription: Referência de padrões glob do Visual Studio Code
---
# Referência de Padrões Glob

O Visual Studio Code usa padrões glob em muitos componentes. Exemplos incluem definir inclusões/exclusões de arquivos e pastas em recursos como [Pesquisa](/docs/editing/codebasics.md#advanced-search-options), ocultar arquivos do Explorador de Arquivos ou marcá-los como somente leitura e configurar associações de arquivos específicas da linguagem de programação.

## Sintaxe do padrão Glob

O VS Code suporta a seguinte sintaxe glob:

* `/` para separar segmentos de caminho
* `*` para corresponder a zero ou mais caracteres em um segmento de caminho
* `?` para corresponder a um caractere em um segmento de caminho
* `**` para corresponder a qualquer número de segmentos de caminho, incluindo nenhum
* `{}` para agrupar condições (por exemplo, `{**/*.html,**/*.txt}` corresponde a todos os arquivos HTML e de texto)
* `[]` para **declarar** um intervalo de caracteres a serem correspondidos (`example.[0-9]` para corresponder a `example.0`, `example.1`, …)
* `[!...]` para negar um intervalo de caracteres a serem correspondidos (`example.[!0-9]` para corresponder a `example.a`, `example.b`, mas não a `example.0`)

**Observação:** Os caminhos são separados por `/` e não por `\`, mesmo no Windows. Mas, quando aplicados, os padrões glob corresponderão a caminhos com barras e contrabarras.

## Casos especiais

Os padrões glob na visualização de Pesquisa funcionam de forma diferente do que em configurações como `setting(files.exclude)` e `setting(search.exclude)`. Nas configurações, você deve usar `**/example` para corresponder a uma pasta chamada `example` na subpasta `folder1/example` em seu espaço de trabalho. Na visualização de Pesquisa, o prefixo `**` é assumido. Os padrões glob nessas configurações são sempre avaliados em relação ao caminho da pasta do espaço de trabalho.

## Perguntas comuns

### Por que os padrões glob não oferecem suporte ao recurso X ou Y?

Implementamos nossa própria [biblioteca de correspondência de glob](https://github.com/microsoft/vscode/blob/main/src/vs/base/common/glob.ts) com o objetivo de fornecer desempenho ideal para a maioria dos padrões típicos. Se você espera que uma determinada sintaxe glob seja suportada, pode relatar um problema com seu caso de uso.

### Por que meu padrão glob não funciona?

Certifique-se de que, no Windows, você esteja usando `/` para separar caminhos e não `\`. Os padrões glob no VS Code exigem `/` para separar caminhos, mas ambos corresponderão a `/` e `\` em caminhos.

Se você estiver tentando corresponder literalmente a um caractere especial como `[` ou `]`, escape-o colocando o caractere especial entre colchetes (intervalo de caracteres únicos) para evitar que seja interpretado na correspondência de padrões. Barras invertidas não escapam delas. Por exemplo, para corresponder a arquivos em `src/routes/post/[id]/`, você usaria o padrão `src/routes/post/[[]id[]]/**`.
