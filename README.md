import java.util.Scanner;

public class Main {

    public static Scanner entrada = new Scanner(System.in);

    public static Cliente[] clientes = new Cliente[100];
    public static int totalClientes = 0;
    public static Produto[] produtos = new Produto[100];
    public static int totalProdutos = 0;
    public static Venda[] vendas = new Venda[100];
    public static int totalVendas = 0;

    public static void main(String[] args) {

        // Carrega clientes salvos
        try {

            Cliente[] dados = CsvUtil.ler("clientes.csv", Cliente.class);

            if (dados != null) {

                for (Cliente c : dados) {

                    clientes[totalClientes] = c;
                    totalClientes++;
                }
            }

        } catch (Exception e) {

            System.out.println("Nenhum arquivo de clientes encontrado.");
        }

        int opcao = -1;

        while (opcao != 0) {

            System.out.println("\n===== MINI MERCADO =====");
            System.out.println("1 - Clientes");
            System.out.println("2 - Produtos");
            System.out.println("3- RealizarVendas");
            System.out.println("0 - Sair");
            System.out.print("Escolha uma opcao: ");

            opcao = entrada.nextInt();

            switch (opcao) {

                case 1:
                    menuClientes();
                    break;

                case 2:
                    menuProdutos();
                    break;

                case 3:
                    menuRealizarVendas();
                    break;

                case 0:
                    System.out.println("Sistema encerrado.");
                    break;

                default:
                    System.out.println("Opcao invalida.");
            }
        }

        entrada.close();
    }

    public static void menuClientes() {

        System.out.println("\n=== MENU CLIENTES ===");
        System.out.println("1 - Cadastrar Cliente");
        System.out.println("2 - Listar Clientes");
        System.out.println("3   remova Clientes");
        System.out.println("4   alterar Clientes");
        System.out.println("0 - Voltar");

        int opcaoCliente = entrada.nextInt();

        switch (opcaoCliente) {

            case 1:
                cadastrarCliente();
                break;

            case 2:
                listarClientes();
                break;

            case 3:
                removerCliente();
                break;

            case 4:
                modificarCliente();
                break;

            case 0:
                break;

            default:
                System.out.println("Opcao invalida.");
        }
    }

    public static void cadastrarCliente() {

        entrada.nextLine();

        System.out.print("Nome: ");
        String nome = entrada.nextLine();

        System.out.print("CPF: ");
        String cpf = entrada.nextLine();

        System.out.print("Email: ");
        String email = entrada.nextLine();

        Cliente cliente = new Cliente(nome, cpf, email);

        clientes[totalClientes] = cliente;
        totalClientes++;

        salvarClientes();

        System.out.println("Cliente cadastrado com sucesso!");
    }

    public static void listarClientes() {

        System.out.println("\n=== CLIENTES CADASTRADOS ===");

        if (totalClientes == 0) {

            System.out.println("Nenhum cliente cadastrado.");
            return;
        }

        for (int i = 0; i < totalClientes; i++) {

            System.out.println("Nome: " + clientes[i].getNome());
            System.out.println("CPF: " + clientes[i].getCpf());
            System.out.println("Email: " + clientes[i].getEmail());
            System.out.println("--------------------");
        }
    }

    public static void salvarClientes() {
        System.out.println("salvando clientes");

        Cliente[] clientesSalvar = new Cliente[totalClientes];

        for (int i = 0; i < totalClientes; i++) {

            clientesSalvar[i] = clientes[i];
        }
        System.out.println("Salvando" + totalClientes + "Clientes...");
        CsvUtil.salvar(clientesSalvar, "clientes.csv");
    }

    public static void removerCliente() {

        entrada.nextLine();

        System.out.print("Digite o CPF do cliente que deseja remover: ");
        String cpf = entrada.nextLine();

        boolean encontrou = false;

        for (int i = 0; i < totalClientes; i++) {

            if (clientes[i].getCpf().equals(cpf)) {

                for (int j = i; j < totalClientes - 1; j++) {
                    clientes[j] = clientes[j + 1];
                }

                clientes[totalClientes - 1] = null;
                totalClientes--;

                salvarClientes();

                System.out.println("Cliente removido com sucesso!");
                encontrou = true;
                break;
            }
        }

        if (!encontrou) {
            System.out.println("Cliente nao encontrado.");
        }
    }

    public static void modificarCliente() {

        entrada.nextLine();

        System.out.print("Digite o CPF do cliente que deseja modificar: ");
        String cpf = entrada.nextLine();

        boolean encontrou = false;

        for (int i = 0; i < totalClientes; i++) {

            if (clientes[i].getCpf().equals(cpf)) {

                for (int j = i; j < totalClientes - 1; j++) {
                    clientes[j] = clientes[j + 1];
                }

                clientes[totalClientes - 1] = null;
                totalClientes--;

                System.out.println("Digite os novos dados:");

                System.out.print("Nome: ");
                String nome = entrada.nextLine();

                System.out.print("CPF: ");
                String novoCpf = entrada.nextLine();

                System.out.print("Email: ");
                String email = entrada.nextLine();

                Cliente cliente = new Cliente(nome, novoCpf, email);

                clientes[totalClientes] = cliente;
                totalClientes++;

                salvarClientes();

                System.out.println("Cliente alterado com sucesso!");

                encontrou = true;
                break;
            }
        }

        if (!encontrou) {
            System.out.println("Cliente nao encontrado.");
        }
    }

    public static void menuProdutos() {

        System.out.println("=== PRODUTOS ===");
        System.out.println("1 - Cadastrar");
        System.out.println("2 - Listar");
        System.out.println("3 - Remover");
        System.out.println("4 - Alterar");
        System.out.println("0 - Voltar");

        int opcao = entrada.nextInt();

        switch (opcao) {
            case 1:
                cadastrarProduto();
                break;
        }
    }

    public static void cadastrarProduto() {
        entrada.nextLine();

        System.out.print("Nome do produto: ");
        String nome = entrada.nextLine();

        System.out.print("Preco: ");
        double preco = entrada.nextDouble();

        System.out.print("Quantidade: ");
        int quantidade = entrada.nextInt();

        Produto produto = new Produto(nome, preco, quantidade);

        produtos[totalProdutos] = produto;
        totalProdutos++;

        salvarProdutos();
        System.out.println("Produto cadastrado com sucesso!");

    }

    public static void listarProdutos() {
        for (int i = 0; i < totalProdutos; i++) {

            System.out.println(
                    (i + 1) + " - "
                            + produtos[i].getNome()
                            + " | Preco: " + produtos[i].getPreco()
                            + " | Quantidade: " + produtos[i].getQuantidade());

        }
    }

    public static void salvarProdutos() {

        Produto[] produtosSalvar = new Produto[totalProdutos];

        for (int i = 0; i < totalProdutos; i++) {
            produtosSalvar[i] = produtos[i];
        }

        CsvUtil.salvar(produtosSalvar, "produtos.csv");
    }

    public static void removerProduto() {
        entrada.nextLine();

        System.out.print("Nome do produto para remover: ");
        String nome = entrada.nextLine();

        boolean encontrou = false;

        for (int i = 0; i < totalProdutos; i++) {

            if (produtos[i].getNome().equals(nome)) {

                for (int j = i; j < totalProdutos - 1; j++) {
                    produtos[j] = produtos[j + 1];
                }

                totalProdutos--;

                System.out.println("Produto removido!");
                encontrou = true;
                break;
            }
        }

        if (!encontrou) {
            System.out.println("Produto nao encontrado!");
        }

    }

    public static void alterarProduto() {
        entrada.nextLine();

        System.out.print("Nome do produto que deseja alterar: ");
        String nome = entrada.nextLine();

        boolean encontrou = false;

        for (int i = 0; i < totalProdutos; i++) {

            if (produtos[i].getNome().equals(nome)) {

                System.out.print("Novo nome: ");
                String novoNome = entrada.nextLine();

                System.out.print("Novo preco: ");
                double novoPreco = entrada.nextDouble();

                System.out.print("Nova quantidade: ");
                int novaQuantidade = entrada.nextInt();

                produtos[i] = new Produto(
                        novoNome,
                        novoPreco,
                        novaQuantidade);

                System.out.println("Produto alterado com sucesso!");

                encontrou = true;
                break;
            }
        }

        if (!encontrou) {
            System.out.println("Produto nao encontrado!");
        }

    }

    public static void menuRealizarVendas() {
        System.out.println("\n menuVendas ===");
        System.out.println("1- Realizar Venda");
        System.out.println(" 2-listar Venda");
        System.out.println("0- Voltar");

        int opcaoVenda = entrada.nextInt();
        switch (opcaoVenda) {
            case 1:
                realizarVenda();
                break;

            case 2:
                listarVendas();
                break;
            case 0:
                break;
            default:
                System.out.println("Opcao invalida");
        }
    }

    public static void realizarVenda() {

        entrada.nextLine();

        System.out.print("Nome do cliente: ");
        String cliente = entrada.nextLine();

        System.out.println("Cliente: " + cliente);

        while (true) {

            System.out.print("Produto (digite 0 para finalizar): ");
            String produto = entrada.nextLine();

            if (produto.equals("0")) {
                break;
            }

            System.out.print("Quantidade: ");
            int quantidade = entrada.nextInt();
            entrada.nextLine();

            System.out.println(
                    "Produto: " + produto +
                            " | Quantidade: " + quantidade);
            Venda venda = new Venda(cliente, produto, quantidade, 0.0);
            vendas[totalVendas] = venda;
            totalVendas++;
            salvarVendas();

            System.out.println("Venda finalizada!");
        }

    }

    public static void listarVendas() {

        Venda[] lista = CsvUtil.ler("vendas.csv", Venda.class);

        if (lista == null || lista.length == 0) {
            System.out.println("Nenhuma venda cadastrada.");
            return;
        }

        System.out.println("\n===== VENDAS =====");

        for (Venda venda : lista) {

            if (venda == null) {
                continue;
            }

            System.out.println("Cliente: " + venda.getCliente());
            System.out.println("Produto: " + venda.getProduto());
            System.out.println("Quantidade: " + venda.getQuantidade());
            System.out.println("Valor Total: " + venda.getValorTotal());
            System.out.println("-------------------------");
        }
    }

    
    public static void salvarVendas() {

        CsvUtil.salvar(vendas, "vendas.csv");

    }
}
