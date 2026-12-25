# Regras deste site

A escrita do currículo (diagnóstico, palavras-chave, ordem, honestidade dos fatos) segue a skill `/curriculo`.
Aqui ficam só as regras deste repositório. Se as duas divergirem, vale a skill.

## Modelos

- **Clássico** (1 página, fundo branco, uma coluna): vai para e-mail, formulário e triagem automática.
- **Moderno** (2 páginas, escuro): portfólio, LinkedIn e conversa com a área técnica. Não serve para triagem, porque
  a grade de cartões embaralha a ordem do texto extraído.
- Os dois contam os mesmos fatos, na mesma ordem.

## Página e PDF

- No clássico, o que não cabe em 1 página leva a classe `so-web` e aparece só no site.
- Fontes estáticas, um arquivo por peso. Fonte variável vira Type 3 no PDF do Chrome.
- PDF pela impressão do navegador, com gráficos de fundo.

## Repositório público

- Telefone não entra aqui. Ele vai no arquivo enviado à empresa.
- Um projeto só recebe link quando o repositório tem README na raiz e diz de onde vêm os dados.
- Número de projeto com base sintética é apresentado como tal.

## Nova vaga

1. Criar `vaga/<empresa>` a partir da versão mais próxima.
2. Rodar `/curriculo` com o anúncio da vaga.
3. Gerar os dois PDFs, conferir 1 e 2 páginas, e checar `pdftotext` e `pdffonts`.
4. Atualizar o README da branch.
