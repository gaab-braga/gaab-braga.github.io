# Técnicas de currículo

Regras usadas para escrever cada versão. Até dez/2026 elas só apareciam nas mensagens de commit;
o commit de origem está entre parênteses.

## Palavras

1. **Vocabulário da vaga.** Título, resumo e nomes das seções usam os termos do anúncio, quando existe fato que os
   sustente (`5b223a6`, `b4cae0c`).
2. **Verbo + entrega + ferramenta + resultado.** "Construí o pipeline em Python, com mais de 600 testes", e não
   "responsável por pipelines" (`5b223a6`, `a44bc89`).
3. **Resumo com trajetória.** De 3 a 5 linhas contando o que foi feito e onde. As ferramentas ficam nos itens e na
   lista do fim (`70e690a`).
4. **Primeira pessoa sem "eu".** "Criei", "mantenho", "automatizei".
5. **Números que medem resultado.** Antes e depois, efeito no negócio ou cobertura de testes, não tamanho de equipe
   ou quantidade de ferramentas (`11b7dcb`).
6. **O mais relevante primeiro.** A ordem de itens, projetos e certificados muda em cada vaga (`11b7dcb`).

## Fatos

7. **Nenhum fato novo.** Adaptar é escolher, ordenar e nomear, nunca acrescentar (`5b223a6`).
8. **Número só com fonte.** Métrica de projeto precisa bater com o README ou com um script do repositório; se houver
   dúvida, sai até ser conferida (`65614d8`).
9. **Papel do tamanho certo.** Estágio aparece como estágio, e "pipelines financeiros" não vira "a área de dados"
   (`0ecdb44`, `583e89c`).
10. **Uso e estudo separados.** O que veio só de curso leva "(curso)" ou "exercícios da especialização".
11. **Contexto do número.** Base sintética, projeto pessoal e resultado de teste são ditos como tal.

## Formato

12. **Dois modelos.** O clássico (1 página, fundo branco, uma coluna) vai para e-mail, formulário e triagem automática.
    O moderno (2 páginas, escuro) vai para o site, o LinkedIn e a conversa com a área técnica.
13. **Uma página no clássico.** O que não cabe leva a classe `so-web` e aparece só na página (`a44bc89`).
14. **Fontes estáticas.** Um arquivo por peso. Fonte variável vira Type 3 no PDF do Chrome, o que atrapalha a leitura
    do texto por máquina (`a950563`). A partir da versão da Engesoftware vale também para o moderno.
15. **Links nos projetos e nos certificados**, para quem lê poder conferir.

## O que deixamos de usar

- Resumo como lista de termos (trocado em `70e690a`).
- Nível de inglês acima do real (corrigido em `583e89c`).
- Certificado de curso apresentado como certificação oficial: a seção se chama "Certificados".

## Antes de enviar

- [ ] Cada termo do anúncio que está no currículo tem um fato ou projeto por trás.
- [ ] O clássico tem 1 página e o moderno tem 2, sem texto cortado.
- [ ] `pdftotext` devolve o texto na ordem certa e `pdffonts` não lista as fontes do texto como Type 3.
- [ ] Links, datas e cidade conferidos.
- [ ] README da branch atualizado.
