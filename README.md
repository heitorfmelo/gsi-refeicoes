<a href="https://heitorfmelo.github.io"><img src="./assets/banner.svg" alt="GSI Refeições" width="100%"></a>

# 🏗️ GSI Refeições · O App da GSI Alimentação

![Status](https://img.shields.io/badge/Em_produ%C3%A7%C3%A3o-22ff88?style=for-the-badge&labelColor=0a0720)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white&style=for-the-badge&labelColor=0a0720)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white&style=for-the-badge&labelColor=0a0720)
![NF-e](https://img.shields.io/badge/NF--e-SEFAZ-ffc94d?style=for-the-badge&labelColor=0a0720)
![Linux](https://img.shields.io/badge/VPS_Linux-FCC624?logo=linux&logoColor=black&style=for-the-badge&labelColor=0a0720)

> **Repositório vitrine.** Case real em uso diário em [app.gsialimentacao.com](https://app.gsialimentacao.com). O código-fonte e os dados pertencem à operação e ficam em ambiente privado.

---

## 🎯 O desafio

A **[GSI Alimentação](https://gsialimentacao.com)** fornece refeições coletivas para obras e empresas em Aracaju (SE). Cada cliente tem várias obras, cada obra tem regras de preço e saldo, a cozinha precisa saber o que produzir, os motoristas precisam saber para onde ir e o faturamento sai em ciclos diferentes para cada cliente, por **duas empresas do grupo** com regimes tributários diferentes.

Antes, isso dependia de planilhas, mensagens e de um sistema pago só para emitir nota. Eu desenvolvo e mantenho o app que coloca **a operação inteira num lugar só**, do pedido à nota fiscal.

> Não confundir com o **[Nexora Refeitório](https://github.com/heitorfmelo/sistema-cantina)**, que é o produto para refeitórios dentro de empresas. O site institucional da GSI é outro case: [gsialimentacao.com](https://gsialimentacao.com).

---

## 👥 Quem usa

| Perfil | O que faz no app |
|---|---|
| **Clientes** | Pedem e acompanham as refeições de cada obra, veem relatórios e avaliam |
| **Encarregados de obra** | Pedem pelo app ou por um **link no WhatsApp, sem senha** |
| **Motoristas** | Seguem a rota do dia, registram cada entrega com foto e assinatura |
| **Equipe da GSI** | Produção, medições, faturamento, notas, estoque e qualidade |

---

## ⚙️ Módulos

### 🧾 Pedidos
* Pedido por obra e por tipo de refeição, com **preço próprio de cada cliente, obra e setor**.
* **Saldo de aditivo por obra:** criar, editar, aprovar, negar ou excluir pedido acerta o saldo automaticamente.
* **Link de pedido pelo WhatsApp** para o encarregado, sem login, registrando quem pediu ou alterou.
* **Vários logins na mesma obra**, sem deixar duas pessoas pedirem a mesma refeição no mesmo dia.

### 👨‍🍳 Cozinha e qualidade
* **Tela da cozinha (TV)** que se atualiza sozinha com o que produzir.
* **Checklists com fotos** da cozinha e dos veículos, para segurança dos alimentos.

### 🚚 Motoristas e rotas
* **Planejamento do dia** com a ordem das entregas e o que levar para cada obra.
* **Rastreio pelo Traccar Client** (iPhone e Android), configurado por **QR Code**, funcionando com a tela bloqueada.
* **Mapa (OpenStreetMap) e previsão de chegada com trânsito ao vivo (TomTom)** para avisar a obra.
* **Entrega comprovada** com foto, assinatura e quem recebeu. Fora da rota, nenhuma localização é gravada.

### 📦 Estoque da cozinha
* **Entrada pelo XML da NF-e** de compra, ligando cada item pelo código do fornecedor; a mesma nota nunca entra duas vezes.
* Quantidades decimais (2,5 kg), sugestão de compras e produtos inativos sem perder o histórico.

### 📊 Medições e fechamentos
* Fechamentos por **quinzena, mês, 21 a 20 ou 26 a 25**, conforme o contrato de cada cliente.
* Medições por planilha, painel financeiro por obra e exportação em **Excel e PDF**.
* **Avaliações das refeições** pelos clientes, com índice de satisfação (NPS).

### 🧾 Notas fiscais (NF-e) direto pela SEFAZ
* **Emissão de NF-e pelo próprio app**, sem sistema pago no meio, com **as duas empresas separadas**, cada uma com o **próprio certificado digital**.
* A partir do fechamento: o app mostra cada obra com o total, sugere o destinatário e marca o que sai como **nota** ou como **Pix**.
* **DANFE em PDF e XML**, envio por e-mail, **carta de correção, cancelamento e inutilização** de números.
* Impostos configuráveis por empresa e produto, já com os campos da **reforma tributária (IBS/CBS)**.
* Cadastro de destinatários com **busca pelo CNPJ** e **zip dos XMLs do mês para o contador**.
* XML validado nas regras oficiais da SEFAZ e conferido ao centavo com notas reais. **Status: em implantação**, começando pelo ambiente de homologação da SEFAZ.

---

## 🔐 Segurança e LGPD
* Perfis de acesso, **proteção CSRF**, bloqueio após senhas erradas, sessão que expira e **registro de tudo o que cada conta faz**.
* Certificados e XMLs guardados só no servidor; backup diário conferido.
* Política de privacidade com finalidade de cada dado; localização dos motoristas apagada após o prazo definido.

---

## 🛠️ Stack e infraestrutura

`Python` • `Flask` • `SQLAlchemy` • `MySQL` • `JavaScript` • `Bootstrap` • `PWA` • `NF-e / SEFAZ (XML assinado, DANFE)` • `Traccar` • `OpenStreetMap` • `TomTom` • `openpyxl` • `xhtml2pdf` • `Gunicorn` • `systemd` • `VPS Linux`

---

<div align="center">

### 💬 Sua empresa tem uma operação parecida?

Eu construo o sistema sob medida para o seu processo, inclusive com emissão de nota fiscal.

<a href="https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20o%20case%20GSI%20no%20GitHub%20e%20quero%20saber%20mais."><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/whatsapp.svg" alt="Falar no WhatsApp" height="56"></a>
<a href="https://heitorfmelo.github.io"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/portfolio.svg" alt="Portfólio 3D" height="56"></a>
<a href="https://github.com/heitorfmelo"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/github.svg" alt="Todos os produtos" height="56"></a>

**[💬 Chamar no WhatsApp](https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20o%20case%20GSI%20no%20GitHub%20e%20quero%20saber%20mais.) · [🌐 Abrir o portfólio 3D](https://heitorfmelo.github.io) · [🧊 Ver todos os produtos](https://github.com/heitorfmelo)**

**[💬 Chamar no WhatsApp](https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20o%20case%20GSI%20no%20GitHub%20e%20quero%20saber%20mais.) · [🌐 Abrir o portfólio 3D](https://heitorfmelo.github.io) · [🧊 Ver todos os produtos](https://github.com/heitorfmelo)**

<sub>© Nexora Team · Heitor Freitas Melo · Todos os direitos reservados. Repositório vitrine: o código-fonte não é público.</sub>

</div>
