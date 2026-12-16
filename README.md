# Site da Jornada

O site da Jornada da Liga Sudoers: **https://sudoers-ai.github.io/**

É só apresentação. Mostra a Jornada de um Mestre dos Dados no nível máximo, para você ver a interface e ler o
passo a passo de cada disciplina. Aqui nada roda: não há terminal, Docker nem entrega.

Para fazer de verdade, instale a Jornada na sua máquina. É a etapa 1 de
[Primeiros passos](https://github.com/sudoers-ai/jornada_primeiros_passos/blob/main/trilha/01_sua_maquina/README.md).

💬 [Grupo da Liga no WhatsApp](https://chat.whatsapp.com/H4YLXAEe17L5ZasNJ1jmXf)

## Como o site é publicado

O GitHub Actions ([publicar.yml](.github/workflows/publicar.yml)) baixa o [jornada_app](https://github.com/sudoers-ai/jornada_app),
clona de novo cada disciplina do catálogo e gera o site com `python3 -m jornada.site --mestre mestre.json`. Ele publica:

- a cada push neste repositório;
- todo dia às 6h (Brasília), para pegar os roteiros novos das disciplinas;
- quando alguém clica em **Run workflow**, na aba Actions.

O GitHub desliga a rodada diária de um repositório sem nenhum commit há 60 dias. Se o site parar de atualizar,
clique em **Run workflow** ou faça um commit aqui.

## mestre.json

Só o que o site já mostra do Mestre: nome, brasão, código de herói e os certificados emitidos. Nunca o e-mail.
Para atualizar, na máquina do Mestre, com a Jornada instalada:

```bash
cd ~/.local/share/jornada
JORNADA_CONFIG=<pasta com o cadastro do Mestre> python3 -m jornada.site --exportar-mestre mestre.json
```

Depois, troque o `mestre.json` deste repositório pelo novo e faça o commit: o site se publica sozinho.
