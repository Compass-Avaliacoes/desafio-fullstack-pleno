# Desafio — Desenvolvedor(a) Full Stack Pleno | Compass Avaliações

> **Antes de começar:** clique em **Use this template → Create a new repository**,
> crie o repositório na **sua conta** como **Private** e adicione como colaborador
> o usuário do GitHub informado na mensagem do convite (Settings → Collaborators).
> Depois, responda a mensagem com o link do seu repositório.

Na Compass, bancos pedem avaliações de imóveis e cada avaliação começa
com uma vistoria. Construa uma pequena aplicação de agenda de vistorias.

Não esperamos tudo perfeito em 6 horas. Priorize e explique neste README
o que ficou de fora e por quê.

## API (Node.js + TypeScript)

- `POST /vistorias` — cria uma vistoria com `endereco`, `cidade`, `uf`,
  `tipo_imovel`, `data_desejada` e `id_externo` (o identificador do pedido
  no sistema do banco). Valide o corpo e responda 400 com mensagens claras.
- **Idempotência:** o mesmo `id_externo` não pode criar uma segunda vistoria.
  Devolva a vistoria que já existe.
- `GET /vistorias` — lista com filtros por `status` e `cidade`, e paginação.
- `PATCH /vistorias/:id/status` — muda o status respeitando as regras:
  `agendada` → `realizada` ou `cancelada`. `realizada` e `cancelada` não mudam mais.
  Uma transição inválida responde 409.
- Banco relacional (SQLite ou PostgreSQL), com migrations.

## Integração

Quando uma vistoria vira `realizada`, a API avisa o banco por um webhook.
Simule esse webhook com um serviço falso que falha em cerca de 30% das
chamadas. Faça retentativas com intervalo crescente e limite de tentativas.
Se todas falharem, registre a falha sem derrubar a requisição.

## Tela (React + TypeScript)

- Lista de vistorias com filtro por status e cidade.
- Formulário de criação com validação.
- Troca de status, mostrando o erro quando a transição for inválida.

## Testes

- Testes unitários das regras de transição de status e da idempotência.
- Pelo menos um teste de integração da API.

## Bônus (opcional): IA aplicada

Crie `POST /anuncios/extrair`, que recebe o texto de um anúncio e usa um
modelo de linguagem (qualquer provedor, ou um modelo local) para devolver
um JSON validado por schema, neste formato:

```json
{ "area_m2": 72, "quartos": 2, "vagas": 1, "bairro": "Pinheiros", "preco": 850000 }
```

- `area_m2`: área privativa (útil), em m². Para casas, a área construída.
- `quartos`: total de dormitórios, contando suítes. Studio ou kitnet conta como 1.
- `vagas`: vagas de garagem. "Sem vaga" é 0.
- `preco`: preço de venda em reais, como número.
- Campo não informado no anúncio: `null`.

Depois, rode a extração nos 10 anúncios da pasta `anuncios/`, compare com
`anuncios/gabarito.json` e mostre neste README o acerto por campo.
A avaliação medida vale mais do que a extração em si.

## O que entregar

Commits no seu repositório até o prazo informado no convite (vale o último push).
Neste README:

- Como rodar tudo, de preferência com um único comando (ex.: `docker compose up`).
- As decisões de arquitetura e os trade-offs.
- O que ficou de fora e o que você faria com mais tempo.
- Como você usou IA no desenvolvimento: pode usar à vontade,
  só conte o que aceitou, o que corrigiu e por quê.

Na entrevista, você vai apresentar a solução e fazer uma alteração
junto com a gente.

*Todos os dados deste repositório são fictícios.*
