<div align="center">

# 🍺 BarFlow OS

### Sistema de Gestão para Bares e Restaurantes com **SRE Autônomo, Auto-Recuperação e Cloud NOC**

*Offline-First · Zero-Latency · Resiliência Criptográfica · Auto-Cura Local · Telemetria em Nuvem*

[![Status](https://img.shields.io/badge/status-em%20uso%20por%20cliente%20real-success?style=for-the-badge&logo=statuspage&logoColor=white)](https://barflow-noc-136940089080.us-central1.run.app)
[![Cloud NOC](https://img.shields.io/badge/Google%20Cloud-Cloud%20Run-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://barflow-noc-136940089080.us-central1.run.app)
[![Telegram Bot](https://img.shields.io/badge/Telegram-Alertas%2024%2F7-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](#-notificações-em-tempo-real-telegram)
![Licença](https://img.shields.io/badge/licença-proprietária-lightgrey?style=for-the-badge)

<br/>

![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=flat-square&logo=node.js&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-28-47848F?style=flat-square&logo=electron&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-AES--256--GCM-003B57?style=flat-square&logo=sqlite&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-integrado-25D366?style=flat-square&logo=whatsapp&logoColor=white)
![iFood](https://img.shields.io/badge/iFood-Merchant%20API-EA1D2C?style=flat-square&logo=ifood&logoColor=white)

**+25.000 linhas** de código próprio · **SRE Autônomo** integrado · **Cloud NOC** no GCP · **100%** tolerante a falhas de rede

</div>

---

## 📋 Índice

- [O problema](#-o-problema)
- [A solução & Arquitetura](#-a-solução--arquitetura)
- [🛡️ SRE Autônomo: BarFlow Watchdog](#️-sre-autônomo-barflow-watchdog)
- [☁️ Central de Telemetria (Cloud NOC no GCP)](#️-central-de-telemetria-cloud-noc-no-gcp)
- [📲 Notificações em Tempo Real (Telegram)](#-notificações-em-tempo-real-telegram)
- [Interface](#-interface)
- [Recursos detalhados](#-recursos-detalhados)
- [Nota oficial de segurança](#️-nota-oficial-de-segurança-e-confiabilidade)
- [Desafios de engenharia que resolvi](#-desafios-de-engenharia-que-resolvi)
- [Decisões técnicas que valem comentário](#-decisões-técnicas-que-valem-comentário)
- [Stack](#️-stack)
- [Sobre este repositório](#-sobre-este-repositório)
- [Contato](#-contato)

---

## 🎯 O problema

Restaurante pequeno tem três realidades que a maioria dos PDVs em nuvem ignora:

| Realidade | Consequência num PDV em nuvem | Solução no BarFlow OS |
|---|---|---|
| 🌐 **A internet cai** | Sábado à noite, casa cheia, e o caixa simplesmente para | **100% Offline-First**: Operação local completa sem depender de nuvem externa |
| 👤 **Ninguém tem equipe de TI** | O dono não vai reiniciar portas, limpar locks ou tratar erros | **Watchdog Autônomo**: Auto-recuperação em menos de 6 segundos |
| 💻 **Hardware é modesto** | O "servidor" é o mesmo PC do caixa, muitas vezes limitado | **Zero-Latency & SQLite AES-GCM**: Uso mínimo de RAM e CPU |

O BarFlow OS foi desenhado **a partir** dessas restrições, não apesar delas.

---

## 💡 A solução & Arquitetura

O BarFlow OS combina o melhor de dois mundos: **execução local de altíssimo desempenho com zero latência** e **telemetria centralizada em nuvem para monitoramento proativo**.

```mermaid
flowchart TB
    subgraph RESTAURANTE["🏪 AMBIENTE LOCAL DO RESTAURANTE — Operação Offline-First"]
        direction TB
        
        subgraph CORE["⚙️ Núcleo Operacional"]
            Server["Node.js Backend<br/>HTTP / TLS + SSE Sync"]
            DB[("🔐 SQLite AES-256-GCM<br/>Transações ACID + WAL")]
            Sessions["💾 active_sessions.json<br/>Persistência Síncrona de Login"]
            Server <--> DB
            Server <--> Sessions
        end

        subgraph FRONTENDS["🖥️ Interfaces de Usuário"]
            Caixa["💼 Caixa / Gerente<br/>Electron Desktop"]
            Garcom["📱 Garçons — Salão<br/>PWA Mobile"]
            KDS["🍳 Cozinha — KDS<br/>Monitor de Pedidos"]
            
            Caixa <-->|SSE e REST| Server
            Garcom <-->|SSE e REST| Server
            KDS <-->|SSE e REST| Server
        end

        subgraph SRE["🤖 Suporte Técnico Autônomo"]
            Watchdog["BarFlow Watchdog — Python C-Compiled<br/>Auto-Cura · Circuit Breaker · Audit Log"]
            Watchdog -.->|Monitora Saúde a cada 4s| Server
            Watchdog -.->|Destrava Lock Órfão| DB
        end
    end

    subgraph CLOUD["☁️ GOOGLE CLOUD PLATFORM — GCP Cloud Run"]
        CloudNOC["🌐 BarFlow Cloud NOC — FastAPI + Docker<br/>Painel Central Multi-Lojas"]
        TelegramBot["📲 Bot Telegram @barflow_noc_bot<br/>Alertas Instantâneos para o Administrador"]
        
        Watchdog -->|Heartbeat e Telemetria| CloudNOC
        Watchdog -->|Alerta de Queda ou Recuperação| TelegramBot
        CloudNOC -->|Notificação de Status| TelegramBot
    end

    style RESTAURANTE fill:#0f172a,stroke:#38bdf8,color:#f8fafc
    style CLOUD fill:#1e1b4b,stroke:#818cf8,color:#f8fafc
    style CORE fill:#1e293b,stroke:#0ea5e9,color:#f8fafc
    style SRE fill:#14532d,stroke:#22c55e,color:#f8fafc
```

---

## 🛡️ SRE Autônomo: BarFlow Watchdog

Desenvolvido como um agente autônomo de confiabilidade (Site Reliability Engineering), o **BarFlow Watchdog** roda como processo guardião nativo no Windows:

- ⏱️ **Detecção Ultrarrápida (4s)**: Monitora constantemente o processo Node.js, tempo de resposta HTTP, integridade do SQLite e conexões externas.
- 🔄 **Auto-Recuperação em Níveis de Severidade**:
  - **Nível 1 (Automático)**: Reinício do processo travado, limpeza de locks órfãos (`server.lock`), liberação de portas e reconexão de integrações.
  - **Nível 2 (Supervisionado com Circuit Breaker)**: Limitação inteligente de tentativas com backoff exponencial (5s, 15s, 45s) para evitar tempestades de reinício.
  - **Nível 3 (Bloqueio Crítico de Segurança)**: Se o SQLite falhar no `PRAGMA integrity_check`, o reinício é imediatamente bloqueado para preservar a integridade física dos dados.
- 🔕 **Kill Switch Inteligente**: Permite pausar o monitoramento com 1 clique para manutenção ou atualizações sem loops de reinício.
- 📋 **Trilha de Auditoria SQLite**: Todos os eventos e ações de remediação são registrados com timestamp ISO-8601 em banco de auditoria local (`watchdog_audit.db`).

---

## ☁️ Central de Telemetria (Cloud NOC no GCP)

Uma central moderna de monitoramento construída em **Python FastAPI**, conteinerizada com **Docker** e hospedada no **Google Cloud Run**:

- 🌐 **Dashboard Multi-Lojas em Tempo Real**: Monitora simultaneamente o status de todas as unidades clientes (RAM, CPU, espaço em disco, versão do sistema, status do banco e integrações).
- 💓 **Heartbeat Resiliente**: Cada restaurante envia batimentos com métricas detalhadas. Se um cliente ficar sem sinal por mais de 3 minutos, a central sinaliza o alerta.
- 📊 **Histórico de Incidentes**: Visualização de todas as ações de auto-recuperação tomadas pelo Watchdog em cada loja.

---

## 📲 Notificações em Tempo Real (Telegram)

Integração direta com bot do Telegram para suporte proativo:

- 🚨 **Alerta Imediato de Queda**: Notifica quando um processo cai e o motivo do incidente.
- ✅ **Confirmação de Auto-Recuperação**: Avisa assim que o sistema foi restaurado com sucesso e o tempo total de downtime.
- 🔑 **Preservação de Sessões**: Informa que mesas e comandas continuam operando sem intervenção humana.
- 📈 **Resumo do Fechamento de Caixa**: Envio do relatório financeiro consolidado ao término do expediente.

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

### 🔄 Auto-recuperação com persistência síncrona de sessão em quedas forçadas (`taskkill /f`)

Quando o processo do servidor cai abruptamente no meio de um turno movimentado, o frontend entraria em loop de 401 se as sessões estivessem apenas na memória RAM.
Implementei um mecanismo de **dupla persistência**: tokens e credenciais ativas são gravados de forma síncrona em `active_sessions.json` e sincronizados no SQLite. Quando o Watchdog auto-recupera o Node.js em < 6 segundos, o backend restaura todas as sessões instantaneamente no boot. O frontend reconecta e esvazia a fila de pedidos pendentes sem intervenção humana e sem deslogar ninguém.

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

### 🛡️ Auditoria de segurança e Hashing com Argon2

Submeti o sistema a uma auditoria formal com regra de evidência obrigatória (citar `arquivo:linha`, sem suposição). Resultado: **7 de 10 reprovados, 5 críticos** — todos corrigidos.

Além disso, evoluímos a camada de autenticação para **Argon2id** (padrão ouro em segurança de senhas, resistente a ataques massivos via GPU/ASIC), calibrando o consumo de memória (`memoryCost: 65536, timeCost: 3`) para garantir segurança de nível bancário sem sobrecarregar o hardware modesto do caixa.

### 📦 Implantação Autônoma Multi-Máquinas (Zero-Config SRE)

Para permitir que o Watchdog fosse instalado em dezenas de restaurantes parceiros ou caixas adicionais sem exigir conhecimento técnico do operador:
- Criei um **Assistente Visual Nativo (1 clique)** que roda de forma limpa em qualquer versão do Windows.
- O motor de auto-recuperação executa **varredura dinâmica de caminhos** (`%LOCALAPPDATA%`, `%PROGRAMFILES%`, `C:\BarFlow OS`), encontrando e restaurando o backend em **< 4 segundos** mesmo que o BarFlow OS tenha sido instalado em diretórios customizados.
- A Central **Cloud NOC** conta com **Filtro Anti-Flood e Deduplicação com Cooldown**, garantindo que alertas no Telegram cheguem apenas em eventos reais e sem ruído repetitivo.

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

| Camada | Tecnologia |
|---|---|
| **Backend Local** | Node.js (HTTP nativo, sem framework), SSE para tempo real, TLS local |
| **Frontend Desktop / PWA** | JavaScript vanilla, PWA, CSS custom properties (Design Tokens, Dark Theme) |
| **Desktop App** | Electron 28 + electron-builder (instalador NSIS) |
| **Banco de Dados** | SQLite via sql.js (WASM) + AES-256-GCM em repouso |
| **SRE / Watchdog** | Python 3.13, Psutil, PyInstaller (Executável autônomo Windows com auto-cura < 4s) |
| **Cloud NOC** | Python FastAPI, Uvicorn, Docker, Google Cloud Run (com filtro Anti-Flood e Deduplicação) |
| **Notificações & Telemetria** | Telegram Bot API 24/7, Heartbeat SSE/HTTP, Trilha de Auditoria SQLite |
| **Integrações** | Baileys (WhatsApp QR), Meta Cloud API, iFood Merchant API, Link-Preview |
| **Segurança & Criptografia** | **Argon2** (hashing resistente a GPU), tokens de sessão com persistência síncrona, licenciamento por HWID, rate limiting |

---

## 📌 Sobre este repositório

Este é um repositório de **apresentação**. O código-fonte é proprietário e permanece privado — o sistema é um produto comercial em operação, com dados de cliente real.

Fico à disposição para conversar sobre qualquer decisão técnica descrita aqui, ou demonstrar o sistema funcionando.

---

<div align="center">

## 📬 Contato

**Idarlan Magalhães**

*Desenvolvedor com foco em IA, Confiabilidade de Sistemas (SRE) e Sistemas Full-Stack*  
*Residente em Tecnologia (IA) — programa SiDi / Softex*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-idarlandias-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/idarlandias/)
[![GitHub](https://img.shields.io/badge/GitHub-idarlandias-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/idarlandias)
[![Email](https://img.shields.io/badge/Email-idarlandais@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:idarlandais@gmail.com)

</div>
