# Sistema de Eventos (Prova Final de POO em Java)

Aplicação de console em Java para cadastrar organizadores, locais, participantes e eventos, com persistência em MySQL via JDBC e envio simulado de notificações.

## Sobre

Prova final de semestre da disciplina de Programação Orientada a Objetos, feita em dupla com [Arthur Vieira Bruske](https://github.com/ArthurVieiraaa). Este repositório é um fork do [repositório original](https://github.com/ArthurVieiraaa/ProvaFinal).

O programa abre um menu no terminal e permite cadastrar, listar, alterar e excluir as entidades do sistema, gravando tudo em um banco MySQL. Também é possível "enviar" uma notificação para um organizador (por e-mail) ou para um participante (por SMS); o envio é simulado com uma mensagem no console.

## Funcionalidades

Menu principal (`Sistema.java`):

| Opção | Ação |
| --- | --- |
| 1, 2, 3 | Cadastrar, listar e alterar ou excluir **organizadores** |
| 4, 5, 6 | Cadastrar, listar e alterar ou excluir **locais** |
| 7, 8, 9 | Cadastrar, listar e alterar ou excluir **participantes** |
| 10, 11, 12 | Cadastrar, listar e alterar ou excluir **eventos** |
| 13 | Enviar notificação (organizador por e-mail ou participante por SMS) |
| 14 | Encerrar o programa |

## Classes

| Classe | Papel |
| --- | --- |
| `Sistema` | Ponto de entrada (`main`): mostra o menu, lê as opções com `Scanner` e faz os cadastros e listagens |
| `Organizador` | Organizador do evento (nome, CPF, e-mail, matrícula), com busca por id, atualização e exclusão no banco |
| `Participante` | Participante (nome, CPF, código do ingresso, telefone), com busca, atualização e exclusão |
| `Local` | Local do evento (nome, endereço, capacidade), com busca, atualização e exclusão |
| `Evento` | Evento (nome, data, descrição) ligado a um organizador e a um local pelos ids |
| `Notificacao` | Classe abstrata que define o contrato `enviarNotificacao()` |
| `NotificacaoEmail` | Lista os organizadores, pede um id e simula o envio de e-mail para ele |
| `NotificacaoSMS` | Lista os participantes, pede um id e simula o envio de SMS para ele |

## Conceitos de POO aplicados

- **Abstração e classe abstrata:** `Notificacao` declara o método abstrato `enviarNotificacao()` sem implementá-lo. Ela não pode ser instanciada e define o que toda notificação precisa saber fazer.
- **Herança:** `NotificacaoEmail` e `NotificacaoSMS` estendem `Notificacao` (`extends`) e são obrigadas a implementar `enviarNotificacao()`.
- **Polimorfismo:** na opção 13 do menu, a variável é declarada com o tipo da classe-mãe e recebe uma das filhas conforme a escolha do usuário:

  ```java
  Notificacao notificacao = opt == 1
      ? new NotificacaoEmail()
      : new NotificacaoSMS();

  notificacao.enviarNotificacao();
  ```

  A mesma chamada executa o comportamento de e-mail ou de SMS, decidido em tempo de execução.
- **Sobrescrita de métodos:** as entidades sobrescrevem `toString()` para exibir os próprios dados de forma legível no console.
- **Classes e objetos com construtores:** cada entidade do domínio vira uma classe com atributos e construtor, instanciada a partir das linhas lidas do banco.
- **Métodos estáticos e de instância:** a busca por id é um método estático (`Organizador.buscaOrganizador(id)`, `Local.buscaLocal(id)` etc.) que devolve um objeto; atualizar e excluir são métodos do próprio objeto (`organizador.atualizarOrganizador()`, `organizador.deletarOrganizador()`).
- **Encapsulamento (parcial):** parte do acesso aos dados passa por getters, como `getEmail()` e `getNomeParticipante()`, usados pelas notificações.

## Persistência

O acesso ao banco é feito com JDBC puro e o driver `mysql-connector-j 8.0.31` (em `lib/`). As atualizações e exclusões usam `PreparedStatement` com parâmetros; os cadastros usam `Statement` com SQL montado por concatenação.

Tabelas esperadas no banco `provafinaljava_db` (não há script SQL no repositório; os nomes abaixo vêm das consultas do código):

| Tabela | Colunas |
| --- | --- |
| `organizador` | `idOrganizador`, `NomeOrganizador`, `cpfOrganizador`, `email`, `matricula` |
| `local` | `idLocal`, `nomeLocal`, `endereco`, `capacidadeLocal` |
| `participante` | `idParticipante`, `nomeParticipante`, `cpfParticipante`, `codIngresso`, `telefone` |
| `evento` | `idEvento`, `nomeEvento`, `dataEvento`, `descricaoEvento`, `idOrganizador`, `idLocal` |

## Tecnologias

- Java (os arquivos usam `var`, então é preciso Java 10 ou mais novo)
- JDBC
- MySQL e MySQL Connector/J 8.0.31

## Como rodar

Pré-requisitos: JDK 10+ e um servidor MySQL local (por exemplo, o do XAMPP) com o banco `provafinaljava_db` e as tabelas acima. A URL, o usuário e a senha da conexão estão no início de cada classe; ajuste se o seu ambiente for diferente.

```bash
# Compilar
javac -cp lib/mysql-connector-j-8.0.31.jar -d out *.java

# Executar (Linux/macOS)
java -cp "out:lib/mysql-connector-j-8.0.31.jar" Sistema

# Executar (Windows)
java -cp "out;lib/mysql-connector-j-8.0.31.jar" Sistema
```

## Estrutura de pastas

```
.
├── Sistema.java            # Menu e ponto de entrada
├── Organizador.java
├── Participante.java
├── Local.java
├── Evento.java
├── Notificacao.java        # Classe abstrata
├── NotificacaoEmail.java   # Herda de Notificacao
├── NotificacaoSMS.java     # Herda de Notificacao
└── lib/
    └── mysql-connector-j-8.0.31.jar
```

## Limitações conhecidas

Pontos que ficaram em aberto na entrega da prova:

- Os cadastros montam o SQL concatenando o texto digitado, o que permite SQL Injection; o ideal é usar `PreparedStatement` também nos `INSERT`.
- A conexão com o banco está repetida em cada classe; uma classe única de conexão (ou um DAO por entidade) eliminaria a duplicação.
- O laço do menu termina com `opcao != 10` em vez de 14, e algumas opções fecham o `Scanner`, o que encerra a leitura do teclado.
- Em `Evento`, a busca consulta a tabela `local`, a atualização tem um parâmetro repetido e a exclusão aponta para a tabela `participante`.

## Autores

**Jhonathan Henrique**

- Site: [jhonathanhenrique.com.br](https://jhonathanhenrique.com.br)
- LinkedIn: [linkedin.com/in/jhonathannhenrique](https://www.linkedin.com/in/jhonathannhenrique/)

**Arthur Vieira Bruske** (coautor): [github.com/ArthurVieiraaa](https://github.com/ArthurVieiraaa)
