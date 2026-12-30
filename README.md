# Diário de Estudos — BACEN | Perfil 3: Inteligência de Dados

Aplicação web estática para acompanhar a preparação para o concurso de Auditor do Banco Central do Brasil — Perfil 3.

## Funcionalidades

- Painel com horas, questões, aproveitamento e sessões registradas.
- Acompanhamento de tópicos por disciplina.
- Distribuição de pontos das disciplinas.
- Rotina semanal sugerida e fases até a prova.
- Registro de sessões de estudo.
- Histórico com exclusão individual e exportação CSV.
- Tema claro/escuro.
- Persistência local no navegador via `localStorage`.

## Como executar

Não precisa instalar dependências nem configurar servidor.

1. Baixe/clique em `index.html` ou abra-o no navegador.
2. Para publicar, envie `index.html`, `styles.css`, `app.js` e este `README.md` para um repositório GitHub.
3. (Opcional) Ative GitHub Pages: **Settings → Pages → Deploy from a branch**, selecione `main` e `/ (root)`.

## Estrutura

```text
.
├── index.html
├── styles.css
├── app.js
└── README.md
```

## Armazenamento e privacidade

Os dados são armazenados apenas no `localStorage` do navegador e do dispositivo em uso. Não existe login, sincronização entre dispositivos ou integração com Supabase nesta versão. Limpar os dados do navegador pode apagar os registros. Use a opção **Exportar CSV** para manter uma cópia do histórico.

## Conteúdo do edital

A distribuição de pontos exibida foi organizada a partir do planejamento do Perfil 3 discutido para este projeto. Os tópicos são uma estrutura inicial de acompanhamento e devem ser conferidos com o conteúdo programático integral do edital oficial. A rotina semanal de 3h/dia é uma sugestão, não uma exigência.

## Personalização

- Para alterar disciplinas e tópicos, edite o array `subjects` em `app.js`.
- Para alterar a rotina semanal, edite `routine`.
- Para alterar as fases, edite `phases`.
- Para alterar a data da prova, edite `EXAM_DATE` e a data exibida em `index.html`.

## Licença

Escolha uma licença antes de distribuir o projeto. Se for publicar como código aberto, uma opção comum é MIT.
