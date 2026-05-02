# 🥦 Sistema de Assinatura de Feira

---

## 📌 Visão Geral
Este projeto apresenta um sistema de assinatura de entrega semanal de frutas, legumes e verduras.

O usuário pode:
- Montar sua cesta personalizada  
- Escolher plano  
- Informar endereço  
- Realizar pagamento  
- Receber confirmação com protocolo  

---

# 🔄 Fluxo do Sistema

O sistema segue o seguinte fluxo:

1. Entrada no sistema  
2. Validação por celular (SMS)  
3. Escolha de plano  
4. Montagem da cesta  
5. Revisão e endereço  
6. Pagamento  
7. Confirmação e protocolo  

---

# 📱 Protótipo de Telas

## 🟢 Tela 0 — Tela Inicial
<p align="center">
  <img src="https://github.com/user-attachments/assets/4287090b-6598-4844-bc8d-c85c90db1b38" width="300"/>
</p>

Interface inicial apresentando o fluxo do sistema:
- Montar cesta  
- Escolher pagamento  
- Receber em casa  

---

## 🔐 Tela 1 — Número de Celular
<p align="center">
  <img src="https://github.com/user-attachments/assets/1e6e3dec-98d9-4ed9-bf3d-344b28728f5a" width="300"/>
</p>

O usuário informa seu número de celular para iniciar o processo.

---

## 📩 Tela 2 — Código de Confirmação
<p align="center">
  <img src="https://github.com/user-attachments/assets/1ea7d14c-ee43-4d73-8811-6db481e4e1a6" width="300"/>
</p>

Validação do usuário através de código enviado por SMS.

---

## 📋 Tela 3 — Escolha de Plano
<p align="center">
  <img src="https://github.com/user-attachments/assets/ba719a0c-1031-4d73-99b6-cc1fd8dca43a" width="300"/>
</p>

Seleção do plano de assinatura disponível.

---

## 🍎 Tela 4 — Escolha de Frutas
<p align="center">
  <img src="https://github.com/user-attachments/assets/4abd8acd-4c88-4fcf-b7ed-3b601fd28003" width="300"/>
</p>

Usuário seleciona as frutas desejadas conforme o plano.

---

## 🥕 Tela 5 — Escolha de Legumes
<p align="center">
  <img src="https://github.com/user-attachments/assets/a549738f-3c4d-477b-9e74-98d79b4ee964" width="300"/>
</p>

Seleção dos legumes disponíveis.

---

## 🥬 Tela 6 — Escolha de Verduras
<p align="center">
  <img src="https://github.com/user-attachments/assets/853bee1b-1bef-4452-9dd2-4c62f6169432" width="300"/>
</p>

Seleção das verduras disponíveis.

---

## 🧺 Tela 7 — Revisão da Cesta + Endereço
<p align="center">
  <img src="https://github.com/user-attachments/assets/552ee030-8904-4a93-81d1-e43f74b3bca1" width="300"/>
</p>

O sistema exibe:
- Itens escolhidos  
- Quantidades  
- Campo para endereço de entrega  

---

## 💳 Tela 8 — Pagamento
<p align="center">
 <img src="https://github.com/user-attachments/assets/1b664603-1aec-4fb7-ab91-6c7c3f64e1e9" width="300"/>
</p>]

Usuário informa os dados do cartão de crédito para finalizar a assinatura.

---

## ✅ Tela 9 — Protocolo
<p align="center">
  <img src="https://github.com/user-attachments/assets/6314b745-0cda-4b11-ac3c-be37d3a555f2" width="300"/>
</p>

Exibição de:
- Confirmação da assinatura  
- Dados da entrega  
- Número de protocolo  

---

# 🧠 Modelo de Domínio

## 📊 Lista de Classes Candidatas (Atualizada)

A partir da evolução do projeto, o modelo foi refinado, mantendo apenas as classes essenciais para o domínio do sistema.

As principais classes candidatas consideradas foram:

- Assinante  
- Endereco  
- Assinatura  
- Cesta  
- ItemCesta  
- Produto  
- PlanoAssinatura 
- Pagamento  
- CartaoCredito  
- CodigoConfirmacao  
- Protocolo  

---

## 🧠 Observação

Durante a modelagem, algumas classes foram removidas por não agregarem valor direto ao domínio, tornando o diagrama mais simples, claro e consistente.


---

---

# 🎥 Vídeo de Apresentação

<p align="center">
  <a href="https://youtu.be/Rw-_7LBLPYg" target="_blank">
    <img src="https://img.icons8.com/ios-filled/100/000000/play-button-circled.png" width="80"/>
  </a>
</p>

<p align="center">
  ▶️ Clique na imagem para assistir ao vídeo explicativo
</p>

---

## 📌 Sobre o Vídeo

O vídeo apresenta uma demonstração completa do sistema desenvolvido, incluindo:

- Navegação entre todas as telas do protótipo  
- Explicação do fluxo de assinatura  
- Etapas de seleção da cesta  
- Processo de pagamento  
- Geração do protocolo final  

---

# 👨‍💻 Autor

Jean Carlos  
Projeto de Software — Mackenzie