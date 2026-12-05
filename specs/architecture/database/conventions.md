# Convenções de dados

Referências: [baseline](README.md), [constituição](../../constitution.md), [backend](../../backend/README.md).

## Nomenclatura e tipos candidatos

- Inglês, snake_case, nomes de tabelas no plural; referências terminadas em _id.
- UUID como candidato a identificador; estratégia de geração e impacto físico serão avaliados.
- TIMESTAMPTZ para instantes, normalmente armazenados e tratados em UTC.
- TEXT e VARCHAR para conteúdo textual; limites de tamanho e normalização serão definidos por domínio.
- INTEGER/BIGINT para dimensões inteiras, ordenação, contadores e tamanhos de arquivos.
- NUMERIC para recursos e grandezas que exigem precisão; precisão, escala e limites explícitos ainda não definidos. Coordenadas podem ter representação numérica diferente após análise.
- BOOLEAN para opções binárias; estados e tipos de domínio devem possuir validação explícita.
- tenant_id e, quando necessário, world_id como escopos de segurança e integridade.
- created_at, updated_at e created_by quando úteis; não impor todas as colunas a todas as tabelas.

## Ciclo de vida

archived_at é a data de arquivamento de uma entidade que pode ser restaurada, e não caminho de arquivo. NULL significa não arquivada. deleted_at, se adotado, representa exclusão lógica e não deve ser confundido com arquivamento. Definir quais entidades admitem essas operações, referências existentes e retenção. Não implementar soft delete universal.

storage_key identifica o objeto físico no armazenamento; asset_id é a referência relacional ao asset. Evitar URLs públicas permanentes; acesso aos arquivos deve ser autorizado. O local do arquivo não se confunde com a posição X/Y de um objeto no cenário.

## Controle de concorrência

version (BIGINT) não é obrigatório nem representa histórico de versões. Usar seletivamente quando houver necessidade de detectar sobrescritas com estado desatualizado, sobretudo edição concorrente de documentos. Operações incrementais, como descontar recursos, devem utilizar transações e atualizações condicionais quando apropriado. Ver [consistência](consistency.md).

## Relacional e JSONB

Relacional para identidade, propriedade, relacionamentos, coordenadas, recursos, custos e participantes. JSONB para configurações de efeitos, metadados visuais, geometria candidata de névoa, detalhes de rolagens e configurações extensíveis validadas. Não armazenar referências críticas exclusivamente em JSONB nem guardar o mundo inteiro em um documento opaco.

Formatos, defaults, limites e versões de payloads JSON devem ser definidos antes da implementação. Não confiar em permissões arbitrárias vindas do cliente.

DB-017 e DB-018 aprovam grade tipada incorporada ao cenário e atributos personalizados em JSONB validado, distintos de recursos e metadata. Tipos, escalas, schemas de validação e constraints finais serão definidos por domínio, sem homologação física global.
