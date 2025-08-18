O projeto utiliza um banco de dados **SQLite** para a persistência dos dados dos heróis. O banco de dados consiste em uma única tabela principal chamada `herois`.

A estrutura da tabela foi definida para armazenar todos os atributos relevantes que compõem o estado de um personagem e seu progresso no jogo.

## Tabela: `herois`

Abaixo está a descrição detalhada de cada coluna na tabela `herois`.

| Nome da Coluna | Tipo de Dado | Descrição |
| :--- | :--- | :--- |
| `id` | `INTEGER` | **Chave Primária.** Identificador único para cada herói, auto-incrementado. |
| `nome` | `TEXT` | O nome do herói. |
| `vida` | `INTEGER` | A quantidade máxima de pontos de vida do herói. |
| `vida_atual` | `INTEGER` | A quantidade atual de pontos de vida do herói. Essencial para salvar o estado no meio de uma aventura. |
| `forca` | `INTEGER` | Atributo base que determina o dano dos ataques. |
| `defesa` | `INTEGER` | Atributo base que reduz o dano recebido. |
| `agilidade` | `INTEGER` | Atributo que determina a chance de esquiva. |
| `fator_critico`| `INTEGER` | Atributo que determina a chance de causar um acerto crítico. |
| `nivel` | `INTEGER` | O nível atual do herói. |
| `experiencia` | `INTEGER` | A quantidade de pontos de experiência acumulados pelo herói. |
| `energia_maxima`| `INTEGER` | A quantidade máxima de energia para usar habilidades especiais. |
| `energia_atual`| `INTEGER` | A quantidade atual de energia do herói. |
| `intelecto` | `INTEGER` | Atributo base que influencia a `energia_maxima`. |

### Script SQL (schema.sql)

O arquivo `db/schema.sql` contém o comando `CREATE TABLE` usado para gerar esta estrutura:

```sql
CREATE TABLE IF NOT EXISTS herois (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nome TEXT NOT NULL UNIQUE,
    vida INTEGER NOT NULL,
    forca INTEGER NOT NULL,
    defesa INTEGER NOT NULL,
    agilidade INTEGER NOT NULL,
    fator_critico INTEGER NOT NULL,
    nivel INTEGER DEFAULT 1,
    experiencia INTEGER DEFAULT 0,
    vida_atual INTEGER,
    energia_maxima INTEGER DEFAULT 20,
    energia_atual INTEGER DEFAULT 20,
    intelecto INTEGER DEFAULT 5
);
```