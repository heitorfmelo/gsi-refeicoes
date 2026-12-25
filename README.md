<a href="https://heitorfmelo.github.io"><img src="./assets/banner.svg" alt="GSI Refeições" width="100%"></a>

# 🏗️ GSI Refeições · O App da GSI Alimentação

![Status](https://img.shields.io/badge/Em_produ%C3%A7%C3%A3o-22ff88?style=for-the-badge&labelColor=0a0720)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white&style=for-the-badge&labelColor=0a0720)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white&style=for-the-badge&labelColor=0a0720)
![NF-e](https://img.shields.io/badge/NF--e-SEFAZ-ffc94d?style=for-the-badge&labelColor=0a0720)
![Linux](https://img.shields.io/badge/VPS_Linux-FCC624?logo=linux&logoColor=black&style=for-the-badge&labelColor=0a0720)

> **Repositório vitrine.** Case real em uso diário em [app.gsialimentacao.com](https://app.gsialimentacao.com). O código-fonte e os dados pertencem à operação e ficam em ambiente privado.

---

## 📸 Telas

<table>
<tr><td width="50%" valign="top"><img src="docs/telas/gsi_painel.jpg" alt="Painel gerencial: faturamento, refeições servidas, pedidos e NPS do período" width="100%"><br><sub>Painel gerencial: faturamento, refeições servidas, pedidos e NPS do período</sub></td><td width="50%" valign="top"><img src="docs/telas/gsi_visao.jpg" alt="Visão geral do período comparando ciclos e empresas" width="100%"><br><sub>Visão geral do período comparando ciclos e empresas</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/gsi_tv.jpg" alt="TV da cozinha com os pedidos liberados por obra, ao vivo" width="100%"><br><sub>TV da cozinha com os pedidos liberados por obra, ao vivo</sub></td><td width="50%" valign="top"><img src="docs/telas/gsi_motoristas.jpg" alt="Motoristas e rotas: os carros no mapa, entregas feitas e km rodados no dia" width="100%"><br><sub>Motoristas e rotas: os carros no mapa, entregas feitas e km rodados no dia</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/gsi_execucao.jpg" alt="Linha do tempo da rota: cada entrega com hora, local conferido e quem recebeu" width="100%"><br><sub>Linha do tempo da rota: cada entrega com hora, local conferido e quem recebeu</sub></td><td width="50%" valign="top"><img src="docs/telas/gsi_m_entrega.jpg" alt="Celular do motorista: próxima entrega, o que levar e atalhos para Waze e Google Maps" width="100%"><br><sub>Celular do motorista: próxima entrega, o que levar e atalhos para Waze e Google Maps</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/gsi_m_entreguei.jpg" alt="Confirmação da entrega com nome, foto e assinatura com o dedo" width="100%"><br><sub>Confirmação da entrega com nome, foto e assinatura com o dedo</sub></td><td width="50%" valign="top"><img src="docs/telas/gsi_m_acompanha.jpg" alt="A obra acompanha a chegada: carro no mapa, entregas antes da sua e previsão" width="100%"><br><sub>A obra acompanha a chegada: carro no mapa, entregas antes da sua e previsão</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/gsi_estoque.jpg" alt="Controle de estoque com alertas de compra" width="100%"><br><sub>Controle de estoque com alertas de compra</sub></td><td width="50%" valign="top"><img src="docs/telas/gsi_custos.jpg" alt="Custos e margem por obra pela ficha técnica" width="100%"><br><sub>Custos e margem por obra pela ficha técnica</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/gsi_nps.jpg" alt="Qualidade (NPS): notas e comentários das obras" width="100%"><br><sub>Qualidade (NPS): notas e comentários das obras</sub></td><td width="50%" valign="top"><img src="docs/telas/gsi_site.jpg" alt="Página inicial com vídeo, a GSI em números e chamada para cotação" width="100%"><br><sub>Página inicial com vídeo, a GSI em números e chamada para cotação</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/gsi_site_cotacao.jpg" alt="Cotação online com aviso de uso dos dados" width="100%"><br><sub>Cotação online com aviso de uso dos dados</sub></td><td width="50%" valign="top"><img src="docs/telas/gsi_site_connect.jpg" alt="GSI Connect: publicações da nutricionista, notícias e avaliações" width="100%"><br><sub>GSI Connect: publicações da nutricionista, notícias e avaliações</sub></td></tr>
</table>

<sub>Telas tiradas do sistema rodando com dados fictícios.</sub>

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
* **Entrega comprovada** com várias fotos com legenda, assinatura e quem recebeu, e um check na tela confirmando o registro. Fora da rota, nenhuma localização é gravada.
* **Comprovante pelo WhatsApp** com endereço seguro e código aleatório.
* **Funciona sem internet:** entregas e pontos de GPS ficam no celular e são enviados sozinhos quando a conexão volta, sem duplicar.
* **Não perde pontos:** quando o rastreador descarrega muitos pontos de uma vez, o servidor organiza a fila e tenta de novo sozinho.
* **Filtro de GPS inteligente:** descarta leituras imprecisas e saltos impossíveis; um trecho sem sinal é medido pelas ruas, não em linha reta.
* **Mapa para o motorista** durante a rota.

### 📦 Estoque da cozinha
* **Entrada pelo XML da NF-e** de compra, ligando cada item pelo código do fornecedor; a mesma nota nunca entra duas vezes.
* **Compra em caixa, sai em unidade:** cadastra o que vem em cada embalagem (caixa com 8 caixinhas de 15 sucos) e o sistema converte sozinho.
* Quantidades decimais (2,5 kg), sugestão de compras e produtos inativos sem perder o histórico; depois de editar, a tela volta para a mesma página e busca.

### 📊 Medições e fechamentos
* Fechamentos por **quinzena, mês, 21 a 20 ou 26 a 25**, conforme o contrato de cada cliente.
* Medições por planilha, painel financeiro por obra e exportação em **Excel e PDF**; as planilhas saem prontas para imprimir em A4, com o cabeçalho em cada página.
* **Diluição sob medida:** só café, almoço, lanche, janta ou tudo, incluindo sábado, domingo ou os dois.
* **Avaliações das refeições** pelos clientes, com índice de satisfação (NPS).

### 🧾 Notas fiscais (NF-e) direto pela SEFAZ
* **Emissão de NF-e pelo próprio app**, sem sistema pago no meio, com **as duas empresas separadas**, cada uma com o **próprio certificado digital**.
* A partir do fechamento: o app mostra cada obra com o total, sugere o destinatário e marca o que sai como **nota** ou como **Pix**.
* **DANFE em PDF e XML**, envio por e-mail, **carta de correção, cancelamento e inutilização** de números.
* Impostos configuráveis por empresa e produto, já com os campos da **reforma tributária (IBS/CBS)**.
* Cadastro de destinatários com **busca pelo CNPJ** e **zip dos XMLs do mês para o contador**.
* XML validado nas regras oficiais da SEFAZ e conferido ao centavo com notas reais. **Produção e homologação separadas:** notas de teste ficam à parte e podem ser apagadas; nota de produção, não.

---

## ⚡ Desempenho e celular
* Telas pré-carregadas, navegação sem recarregar a página e arquivos compactados guardados no navegador.
* Bibliotecas servidas pelo próprio servidor, sem depender de serviços de fora.
* **À prova de duplo clique:** o mesmo pedido nunca é enviado duas vezes.
* **Rascunho automático:** se a sessão expira, o que foi digitado volta preenchido depois do login. Senhas e arquivos nunca são guardados.
* Internet ruim não trava a tela, e a mensagem de erro avisa que os dados continuam lá.
* Layout revisado no celular e no computador, **contraste no padrão WCAG AA**, botões com nome para leitor de tela e páginas de erro amigáveis.

---

## 🔐 Segurança (app e site)

**Contas e login**
* Bloqueio de senhas erradas por usuário e pela conexão real, com espera automática: um robô não escapa trocando de endereço.
* **Conta desativada sai na hora**, inclusive de um celular perdido.
* **Trocar a senha derruba todos os acessos antigos**, incluindo o "lembrar login".
* Aviso automático ao administrador quando a senha de um administrador muda, quando alguém entra de um endereço novo ou é bloqueado.
* Senhas sempre criptografadas; depois de um login expirado, a pessoa volta para a tela onde estava, nunca para um site de fora.

**Páginas e links**
* **Política de conteúdo (CSP):** a página só executa scripts do próprio sistema. HTTPS obrigatório, proteção contra ser embutida em outro site e câmera e microfone bloqueados onde não são usados.
* **Proteção CSRF** em todo formulário.
* **Links enviados sempre com o domínio oficial** (comprovante no WhatsApp, QR do rastreador), o que impede a técnica de roubar contas por links falsos.
* **Só o domínio oficial responde:** um site clone apontando para o servidor recebe "não encontrado".
* **Arquivos conferidos pelo conteúdo**, não só pela extensão: fotos de entrega, imagens do site e XML de nota fiscal.
* **Cada cliente só vê a própria empresa e as obras liberadas para ele.**
* Nenhuma senha no código-fonte e código publicado compactado, com cláusula de cópia proibida nos termos de uso.

**Auditoria**
* Revisão de segurança pelo **método security-audit da Cloudflare**: só conta como falha o que permite acessar ou alterar o que não é seu, sempre comprovado em teste isolado com dados fictícios.
* Acesso testado entrando como cada tipo de usuário e tentando abrir todas as telas administrativas.
* **Testes de invasão:** 14 tipos de ataque feitos de verdade, em 25 verificações no app e 18 no site, todas aprovadas. Fecharam script escondido em nomes e posts, redirecionamento para site externo, o mesmo saldo de aditivo gasto por dois pedidos ao mesmo tempo e tentativa de adivinhar os códigos dos celulares.
* **25 cenários de uso real** aplicados e documentados (queda de internet, bateria, sessão expirada, duplo clique, arquivo grande e outros).
* **Registro de tudo** que é feito no sistema, inclusive as movimentações de estoque.

---

## 🛡️ Privacidade (LGPD)
* Política de Privacidade, Termos de Uso e página de Acessibilidade no app e no site, com link no rodapé e no login.
* Coleta só do necessário; localização dos motoristas só durante a rota e apagada após o prazo definido.
* Certificados e XMLs guardados só no servidor, com backup diário conferido.

---

## 🌐 O site · [gsialimentacao.com](https://gsialimentacao.com)
* Seis páginas, cotação online, assistente virtual **Joca** e painel próprio para a equipe atualizar o site.
* **Bonito ao compartilhar:** imagem, título e descrição próprios em cada página no WhatsApp e nas redes.
* **SEO:** título e descrição únicos por página, sitemap e dados da empresa no formato que o Google lê.
* **GEO:** arquivo que apresenta a empresa às IAs (ChatGPT, Gemini e Perplexity).
* **Mídia muito mais leve, com a mesma imagem na tela:**

  | Arquivo | Antes | Depois |
  |---|---|---|
  | Vídeo da capa | 4,7 MB | 0,45 MB |
  | Animação de entrada | 4,7 MB | 0,2 MB |
  | Foto do mascote | 593 KB | 35 KB |

* **Abertura e animações:** a logo se monta na abertura, as cores são as exatas da marca, os títulos entram palavra por palavra e os números rolam. Quem pede menos movimento no celular vê tudo parado.
* Botão fixo de WhatsApp no celular com a mensagem de cotação pronta.
* Avaliações só aparecem depois de aprovadas; painel protegido, fora do Google e sem cache.
* Só cookies essenciais, por isso não precisa de banner de cookies.

---

## 🛠️ Stack e infraestrutura

`Python` • `Flask` • `SQLAlchemy` • `MySQL` • `JavaScript` • `Bootstrap` • `PWA` • `NF-e / SEFAZ (XML assinado, DANFE)` • `Traccar` • `OpenStreetMap` • `TomTom` • `openpyxl` • `xhtml2pdf` • `Gunicorn` • `systemd` • `VPS Linux`

---

<div align="center">

### 💬 Sua empresa tem uma operação parecida?

Eu construo o sistema sob medida para o seu processo, inclusive com emissão de nota fiscal.

<a href="https://wa.me/5579998500905?text=Ol%C3%A1%2C%20Heitor!%20Vim%20pelo%20GitHub%20(case%20GSI%20Alimenta%C3%A7%C3%A3o)%20e%20quero%20um%20sistema%20como%20esse%20para%20a%20minha%20empresa."><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/whatsapp.svg" alt="Falar no WhatsApp" height="56"></a>
<a href="https://heitorfmelo.github.io"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/portfolio.svg" alt="Portfólio 3D" height="56"></a>
<a href="https://github.com/heitorfmelo"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/github.svg" alt="Todos os produtos" height="56"></a>

**[💬 Chamar no WhatsApp](https://wa.me/5579998500905?text=Ol%C3%A1%2C%20Heitor!%20Vim%20pelo%20GitHub%20(case%20GSI%20Alimenta%C3%A7%C3%A3o)%20e%20quero%20um%20sistema%20como%20esse%20para%20a%20minha%20empresa.) · [🌐 Abrir o portfólio 3D](https://heitorfmelo.github.io) · [🧊 Ver todos os produtos](https://github.com/heitorfmelo)**

<sub>© Nexora Team · Heitor Freitas Melo · Todos os direitos reservados. Repositório vitrine: o código-fonte não é público.</sub>

</div>
