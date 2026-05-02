---

# 🧠 Diagrama de Classes

<p align="center">
  <img src="https://github.com/user-attachments/assets/dc4b3715-4e55-486a-ba57-7223da86eb9b" width="700"/>
</p>

---

## 📌 Descrição

O diagrama de classes representa a estrutura do sistema de assinatura de feira, evidenciando as principais entidades do domínio e seus relacionamentos.

O modelo foi simplificado em relação à versão inicial, removendo classes desnecessárias e focando nas entidades centrais do sistema.

---

## 🧱 Principais Classes

### 👤 Assinante
- Nome: string  
- Celular: string  

### 📍 Endereco
- Rua: string  
- Numero: string  
- Bairro: string  
- Cidade: string  
- CEP: string  

### 📋 Assinatura
- Status: string  
- DataCriacao: Date  
- NumeroProtocolo: string  

### PlanoAssinatura
- nome: string
- descricao: string
- valorMensal: Double
- qtdMaxFruta: int
- qtdMaxLegume: int
-qtdMaxVerdura: int 

### 📦 Cesta
- Semana: string  
- Status: string  
- Total: Double  

### 🧾 ItemCesta
- Quantidade: int  

### 🥦 Produto
- Nome: string  
- PrecoUnitario: Double  
- Descricao: string  
- Unidade: string
- Categoria: string

### 💳 Pagamento
- Status: string  
- Valor: Double  
- DataPagamento: Date  

### 💳 CartaoCredito
- Numero: string  
- Validade: string  
- Titular: string  
- CVV: string
- Bandeira: string  

### 📡 CodigoConfirmacao
- Codigo: string  
- DataExpiracao: Date  
- Valido: boolean  

### 🔢 Protocolo
- Numero: string  
- DataEmissao: Date  
- Descricao: string  

---

## 🎯 Objetivo

- Representar a estrutura do sistema  
- Definir responsabilidades das classes  
- Demonstrar relações entre os elementos  
- Servir como base para implementação  

---

## 🧠 Observações

- Produto é uma classe genérica com especializações (Fruta, Legume e Verdura)  
- Cesta é composta por vários ItemCesta  
- ItemCesta representa a relação entre Produto e Cesta  
- Pagamento está associado à finalização da assinatura  
- O modelo foi simplificado para melhorar clareza e organização  

---