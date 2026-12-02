# Backend — visão inicial

**Estado:** contrato de capacidades, sem schema, endpoints ou plano de implementação definidos.

## Responsabilidades

A direção em discussão é Go com um monólito modular. Identidade/tenancy, mundos, cenários, assets, personagens, habilidades, combate, sessões, chat/dados e distribuição em tempo real são fronteiras conceituais, não serviços independentes.

### Mundos e cenários

O mestre cria mundos com cenários reutilizáveis, regras textuais do sistema Homebrew e biblioteca de recursos. Cada cenário pode ter imagem, dimensões, grade, escala de distância, objetos, camadas, tokens, névoa e fenômenos ambientais.

Um objeto pode possuir uma ação configurável de navegação para outro cenário (porta, seta, escada etc.). O mestre decide a transição. Outras ações, como exibir texto ou imagem e revelar objetos, são possibilidades futuras, não requisitos fechados.

### Personagens e combate

Personagens, NPCs e monstros podem ser representados por tokens derivados de imagens. Vida e demais recursos são gerenciados manualmente pelo mestre, com valores ajustáveis. Utilizar conceitos genéricos para recursos (nome, valor atual e, quando aplicável, máximo), evitando colunas específicas para cada sistema Homebrew. A modelagem relacional ou JSONB ainda será discutida.

Movimento por distância pode ser habilitado ou desabilitado; o mestre decide a regra de deslocamento e suas exceções. Medição, marcadores e ordem de turnos ajudam a narrar, sem regras rígidas de iniciativa, dano, cura, duração ou colisão.

### Habilidades e dados

Cadastro simples: nome, descrição, expressão de dados e custo vinculado a um recurso. Dados e custo podem ser opcionais. Exemplo: uma habilidade com `3d20+15` e custo de 120 de energia desconta o recurso correspondente e gera um resultado; o mestre lê a descrição e interpreta o efeito. Não é necessário classificar a rolagem como ataque, dano ou cura.

Reutilização de habilidades por diferentes personagens, ajustes individuais, custos múltiplos e exceções manuais são extensões a discutir. A habilidade não deve exigir uma ficha ou motor de regras completo.

Chat deve aceitar expressões como `1d20`, `1d100` e, como evolução natural, bônus como `2d6+3`. Rolagens oficiais são geradas pelo backend e apresentadas aos participantes autorizados.

### Sessão

Sessões temporárias controladas pelo mestre:
- Apresentação passiva, participação ativa ou combinação das duas.
- Entrada, expulsão, desabilitação, atribuição de personagem e retirada/retomada do controle.
- Alternância de cenário apresentado sem alterar automaticamente a localização dos personagens.
- Personagens podem permanecer em ambientes distintos; o mestre alterna a narrativa.
- Construção e alterações do cenário em tempo real, com publicação/visibilidade controlada pelo mestre.
- O mestre escolhe o cenário de início, inclusive o anterior, sem progressão obrigatória.

## Sincronização e consistência — proposta

REST para operações convencionais e WebSocket para comandos e atualizações compartilhadas. Exemplos conceituais: `PresentScene`, `TransferCharacter`, `MoveEntity`, `AdjustResource`, `ActivateAbility`, `ChangeVisibility`; eventos confirmados como `ScenePresented`, `EntityMoved`, `DiceRolled`, `ResourceChanged`.

Uma ativação com custo e rolagem deve ser consistente; reenvios não devem descontar duas vezes. O backend valida tenant, sessão, autoridade e restrições operacionais antes de publicar o resultado aos destinatários autorizados. Não interpreta a narrativa.

Runtime por sessão com goroutines/channels e processamento ordenado é hipótese a avaliar. Persistência, atomicidade, idempotência, recuperação e reconexão precisam ser definidas antes da implementação; não se assume Event Sourcing.

## Pendências

Schema definitivo, identidade de instâncias e personagens, persistência entre sessões, regras de unidades/distância, contrato de comandos/eventos, autenticação e convite, granularidade de visibilidade, limites de recursos e expressões de dados.

## Referência de modelagem de dados

Consultar a [baseline de banco 0.1](../architecture/database/README.md) para as estruturas candidatas, separação de definições e instâncias, valores iniciais/correntes de recursos e consistência de comandos. A modelagem física e a persistência entre sessões continuam abertas.

## Armazenamento de assets

Supabase Storage Free é o provedor inicial de arquivos; o PostgreSQL permanece na VPS. O backend autoriza acesso e mantém uma abstração de armazenamento, sem acoplar o domínio ao fornecedor. Ver [decisão de armazenamento](../infrastructure/storage.md).
