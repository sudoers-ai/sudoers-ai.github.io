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

## A Galeria dos Heróis e o `herois.json`

A [Galeria dos Heróis](https://sudoers-ai.github.io/#/herois) mostra os Guardiões fundadores da lenda (fixos no
app) e, logo abaixo, os Heróis da Liga. Esses Heróis vêm do `herois.json` na raiz deste repositório,
publicado em **https://sudoers-ai.github.io/herois.json**.

**O `herois.json` é do Cogno.** Ele o gera inteiro a partir do cadastro e o envia por um pull request, que o
dono aprova. Não o edite à mão aqui. O formato (que o Cogno mantém):

```json
{
  "versao": 1,
  "atualizado_em": "AAAA-MM-DD",
  "herois": [
    { "codigo": "LIGA-XXXXXX", "nome": "nome de herói", "titulo": "um título da Liga",
      "github": "usuario ou ausente", "padrinho": "LIGA-… ou null na raiz", "selo": "8 caracteres",
      "desde": "AAAA-MM-DD" }
  ]
}
```

O `selo` tem 8 caracteres que só o Cogno reconhece: a página mostra «Selo XXXXXXXX: confira com o Cogno».
O `herois.exemplo.json` deste repositório é só para os testes; o site não o usa.

## Crie sua página de Herói

Cada Herói validado pode ter a própria página, igual à do site, por um **fork**:

1. **Faça o fork** deste repositório com o nome `<seu-usuario>.github.io` (o site do fork fica em
   `https://<seu-usuario>.github.io/`).
2. **Preencha o `heroi.json`** na raiz, com a sua identidade:

   ```json
   {
     "nome": "seu nome de herói",
     "titulo": "Guardião Sênior",
     "brasao": { "emblema": 0, "cor": 0 },
     "frase": "até 80 caracteres",
     "codigo": "LIGA-XXXXXX",
     "selo": "o selo de 8 que o Cogno lhe deu"
   }
   ```

   O `titulo` é um dos títulos da Liga: Recruta, Guardião Iniciante, Guardião Júnior, Guardião Pleno,
   Guardião Sênior, Mestre da jornada ou Mestre dos Dados (não o nome de uma disciplina). Ele só aparece
   enquanto a página está «declarada»: quem sobe o título de alguém é só o Cogno, então, assim que a página
   é validada, o título mostrado passa a ser o do registro (`herois.json`), não o do seu `heroi.json`.

3. **Preencha o `mestre.json`** com o seu progresso (é de onde a página o lê, igual ao do Mestre). Na sua
   máquina, com a Jornada instalada e o seu cadastro:

   ```bash
   cd ~/.local/share/jornada
   JORNADA_CONFIG=<pasta com o seu cadastro> python3 -m jornada.site --exportar-mestre mestre.json --heroi
   ```

   O `--heroi` aqui faz a exportação sair **sem o token dos certificados e sem o nome do cadastro** (o seu
   nome de herói vem do `heroi.json`). Troque o `mestre.json` do fork por esse.
4. **Ligue o GitHub Pages** do fork (Settings → Pages → GitHub Actions). O workflow usa o `heroi.json` quando
   ele existe; sem ele, publica o site normal da Liga.
5. **Mande o link** (`https://<seu-usuario>.github.io/`) ao Cogno. Quando o seu código estiver no
   `herois.json` e o `github` do registro for o seu usuário, a sua página mostra **«Herói validado pelo
   Cogno»**; até lá, **«declarado»**. A galeria passa a apontar para a sua página.
