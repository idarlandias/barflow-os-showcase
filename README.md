<div align="center">

# 🍺 BarFlow OS

### Sistema de gestão para bares e restaurantes que **funciona sem internet**

*Offline-First · Zero-Latency · Resiliência Criptográfica*

![Status](https://img.shields.io/badge/status-em%20uso%20por%20cliente%20real-success?style=for-the-badge)
![Licença](https://img.shields.io/badge/licença-proprietária-lightgrey?style=for-the-badge)

![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=flat-square&logo=node.js&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-28-47848F?style=flat-square&logo=electron&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-WASM-003B57?style=flat-square&logo=sqlite&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-integrado-25D366?style=flat-square&logo=whatsapp&logoColor=white)

**~24.000 linhas** de código próprio · **51** arquivos de teste · **3** perfis de acesso · **100%** offline

</div>

---

## 📋 Índice

- [O problema](#-o-problema)
- [A solução](#-a-solução)
- [Interface](#-interface)
- [Recursos detalhados](#-recursos-detalhados)
- [Nota oficial de segurança](#️-nota-oficial-de-segurança-e-confiabilidade)
- [Desafios de engenharia](#-desafios-de-engenharia-que-resolvi)
- [Decisões técnicas](#-decisões-técnicas-que-valem-comentário)
- [Stack](#️-stack)
- [Contato](#-contato)

---

## 🎯 O problema

Restaurante pequeno tem três realidades que a maioria dos PDVs em nuvem ignora:

| Realidade | Consequência num PDV em nuvem |
|---|---|
| 🌐 **A internet cai** | Sábado à noite, casa cheia, e o caixa simplesmente para |
| 👤 **Ninguém tem equipe de TI** | O dono não vai configurar Meta Business Manager, webhook ou API key |
| 💻 **Hardware é limitado** | O "servidor" é o mesmo PC do caixa, muitas vezes modesto |

O BarFlow OS foi desenhado **a partir** dessas restrições, não apesar delas.

---

## 💡 A solução

Um servidor Node.js roda **na máquina do caixa**, na rede Wi-Fi local. Garçons acessam pelo celular (PWA), a cozinha por um monitor. Zero dependência de nuvem para a operação principal.

```mermaid
flowchart TD
    subgraph LOCAL["🏪 Rede local do restaurante — funciona sem internet"]
        Server["⚙️ Servidor Node.js<br/>HTTP + SSE + TLS"]
        DB[("🔐 SQLite cifrado<br/>AES-256-GCM")]
        Backup["💾 Backups rotativos<br/>automáticos"]

        Server <--> DB
        DB --> Backup

        Caixa["💼 Caixa / Gerente<br/>Electron desktop"]
        Garcom["📱 Garçons<br/>PWA no celular"]
        Cozinha["🍳 Cozinha<br/>Painel de preparo"]

        Caixa <-->|SSE tempo real| Server
        Garcom <-->|SSE tempo real| Server
        Cozinha <-->|SSE tempo real| Server
    end

    subgraph EXT["🌐 Integrações opcionais — degradam sem quebrar"]
        WA["💬 WhatsApp<br/>Baileys (QR) + Meta Cloud API"]
        IF["🛵 iFood<br/>Merchant API"]
    end

    Server -.->|microsserviços Python| WA
    Server -.->|microsserviços Python| IF

    style LOCAL fill:#0d3b3e,stroke:#4ab2bf,color:#fff
    style EXT fill:#3d2f14,stroke:#f29038,color:#fff
```

---

## 🖼️ Interface

<!-- Coloque os prints em docs/ e descomente:
<div align="center">

| Dashboard do gerente | Painel da cozinha |
|:---:|:---:|
| ![Dashboard](docs/dashboard.png) | ![Cozinha](docs/cozinha.png) |

| Cardápio e ficha técnica | Pedido chegando via WhatsApp |
|:---:|:---:|
| ![Cardápio](docs/cardapio.png) | ![WhatsApp](docs/whatsapp.png) |

</div>
-->

---

## ⚙️ Recursos detalhados

<details open>
<summary><b>🪑 Salão, Mesas e Comandas</b></summary>

- **Mapa de mesas visual** com status em tempo real (livre / ocupada / reservada) e filtro por setor
- **Comandas por mesa** com lançamento rápido de itens, observações por item e controle de couvert
- **Transferência de mesa** — move a comanda inteira sem perder histórico
- **Divisão de conta** por itens ou por pessoas, com pagamento parcial e múltiplas formas na mesma conta
- **Cancelamento com aprovação** — garçom solicita, gerente autoriza com senha, tudo registrado na trilha de auditoria

</details>

<details open>
<summary><b>🍳 Cozinha (KDS — Kitchen Display System)</b></summary>

- **Kanban de preparo** em três colunas: Pendentes → Em Preparo → Prontos
- **Alerta de atraso** automático em pedidos acima de 15 minutos
- **Tempo médio de preparo (TMP)** calculado em tempo real
- **Fluxo de delivery diferenciado** — pedidos de WhatsApp/iFood ganham o passo extra "🛵 Saiu para Entrega", que dispara aviso automático ao cliente
- **Aceite manual ou automático** de pedidos externos, configurável

</details>

<details open>
<summary><b>💬 Integração WhatsApp (dois canais)</b></summary>

- **Canal QR Code (Baileys)** — o dono escaneia um QR, como no WhatsApp Web. Sem Business Manager, sem token, sem webhook
- **Canal oficial (Meta Cloud API)** — para quem já tem conta business configurada
- **Parser de pedidos** interpreta a mensagem do cliente e monta a comanda automaticamente
- **Respostas automáticas** em cada etapa: recebido → aceito → em preparo → saiu para entrega
- **Cálculo de troco** e detecção de forma de pagamento direto do texto
- **Idempotência em SQLite** — mensagem duplicada nunca vira pedido duplicado
- **Reconexão automática** com backoff exponencial + alerta ao gerente se a sessão cair
- **Loja aberta/fechada** — fora do horário, o bot avisa o cliente em vez de aceitar pedido

</details>

<details open>
<summary><b>📦 Estoque e Ficha Técnica</b></summary>

- **Ficha técnica por produto** — cada item de preparo tem sua receita (insumo + quantidade)
- **Baixa automática de insumos** quando o pedido é finalizado; devolução automática se cancelado
- **Conversão de unidades** — compra em kg, consome em g; compra em litro, consome em ml
- **Bloqueio de venda** quando falta insumo, com aviso de qual está em falta
- **Alerta de estoque crítico** no dashboard, baseado em estoque mínimo por item
- **Custo por prato** calculado a partir da ficha técnica → margem real por item

</details>

<details open>
<summary><b>💰 Caixa e Financeiro</b></summary>

- **Dia operacional** com abertura (fundo de troco) e fechamento com conferência de gaveta
- **Sangria e suprimento** com registro e justificativa
- **Fechamento cego** — o sistema calcula o esperado e compara com o contado, apontando quebra ou sobra
- **Múltiplas formas de pagamento**: dinheiro, Pix, crédito, débito, iFood
- **Histórico de turnos anteriores** consultável, com reabertura de dia se necessário
- **Faturamento por hora** e comparativo semanal

</details>

<details open>
<summary><b>📊 Relatórios e Inteligência</b></summary>

- **Radar Inteligente** — análise local em tempo real da operação, com meta diária e progresso
- **Ranking de garçons** por vendas e comissão
- **KPIs ao vivo**: mesas ocupadas, consumo em aberto, faturamento, estoque crítico
- **Ticket médio**, itens mais vendidos e participação por categoria
- **Impressão térmica 80mm** (cupom) e **A4/PDF** (relatório gerencial)

</details>

<details open>
<summary><b>👥 Equipe e Controle de Acesso (RBAC)</b></summary>

- **Três perfis** com permissões rígidas e separadas: Gerente, Garçom, Cozinha
- **Trilha de auditoria** — todo desconto, cancelamento e estorno fica registrado com autor e motivo
- **Rate limiting** contra força bruta no login (5 tentativas → bloqueio temporário)
- **QR Code de acesso** para garçom e cozinha entrarem pelo celular sem digitar endereço

</details>

<details open>
<summary><b>🛠️ Operação e Distribuição</b></summary>

- **Instalador Windows** (NSIS) com assistente passo a passo, atalhos e desinstalador limpo
- **Licenciamento por HWID** — chave assinada, validada 100% offline
- **Cardápio digital** com QR Code para o cliente acessar pelo celular
- **Tema claro e escuro**, responsivo de desktop a celular
- **Backups automáticos rotativos** em pasta protegida do usuário

</details>

---

## 🛡️ Nota Oficial de Segurança e Confiabilidade

> Extraída da documentação técnica oficial do produto.

**O BarFlow OS é seguro e confiável para trabalhar no dia a dia.** Estes são os **5 pilares** que sustentam essa afirmação:

### 🔒 1. Segurança e Privacidade dos Dados (Blindagem Local)
Os dados de faturamento, vendas e clientes **não ficam expostos na internet pública**. O banco SQLite fica salvo no próprio computador do restaurante de forma **criptografada**, protegido contra acessos não autorizados.

### ⚡ 2. Operação Blindada Contra Quedas de Internet
Em sistemas 100% na nuvem, se a internet oscilar, **o restaurante para de funcionar**. No BarFlow OS o salão funciona via Wi-Fi local: mesmo sem internet externa, os garçons continuam anotando pedidos no celular, a cozinha continua recebendo na tela e o caixa continua cobrando.

### 🛡️ 3. Sistema Anti-Fraude e Controle de Perfis (RBAC)
Permissões rígidas por perfil:
- **Garçom** — só lança pedidos nas mesas (não cancela vendas nem vê faturamento total)
- **Cozinha** — só visualiza pratos e tempo de preparo
- **Gerente** — único com senha para descontos, sangrias e fechamento do dia

Qualquer estorno ou cancelamento fica gravado na **Trilha de Auditoria**.

### 💾 4. Backups Automáticos
A cada venda ou fechamento de turno, o sistema gera cópias de segurança automáticas em pasta protegida do usuário (`%APPDATA%`), evitando perda de histórico financeiro.

### 🏆 5. A Mesma Base de Gigantes da Tecnologia
- **Electron + Node.js** — a mesma tecnologia usada por Spotify, Slack, WhatsApp Desktop, Discord e VS Code
- **SQLite** — o banco de dados mais implantado do mundo, presente em sistemas de bordo de aviões, iPhones e Android

---

## 🔬 Desafios de engenharia que resolvi

Cada item abaixo é um problema real que apareceu em produção ou em teste com usuário de verdade.

### 🔌 Offline-first de verdade, não "offline com asterisco"

O sistema não degrada para um modo limitado quando a internet cai — ele **nunca dependeu dela**. Todo o núcleo roda local; integrações externas são estritamente opcionais e falham em silêncio sem derrubar a operação.

Isso teve consequência arquitetural direta: quando avaliei centralizar o WhatsApp numa VM na nuvem, **rejeitei o próprio plano** — quebraria a promessa central do produto. A alternativa foi rodar o cliente WhatsApp *dentro* do processo local.

### 🔐 Banco cifrado em repouso, com migração transparente

Banco SQLite cifrado com **AES-256-GCM**, chave derivada por máquina (nunca hardcoded). O detalhe que mais gosto: bancos antigos em texto puro são detectados pelo header e **migrados automaticamente** na primeira escrita — nenhum script de conversão, nenhum downtime.

Escrita atômica (`.tmp` + rename) e backups rotativos garantem que uma queda de energia no meio de um save não corrompa o caixa.

### 📲 Canal WhatsApp por QR Code — resolvendo o onboarding

A integração oficial exige Business Manager, número verificado, tokens e webhook. **Na prática, o dono do restaurante não consegue.** Implementei um segundo canal com [Baileys](https://github.com/WhiskeySockets/Baileys): escaneia o QR e acabou.

Bugs que **só apareceram testando com WhatsApp real** — nenhuma revisão de código pegaria:

| Bug | Causa raiz |
|---|---|
| Confirmação nunca chegava ao cliente | WhatsApp identifica o remetente por `@lid` (ID interno), não pelo telefone. O número real vem em `msg.key.senderPn` |
| Modal de QR expirava antes de conectar | Após o scan, o protocolo emite `stream:error 515` forçando reconexão — o ciclo real leva ~70s, o timeout era 60s |
| Conexão se perdia a cada requisição | O cliente Baileys estava declarado *dentro* do handler HTTP — uma instância nova por request. Corrigido com hoist para escopo de módulo, verificado via AST (`@babel/parser`), não por leitura |

### 📦 Empacotar dependências nativas no Electron

O instalador Electron não inclui `node_modules` — só o declarado em `build.files`. Bibliotecas como Baileys e sql.js precisam ser pré-compiladas em bundle único via **esbuild**. Validei rodando sob o `node.exe` portátil do próprio instalador, não sob o Node do sistema — que era onde o teste "passava" enganosamente.

### 🍔 Ficha técnica com baixa automática de insumos

Para o cliente real: **43 insumos, 226 itens de cardápio, 155 com ficha técnica completa** — incluindo 78 variações de pizza (26 sabores × 3 tamanhos) geradas por regra, não uma a uma.

### 🛡️ Auditoria de segurança contra os 10 furos comuns

Submeti o sistema a uma auditoria formal com regra de evidência obrigatória (citar `arquivo:linha`, sem suposição). Resultado: **7 de 10 reprovados, 5 críticos** — todos corrigidos.

Entre os achados: gerador de licenças exposto, backups servidos sem autenticação, senha padrão em arquivo versionado, painel administrativo sem rate limit. O protocolo que adotei — mostrar o `diff` antes de aplicar, um conserto por vez, nunca misturar autenticação e banco no mesmo commit — pegou dois erros meus antes que chegassem ao código.

---

## 🧠 Decisões técnicas que valem comentário

> **Por que HTTP nativo em vez de Express?**
> O servidor roda no PC do caixa, muitas vezes modesto. Menos dependências = menos superfície de ataque, boot mais rápido e binário menor para distribuir. O custo é escrever o roteamento à mão — aceitável para o tamanho do projeto.

> **Por que SSE e não WebSocket?**
> A comunicação é essencialmente unidirecional (servidor → terminais). SSE reconecta sozinho, atravessa proxy sem configuração e é trivial de implementar sobre HTTP nativo.

> **Por que SQLite em WASM?**
> Elimina compilação de binário nativo por plataforma — o mesmo arquivo funciona em qualquer máquina Windows, sem `node-gyp`, sem dor de cabeça no instalador.

> **Por que recusei a arquitetura em nuvem que eu mesmo tinha esboçado?**
> Porque ela quebrava a promessa central do produto (funcionar sem internet), introduzia custo recorrente de VM e criava um ponto único de falha para todos os clientes. A solução local resolve o mesmo problema de onboarding sem nenhum desses custos.

---

## 🏗️ Stack

| Camada | Tecnologia |
|---|---|
| **Backend** | Node.js (HTTP nativo, sem framework), SSE para tempo real, TLS local |
| **Frontend** | JavaScript vanilla, PWA, CSS custom properties (tema claro/escuro) |
| **Desktop** | Electron 28 + electron-builder (instalador NSIS) |
| **Banco** | SQLite via sql.js (WASM) + AES-256-GCM em repouso |
| **Integrações** | Baileys (WhatsApp QR), Meta Cloud API, iFood Merchant API |
| **Microsserviços** | Python 3.12 (processos auxiliares para integrações) |
| **Segurança** | HMAC-SHA256 nas senhas, tokens de sessão, licenciamento por HWID, rate limiting, ofuscação de código |

---

## 📌 Sobre este repositório

Este é um repositório de **apresentação**. O código-fonte é proprietário e permanece privado — o sistema é um produto comercial em operação, com dados de cliente real.

Fico à disposição para conversar sobre qualquer decisão técnica descrita aqui, ou demonstrar o sistema funcionando.

---

<div align="center">

## 📬 Contato

**Idarlan Magalhães**

*Desenvolvedor com foco em IA, Visão Computacional e sistemas full-stack*
*Residente em Tecnologia (IA) — programa SiDi / Softex*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-idarlandias-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/idarlandias/)
[![GitHub](https://img.shields.io/badge/GitHub-idarlandias-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/idarlandias)
[![Email](https://img.shields.io/badge/Email-idarlandais@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:idarlandais@gmail.com)

</div>
