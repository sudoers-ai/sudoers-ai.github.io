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
    { "codigo": "LIGA-XXXXXX", "nome": "nome de herói", "status": "heroi",
      "titulo": "um título da Liga", "github": "usuario", "padrinho": "LIGA-… ou null na raiz",
      "selo": "8 caracteres", "desde": "AAAA-MM-DD" },
    { "codigo": "LIGA-YYYYYY", "nome": "nome de herói", "status": "aluno", "titulo": "um título da Liga",
      "github": "usuario", "padrinho": "LIGA-… ou null", "desde": "AAAA-MM-DD" }
  ]
}
```

O campo `status` é `heroi` ou `aluno`. O Cogno inclui no **aluno** os campos `codigo`, `nome` de herói,
`titulo`, `padrinho`, `status` e `github` (quando informado); um **Herói** leva também o `selo`. O `github` é
o que prova a página: em qualquer estado, a página só é reconhecida se o `github` do registro for o dono do
fork. O `selo` tem 8 caracteres que só o Cogno reconhece: a página mostra «Selo XXXXXXXX: confira com o
Cogno». A Galeria dos Heróis mostra só quem tem `status: "heroi"`. O `herois.exemplo.json` deste repositório é só para os testes;
o site não o usa.

## Crie a sua página

Qualquer pessoa da Liga pode ter a própria página, igual à do site, por um **fork** — não só os Heróis. A
página mostra um de quatro estados, conforme o `herois.json` do Cogno e o dono do fork (o `<usuario>` de
`<usuario>.github.io`):

Em todos os estados, o `github` do registro precisa ser o dono do fork; sem isso, a página é «não reconhecida».

- **✓ Herói validado pelo Cogno** — `status: "heroi"` e o `github` do registro é o dono do fork. Mostra o
  título do registro e a linhagem até Sudoers.
- **Aluno da Liga · afilhado de <padrinho>** — `status: "aluno"`, `github` do dono e com padrinho. Mostra a
  linhagem até Sudoers e o título do registro, se houver.
- **Aluno da Liga · sem padrinho** — `status: "aluno"`, `github` do dono e sem padrinho.
- **Página não reconhecida pela Liga** — o código não está no `herois.json`, ou o `github` do registro é de
  outra pessoa (ou falta). Só o estado de Herói mostra «Herói» e título declarado.

Passo a passo:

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
   Guardião Sênior, Mestre da jornada ou Mestre dos Dados (não o nome de uma disciplina). Ele vale só
   enquanto a Liga não valida a página: quem sobe o título de alguém é só o Cogno, então, quando a página é
   validada, o título mostrado é o do registro (`herois.json`), não o do seu `heroi.json`.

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
5. **Mande o link** (`https://<seu-usuario>.github.io/`) ao Cogno. Quando o seu código entrar no
   `herois.json`, a página passa a mostrar o estado certo (acima). A Galeria só aponta para quem é Herói.

## Como virar Herói

Tudo começa num padrinho. Você entra na Liga pelo [«Entrar na Liga»](https://sudoers-ai.github.io/#/entrar) —
o certificado de aluno, para começar a Jornada. Para virar Herói você precisa já ser **Aspirante** (título 1 ou
mais) e ter a aprovação do seu padrinho: o Cogno confirma, libera os grupos de curso e responde com o seu
**código de Herói** (um `BRASAO-`). **O título sobe com a aprovação do seu padrinho e nunca passa o dele.**

No site, em **[Certificado de Herói](https://sudoers-ai.github.io/#/heroi)**, cole esse código: o site confere
que o código de herói dentro dele é o mesmo do seu cadastro (guardado só no seu navegador) e mostra o seu
Certificado de Herói (nome de herói, título, padrinho e data), para baixar como imagem.
