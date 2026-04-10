---

# 🧠 Diagrama de Classes

<p align="center">
  <img src="https://github.com/user-attachments/assets/83b37ada-910f-47dd-8f51-1813aaf6733b" width="700"/>
</p>

---

## 📌 Descrição

O diagrama de classes representa a estrutura do sistema de assinatura de feira, modelando as principais entidades do domínio e suas relações.

As classes foram definidas com base no fluxo do sistema, abrangendo desde a autenticação do usuário até a finalização da assinatura.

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

### 📋 PlanoAssinatura
- Nome: string  
- Descricao: string  
- Valor: Double  

### 📦 PlanoItem
- QuantidadeMaxima: int  

### 🧾 Assinatura
- Status: string  
- DataCriacao: Date  
- ValorTotal: Double  

### 🧺 Cesta
- Semana: string  
- Status: string  
- Total: Double  

### 🧾 ItemCesta
- Quantidade: int  
- Subtotal: Double  

### 🥦 Produto
- Nome: string  
- PrecoUnitario: Double  
- Descricao: string  

### 🍎 Fruta (Especialização)
- Variedade: string  

### 🥕 Legume (Especialização)
- Variedade: string  

### 🥬 Verdura (Especialização)
- Variedade: string  

### 💳 Pagamento
- Status: string  
- Valor: Double  
- DataPagamento: Date  

### 💳 CartaoCredito
- Numero: string  
- Validade: string  
- Titular: string  
- CVV: string  

### 🏦 OperadoraCartaoCredito *(Classe Externa)*
- Nome: string  
- CodigoOperadora: string  

### 📱 CodigoConfirmacao
- Codigo: string  
- DataExpiracao: Date  
- Valido: boolean  

### 📡 ServicoSMS *(Classe Externa)*
- ApiKey: string  
- NomeProvedor: string  

### 🔢 Protocolo
- Numero: string  
- DataEmissao: Date  
- Descricao: string  

---

## 🎯 Objetivo

O diagrama tem como objetivo:

- Representar a organização estrutural do sistema  
- Definir claramente as responsabilidades de cada classe  
- Demonstrar os relacionamentos entre os elementos do domínio  
- Servir como base para a implementação do sistema  

---

## 🧠 Observações

- As classes **Fruta, Legume e Verdura** são especializações da classe Produto  
- A classe **ItemCesta** permite representar a quantidade de cada produto na cesta  
- As classes **ServicoSMS** e **OperadoraCartaoCredito** representam integrações externas  
- A classe **Protocolo** é responsável por identificar e registrar a finalização da assinatura  

---

