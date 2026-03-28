![imagem git](https://tecprodutiva.com.br/wp-content/uploads/2025/09/Clonar-projeto-Python-do-GitHub.png)


# 🌾 Projeto: Sistema de Recebimento de Trigo

## 📁 Estrutura do projeto

```
recebimento_trigo/
│
├── main.py
├── dados.txt
└── README.md
```

---

## 🧠 Funcionalidades

* Registrar recebimento de trigo
* Informar:

  * Nome do fornecedor
  * Peso (kg)
  * Umidade (%)
* Salvar dados em arquivo
* Exibir registros

---

## 🧾 Código principal (`main.py`)

```python
def registrar_recebimento():
    fornecedor = input("Fornecedor: ")
    peso = float(input("Peso (kg): "))
    umidade = float(input("Umidade (%): "))

    with open("dados.txt", "a") as arquivo:
        arquivo.write(f"{fornecedor},{peso},{umidade}\n")

    print("Recebimento registrado com sucesso!\n")


def listar_recebimentos():
    try:
        with open("dados.txt", "r") as arquivo:
            print("\n--- Recebimentos ---")
            for linha in arquivo:
                fornecedor, peso, umidade = linha.strip().split(",")
                print(f"Fornecedor: {fornecedor} | Peso: {peso} kg | Umidade: {umidade}%")
    except FileNotFoundError:
        print("Nenhum registro encontrado.\n")


def menu():
    while True:
        print("=== Sistema de Recebimento de Trigo ===")
        print("1 - Registrar recebimento")
        print("2 - Listar recebimentos")
        print("3 - Sair")

        opcao = input("Escolha uma opção: ")

        if opcao == "1":
            registrar_recebimento()
        elif opcao == "2":
            listar_recebimentos()
        elif opcao == "3":
            print("Encerrando sistema...")
            break
        else:
            print("Opção inválida!\n")


if __name__ == "__main__":
    menu()
```

---

## ▶️ Como executar no Bash

```bash
cd recebimento_trigo
python main.py
```

---

## 💡 Melhorias que você pode adicionar depois

* ✔ Validação de dados (evitar erro de digitação)
* ✔ Cálculo de desconto por umidade
* ✔ Cadastro de motoristas
* ✔ Integração com Excel
* ✔ Interface gráfica (Tkinter)

---

## 🚀 Exemplo de uso

```
Fornecedor: João Silva
Peso (kg): 15000
Umidade (%): 13.5
```


