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
- Exercícios: escolha, montar frases, ligar pares e escuta. Cada lição dá 5 corações.
- Vocabulário salvo que guarda a frase e a lição de origem.
- Praticar: revisão com repetição espaçada, treino de escuta e treino de montar frases.
- Perfil com nível, estatísticas, conquistas e preferências.

Todos os diálogos, personagens e ilustrações são originais.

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
- Cada história tem um campo `mode` (`inspired`, `breakdown` ou `real`), já preparado para a futura biblioteca de cenas.

## Próximas fases

- Fase 2: catálogo de cenas com legendas, áudio repetido e revisão inteligente.
- Fase 3: conversação com IA, avaliação de pronúncia e histórias adaptativas.
- Fase 4: desafios, clubes de estudo e ranking.
