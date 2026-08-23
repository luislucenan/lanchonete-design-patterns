# 🍔 Lanchonete Design Patterns

Projeto criado como consolidação prática de **Padrões de Projeto (Design Patterns)** em **Java puro**, sem frameworks — para focar no entendimento de cada padrão sem "mágica" escondida.

O cenário é simples e do dia a dia: um sistema de pedidos de uma lanchonete, que precisa criar lanches, cobrar o cliente, avisar a cozinha quando o status muda e controlar o estoque de ingredientes.

## Padrões aplicados

| Padrão | Categoria | Onde está | Por quê |
|---|---|---|---|
| **Factory Method** | Criacional | `lanche/LancheFactory.java` | Centraliza a criação dos lanches (`XBurger`, `XSalada`, `XBacon`). Quem pede um lanche não precisa conhecer a classe concreta, só o `TipoLanche`. |
| **Strategy** | Comportamental | `pagamento/FormaPagamento.java` e implementações | A forma de pagamento (dinheiro, cartão, Pix) é escolhida em tempo de execução e injetada no `Pedido`, que não sabe os detalhes de cada uma. |
| **Observer** | Comportamental | `observer/ObservadorPedido.java` e implementações | Quando o status do pedido muda, `PainelCozinha` e `NotificadorCliente` são avisados automaticamente, sem acoplamento direto com o `Pedido`. |
| **Singleton** | Criacional | `estoque/Estoque.java` | Garante uma única fonte de verdade para o estoque de ingredientes em todo o sistema. |

## Estrutura do projeto

```
src/main/java/com/lanchonete/
├── Main.java                     # Fluxo principal, une todos os padrões
├── lanche/
│   ├── Lanche.java                # Interface (produto do Factory Method)
│   ├── XBurger.java
│   ├── XSalada.java
│   ├── XBacon.java
│   ├── TipoLanche.java            # Enum usado pela fábrica
│   └── LancheFactory.java         # Factory Method
├── pagamento/
│   ├── FormaPagamento.java        # Interface Strategy
│   ├── PagamentoDinheiro.java
│   ├── PagamentoCartao.java
│   └── PagamentoPix.java
├── pedido/
│   ├── Pedido.java                 # Subject do Observer + usa Strategy
│   └── StatusPedido.java
├── observer/
│   ├── ObservadorPedido.java       # Interface Observer
│   ├── PainelCozinha.java
│   └── NotificadorCliente.java
└── estoque/
    └── Estoque.java                # Singleton
```

## Como rodar

Pré-requisito: JDK 17+ instalado.

```bash
# a partir da raiz do projeto
find src -name "*.java" > sources.txt
javac -d out @sources.txt
java -cp out com.lanchonete.Main
```

Ou, se preferir, importe a pasta como um projeto Java comum na sua IDE (IntelliJ, Eclipse, VS Code) e rode a classe `Main`.

### Saída esperada (resumo)

O programa vai:
1. Mostrar o estoque inicial (Singleton);
2. Criar dois lanches via Factory Method;
3. Montar um pedido e inscrever os observadores;
4. Processar o pagamento via Pix (Strategy);
5. Consumir ingredientes do estoque;
6. Mudar o status do pedido (Em preparo → Pronto), disparando as notificações (Observer);
7. Mostrar o estoque atualizado.

## Referências

Projeto inspirado nos laboratórios da DIO:
- [Padrões de Projeto com Java Puro](https://github.com/digitalinnovationone/lab-padroes-projeto-java)
- [Padrões de Projeto com Spring](https://github.com/digitalinnovationone/lab-padroes-projeto-spring)

## Próximos passos (evolução futura)

- Adicionar mais tipos de lanche e formas de pagamento;
- Migrar para Spring Boot, expondo os pedidos via API REST;
- Persistir pedidos e estoque em banco de dados;
- Aplicar padrões estruturais como **Decorator** (para adicionais no lanche: bacon extra, ovo, etc.) e **Chain of Responsibility** (para validação do pedido em etapas).
