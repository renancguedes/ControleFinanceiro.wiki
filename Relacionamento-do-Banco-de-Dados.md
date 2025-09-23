![alt](url)

📊 Diagrama Entidade-Relacionamento

O diagrama completo está disponível no [dbdiagram.io](https://dbdiagram.io/d/ControleFinanceiro-68d1e6ba7c85fb9961e0cb02)

***

👤 Usuário (UsuarioModel)

Representa a pessoa que utiliza o sistema.

Relacionamentos:

Possui vários Bancos

Possui várias Categorias

Possui vários Gastos Fixos

Possui várias Carteiras

Possui várias Transações

Campos principais: Nome, Email, SenhaHash

***

🏦 Banco (BancoModel)

Conta bancária cadastrada pelo usuário.

Relacionamentos:

Pertence a um Usuário

Possui várias Transações

Possui vários Gastos Fixos

Campos principais: Nome, Ativo, Datas de controle

***

💼 Carteira (CarteiraModel)

Representa o controle de saldo em um determinado mês/ano para um banco.

Relacionamentos:

Pertence a um Banco

Pertence a um Usuário

Possui várias Transações

Campos principais: Ano, Mês, SaldoInicial

***

🏷️ Categoria (CategoriaModel)

Agrupamento para organizar transações e gastos fixos.

Relacionamentos:

Pertence a um Usuário

Pertence a um Tipo de Transação

Possui várias Transações

Possui vários Gastos Fixos

Campos principais: Nome, Ativo

***

📌 Gasto Fixo (GastoFixoModel)

Despesas recorrentes do usuário (ex.: aluguel, internet, academia).

Relacionamentos:

Pertence a uma Categoria

Pertence a um Tipo de Transação (normalmente despesa)

Pertence a um Banco

Pertence a um Usuário

Pode gerar várias Transações

Campos principais: Descrição, Valor

***

🔄 Tipo de Transação (TipoTransacaoModel)

Define se a transação é Receita ou Despesa.

Relacionamentos:

Possui várias Categorias

Possui várias Transações

Possui vários Gastos Fixos

Campos principais: Nome

***

💸 Transação (TransacaoModel)

Registro de entrada ou saída de dinheiro.

Relacionamentos:

Pertence a uma Categoria

Pertence a um Tipo de Transação

Pertence a um Banco

Pertence a um Usuário

Pertence a uma Carteira

Pode estar vinculada a um Gasto Fixo

Campos principais: Descrição, ValorPlanejado, ValorPago, DataVencimento, DataTransacao

***

🔗 Resumo dos Relacionamentos

Usuário → Bancos, Categorias, Gastos Fixos, Carteiras, Transações

Banco → Transações, Gastos Fixos

Carteira → Transações

Categoria → Transações, Gastos Fixos

Tipo de Transação → Categorias, Transações, Gastos Fixos

Gasto Fixo → Transações