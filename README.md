# simulador_ecomerce.py
código python

Código Python Completo (simulador_ecommerce.py)
python
import json
import os
import random
import time

# Nome do arquivo onde os dados serão salvos/carregados
ARQUIVO_DADOS = 'banco_dados.json'

# --- Módulo 1: Classes de Modelagem (Produtos, Carrinho, Cliente) ---

class Produto:
    """Modela um produto no sistema de estoque."""
    def __init__(self, id_prod, nome, preco, estoque):
        self.id_prod = id_prod
        self.nome = nome
        self.preco = preco
        self.estoque = estoque

    def __str__(self):
        return f"{self.nome} (R${self.preco:.2f}) - Estoque: {self.estoque}"

class Cliente:
    """Modela um cliente."""
    def __init__(self, nome, cpf, email):
        self.nome = nome
        self.cpf = cpf
        self.email = email

class Carrinho:
    """Modela o carrinho de compras, armazenando itens e quantidades."""
    def __init__(self):
        # self.itens armazena {id_prod: quantidade}
        self.itens = {}

    def adicionar_item(self, produto_id, quantidade):
        if produto_id in self.itens:
            self.itens[produto_id] += quantidade
        else:
            self.itens[produto_id] = quantidade

    def calcular_total_base(self, produtos_disponiveis):
        """Calcula o valor total dos itens no carrinho sem o frete."""
        total = 0.0
        for prod_id, qtd in self.itens.items():
            if prod_id in produtos_disponiveis:
                preco = produtos_disponiveis[prod_id].preco
                total += preco * qtd
        return total

# --- Módulo 2: Simulação de Problemas Operacionais (Logística, Pagamento) ---

class ServicoLogistica:
    """Simula o cálculo de frete e agendamento de entrega."""

    def calcular_frete(self, peso_total, cep_destino):
        """
        Calcula o custo do frete. Simula o "Problema do Frete Caro".
        Aumenta o custo se o CEP for muito longo (simulação de área remota).
        """
        custo = peso_total * 5.0 + (len(cep_destino) * 0.5)
        if custo > 30.0:
            # Lança uma exceção para simular abandono de carrinho
            raise ValueError(f"PROBLEMA: Frete muito caro! Custo R${custo:.2f} inviabiliza a compra.")
        return custo

    def agendar_entrega(self, pedido_id):
        """
        Tenta agendar a entrega. Simula o "Problema de Atrasos".
        Tem 30% de chance de falhar.
        """
        print(f"Agendando entrega para o pedido {pedido_id}...")
        time.sleep(0.5) # Simula processamento
        if random.random() < 0.3: # 30% de chance de atraso
            raise RuntimeError("PROBLEMA: Ocorreu um atraso inesperado na transportadora!")
        print("Entrega agendada com sucesso.")

class ServicoPagamento:
    """Simula o processamento de pagamento."""

    def processar_pagamento(self, cliente, valor):
        """
        Processa o pagamento.
        """
        print(f"Processando pagamento de R${valor:.2f} para {cliente.nome}...")
        time.sleep(0.5)
        # Simula aprovação simples
        print("Pagamento aprovado.")


# --- Módulo 3: O Motor do E-commerce (Gerenciamento de Pedidos e Persistência) ---

class ECommerceEngine:
    """Gerencia produtos, pedidos e a interação entre os serviços."""
    def __init__(self):
        self.produtos = {}
        self.pedidos_processados = []
        self.carregar_dados() # Carrega o estoque inicial

    def carregar_dados(self):
        """Carrega dados iniciais ou do arquivo JSON."""
        # Se o arquivo existir, carrega dele. Senão, usa dados padrão.
        if os.path.exists(ARQUIVO_DADOS):
            try:
                with open(ARQUIVO_DADOS, 'r') as f:
                    dados = json.load(f)
                    for item in dados:
                        p = Produto(item['id_prod'], item['nome'], item['preco'], item['estoque'])
                        self.produtos[p.id_prod] = p
                print(f"Estoque carregado do arquivo JSON. {len(self.produtos)} produtos disponíveis.")
            except json.JSONDecodeError:
                print("Erro ao carregar dados do arquivo JSON. Usando dados padrão.")
                self._carregar_dados_padrao()
        else:
            self._carregar_dados_padrao()

    def _carregar_dados_padrao(self):
        """Define um estoque padrão se não houver arquivo de dados."""
        self.produtos = {
            '1': Produto('1', 'Notebook Gamer Dell', 4500.00, 5),
            '2': Produto('2', 'Mouse Pad Ergonômico', 50.00, 0), # Estoque zero intencional para teste
            '3': Produto('3', 'Teclado Mecânico', 300.00, 15)
        }
        print("Estoque padrão carregado.")
        self.salvar_dados() # Salva no arquivo pela primeira vez

    def salvar_dados(self):
        """Salva o estado atual do estoque no arquivo JSON."""
        dados_salvar = []
        for prod in self.produtos.values():
            item = {
                'id_prod': prod.id_prod,
                'nome': prod.nome,
                'preco': prod.preco,
                'estoque': prod.estoque
            }
            dados_salvar.append(item)

        with open(ARQUIVO_DADOS, 'w') as f:
            json.dump(dados_salvar, f, indent=4)
        # print("Dados de estoque salvos com sucesso.")

    def processar_pedido(self, cliente, carrinho, cep_destino):
        """
        Orquestra o processo de compra, gerenciando os problemas simulados.
        """
        print(f"\n--- Processando Novo Pedido para {cliente.nome} (CPF: {cliente.cpf}) ---")

        # 1. Checagem e dedução de estoque (Problema de Gestão de Estoque)
        try:
            for prod_id, qtd in carrinho.itens.items():
                produto = self.produtos.get(prod_id)
                if not produto or produto.estoque < qtd:
                    raise ValueError(f"PROBLEMA: Estoque insuficiente para o produto '{produto.nome}'. Temos apenas {produto.estoque} em estoque.")
                produto.estoque -= qtd # Deduz do estoque se tudo OK
            self.salvar_dados() # Salva o novo estado do estoque
        except ValueError as e:
            print(f"FALHA NO PEDIDO (ESTOQUE): {e}")
            return # Aborta o processamento

        # Calcular frete e total
        try:
            peso_total = sum([1 for _ in carrinho.itens.values()]) * 2 # Peso simbólico por item
            frete = ServicoLogistica().calcular_frete(peso_total, cep_destino)
            total_pedido = carrinho.calcular_total_base(self.produtos) + frete
            print(f"Total do pedido (incluindo frete R${frete:.2f}): R${total_pedido:.2f}")
        except ValueError as e:
            print(f"FALHA NO PEDIDO (LOGÍSTICA/FRETE): {e}")
            # Em um sistema real, aqui reverteríamos o estoque (rollback)
            return

        # Processar pagamento e agendar entrega (podem falhar)
        try:
            ServicoPagamento().processar_pagamento(cliente, total_pedido)
            pedido_id = random.randint(1000, 9999)
            ServicoLogistica().agendar_entrega(pedido_id)
            self.pedidos_processados.append(pedido_id)
            print(f"\n✅ PEDIDO {pedido_id} CONCLUÍDO COM SUCESSO!")
        except RuntimeError as e:
            print(f"\nFALHA NO PEDIDO (ENTREGA): {e}")
            # Em um sistema real, aqui reverteríamos o estoque (rollback) e o pagamento
            return


# --- Execução da Simulação dos Cenários de Teste ---

if __name__ == "__main__":
    banco_de_dados_simulado = ECommerceEngine()

    print("\n" + "="*40)
    print("INICIANDO TESTES DE CENÁRIOS DE PROBLEMAS DO E-COMMERCE")
    print("="*40)

    # Cenário 1: Estoque Indisponível (Problema de Gestão de Estoque)
    # Tenta comprar o Mouse Pad (ID 2), que tem estoque 0 por padrão.
    carrinho1 = Carrinho()
    carrinho1.adicionar_item('2', 1)
    cliente1 = Cliente("Alice Silva", "123.456.789-00", "alice@email.com")
    banco_de_dados_simulado.processar_pedido(cliente1, carrinho1, "12345-000")

    print("-" * 40)

    # Cenário 2: Frete Caro (Problema de Abandono de Carrinho)
    # Tenta comprar Notebook (ID 1) com um CEP muito longo para forçar o frete caro.
    carrinho2 = Carrinho()
    carrinho2.adicionar_item('1', 1)
    cliente2 = Cliente("Bruno Costa", "987.654.321-00", "bruno@email.com")
    # CEP longo para simular frete caro
    banco_de_dados_simulado.processar_pedido(cliente2, carrinho2, "99999-999-999")

    print("-" * 40)

    # Cenário 3: Sucesso com Possível Atraso na Entrega (Problema de Logística)
    # Atraso é aleatório (30% de chance), pode não ocorrer nesta execução específica.
    carrinho3 = Carrinho()
    carrinho3.adicionar_item('1', 1) # Compra Notebook
    cliente3 = Cliente("Diana Viana", "444.444.444-44", "diana@email.com")
    banco_de_dados_simulado.processar_pedido(cliente3, carrinho3, "12345-000")


    print("-" * 40)
    print("FIM DOS TESTES. Verifique o arquivo 'banco_dados.json' gerado.")
    print("="*40 + "\n")
    
