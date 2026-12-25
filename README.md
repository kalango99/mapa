# mapa

**Troca `hub` por `diagram` no link do GitHub, e o projeto inteiro vira um mapa.**

Aqui estão os dois truques do Reel e o pedido pronto. Funciona com qualquer projeto público, de graça e sem criar conta.

## 1. Ver o mapa: `hub` vira `diagram`

No link do projeto, apaga o `hub` e escreve `diagram`:

| Antes | Depois |
|---|---|
| `github.com/kalango99/remoto` | [`gitdiagram.com/kalango99/remoto`](https://gitdiagram.com/kalango99/remoto) |

Cada caixa é uma parte do projeto, e as linhas mostram como uma conversa com a outra. Clicou na caixa, abre o arquivo dela.

<img src="mapa-do-remoto.png" width="560" alt="O mapa do projeto Remoto, feito pelo GitDiagram: caixas agrupadas por cor e ligadas por linhas">

Se ninguém pediu o mapa daquele projeto ainda, o site faz na hora e demora um pouco. Há um limite de mapas novos de graça.

## 2. Virar um texto só: `hub` vira `ingest`

| Antes | Depois |
|---|---|
| `github.com/kalango99/remoto` | [`gitingest.com/kalango99/remoto`](https://gitingest.com/kalango99/remoto) |

O projeto vira um texto só. Clica em **Copy all** para copiar tudo.

## 3. O pedido pronto

Cola o texto do projeto numa conversa nova do Claude e, embaixo, este pedido:

```text
Leia tudo e me explique este projeto como se eu nunca tivesse programado
```

Foi esse que eu usei no Reel. A resposta para o Remoto começou assim:

> **Remoto** deixa você conversar, pelo celular, com o Claude que trabalha no seu PC.

## Cuidados

- **O mapa é feito por IA.** Na dúvida, abre o arquivo e confere.
- **Projeto muito grande não cabe de uma vez.** O [Gitingest](https://gitingest.com) mostra o tamanho em `Estimated tokens`:

  | Projeto | Arquivos | Tokens |
  |---|---|---|
  | kalango99/remoto | 45 | 73,9 mil |
  | microsoft/markitdown | 162 | 247,9 mil |
  | cjpais/handy | 413 | 1,1 milhão |

  Se não couber, copia só a pasta ou o arquivo que você quer entender.
- **Só projeto público.** Código fechado, de empresa ou de cliente não vai para site de outra pessoa.
- **Entender não é o mesmo que confiar.** Antes de instalar um projeto, olha quem fez e o que ele pede.

## De quem são as ferramentas

- [GitDiagram](https://github.com/ahmedkhaleel2004/gitdiagram), código aberto, licença MIT.
- [Gitingest](https://github.com/coderamp-labs/gitingest), código aberto, licença MIT.

São projetos de outras pessoas, sem ligação comigo. Testado em 25 de dezembro de 2026; se um dos sites mudar, vale o que estiver na página dele.

[@marcos.kalango](https://www.instagram.com/marcos.kalango/)
