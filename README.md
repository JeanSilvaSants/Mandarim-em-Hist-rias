# Mandarim em Histórias

Aprenda mandarim simplificado (简体中文) através de histórias originais, com uma trilha gamificada no estilo de um curso.

## Fase 1 (MVP)

- Cadastro rápido: nome, meta diária e preferência de pinyin.
- Início com sequência de dias, XP, meta diária e progresso da jornada.
- Trilha "Temporada 1 · Xangai": 6 episódios com 2 lições cada (o 7º aparece como "em breve").
  - O primeiro encontro (A1)
  - Planos para o jantar (A1)
  - O novo emprego (A2)
  - A mensagem inesperada (A2)
  - O segredo revelado (A2)
  - Perdida em Xangai (A2)
  - Uma noite no hotel (em breve)
- Ciclo de cada lição: Assista → Compreenda → Descubra → Pratique → Fale → Revise.
- Diálogos em caracteres simplificados, pinyin opcional e tradução em português, com cores por tom.
- Exercícios: escolha, montar frases, ligar pares, escuta, lacuna e verdadeiro ou falso. Cada lição dá 5 corações.
- Vocabulário salvo que guarda a frase e a lição de origem.
- Praticar: revisão com repetição espaçada, treino de escuta e treino de montar frases.
- Perfil com nível, estatísticas, conquistas e preferências.

Todos os diálogos, personagens e ilustrações são originais.

## HSK 2: Temporada 2 · O relógio de Pequim

- 15 episódios com 2 lições cada, na mesma ordem das 15 lições do livro *HSK Standard Course 2*. O livro é a referência de vocabulário e gramática; diálogos, exercícios e desenhos são originais.
- Todas as lições ficam abertas, para o aluno entrar no ponto em que está no livro.
- 181 palavras e expressões, com lista própria em Vocabulário › Lista HSK 2.
- Dois tipos novos de exercício: completar a lacuna e julgar 对 / 错.
- Simulado com 20 questões (7 de escuta, 8 de leitura, 5 de escrita), correção no fim e indicação do que revisar. É um treino no estilo da prova, não uma cópia do formato oficial.
- O livro segue o HSK 2.0 (300 palavras acumuladas).

## HSK 2 novo: Temporada 3 · Ano Novo em família

- O HSK 3.0, aplicado desde dezembro de 2026, pede 500 palavras no nível 2 (300 do nível 1 e 200 novas).
- 9 episódios com 2 lições cada trazem as 194 palavras da lista oficial que ainda faltavam.
- Vocabulário › Lista HSK 2 mostra a lista oficial completa, com a lição em que cada palavra aparece.
- `HSK30` guarda a lista do programa de 2025, conferida em dois pacotes npm independentes (`@leonsilicon/hsk3.1` e `hsk3.1-syllabus`).

## Como rodar

O app é uma página única (`index.html`) em JavaScript puro, sem etapa de build. Abra o arquivo no navegador ou sirva a pasta:

```bash
npx serve .
```

O progresso fica no `localStorage`. Quando o app roda como artifact do Claude, ele também sincroniza com a conta do usuário.

## Estrutura do conteúdo

O conteúdo fica separado da interface, no topo do script em `index.html`:

- `G`: glossário (palavra → pinyin por sílaba, significado).
- `STORIES`: episódios → lições, cada uma com `lines`, `vocab`, `gram`, `und`, `ex` e `speak`.
- `HSK2`: episódios da Temporada 2, no mesmo formato. Os atalhos `xC`, `xO`, `xF`, `xJ` e `xL` criam os exercícios, sempre com a resposta certa em primeiro lugar. `gram` aceita um item ou uma lista, e `cult` é uma nota cultural opcional.
- `SEASONS`: temporadas; `free: true` deixa todas as lições abertas.
- Nas frases, cada palavra separada por espaço precisa existir em `G`.
- Cada história tem um campo `mode` (`inspired`, `breakdown` ou `real`), já preparado para a futura biblioteca de cenas.

## Próximas fases

- Fase 2: catálogo de cenas com legendas, áudio repetido e revisão inteligente.
- Fase 3: conversação com IA, avaliação de pronúncia e histórias adaptativas.
- Fase 4: desafios, clubes de estudo e ranking.
