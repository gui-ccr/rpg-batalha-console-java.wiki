A arquitetura deste projeto foi planejada para ser modular, escalável e fácil de manter, seguindo princípios de design de software como a **Separação de Responsabilidades (SoC)**. O código-fonte está organizado em pacotes, cada um com um propósito bem definido.

## Estrutura de Pacotes

A estrutura principal do código reside em `src/main/java/com/guiccr/rpg/` e está dividida nos seguintes pacotes:

### `com.guiccr.rpg.model`
Este pacote contém as classes que representam as **entidades** do nosso domínio, ou seja, os "substantivos" do nosso sistema. Elas são responsáveis por armazenar dados e o comportamento intrínseco a esses dados.

* `Personagem.java`: Classe abstrata que serve como base para todas as entidades combatentes, definindo atributos comuns como vida, força e defesa.
* `Heroi.java`: Herda de `Personagem` e representa o avatar controlado pelo jogador. Contém lógicas específicas como sistema de experiência e inventário.
* `Monstro.java`: Herda de `Personagem` e representa os inimigos controlados pelo sistema.
* `Item.java`, `Espada.java`, `PocaoVida.java`: Modelam os itens que um Herói pode possuir e usar.
* `Inventario.java`: Gerencia a coleção de itens de um Herói.

### `com.guiccr.rpg.repository`
Este pacote é responsável pela **camada de persistência**. Sua função é abstrair a comunicação com o banco de dados. Ele implementa o **Repository Pattern**, um padrão de projeto que isola a lógica de acesso a dados do resto da aplicação.

* `RepositorioDeHerois.java`: Contém todos os métodos para realizar as operações **CRUD** (Create, Read, Update, Delete) na tabela `herois` do banco de dados SQLite. Qualquer outra parte do sistema que precise salvar ou carregar um herói deve fazê-lo através desta classe.

### `com.guiccr.rpg.service`
Este pacote contém a **lógica de negócio** da aplicação, ou seja, os "verbos" do sistema. As classes de serviço orquestram as interações entre as entidades do `model` e a camada de `repository` para executar as principais funcionalidades do jogo.

* `Batalha.java`: A classe mais importante desta camada. Ela gerencia o fluxo de um combate por turnos, calculando dano, gerenciando ações dos personagens e determinando o vencedor.

### `com.guiccr.rpg` (Raiz)
Na raiz, encontramos as classes que coordenam a execução e a interface com o usuário.

* `Main.java`: O ponto de entrada da aplicação (`public static void main`). É responsável por inicializar o menu principal.
* `MenuPrincipal.java`: Controla o fluxo de navegação do jogador fora do combate, permitindo criar um novo jogo, carregar um existente ou sair.
* `GeradorDeNomes.java`, `ConsoleColors.java`: Classes utilitárias que fornecem funcionalidades de apoio para o resto do sistema.