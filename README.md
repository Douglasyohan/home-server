# 🏠 Homelab

> Um home server caseiro, barato e proposital. Roda em hardware modesto e foi construído com uma regra fixa: **simples, estável e sem over-engineering.**

Projeto pessoal de homelab montado sobre **Proxmox + Docker**, com armazenamento de arquivos auto-hospedado (Nextcloud), um **pipeline de backup versionado e automatizado**, e alertas em tempo real via **Telegram**. O foco nunca foi ter o lab mais cheio de coisas — foi ter um que **eu confio que volta do backup às 3h da manhã se precisar.**

---

## 🎯 Princípios do projeto

- **Barato e leve.** Roda em hardware antigo sem consumir tudo.
- **Backup é a prioridade nº 1.** Um lab que você não consegue restaurar é um brinquedo.
- **Sem exposição desnecessária.** Acesso externo só via Tailscale (VPN mesh) — zero port-forward público.
- **Modular.** Ferramenta compartilhada se escreve uma vez e se reusa; cada serviço pluga nela.
- **Código separado de dados.** Scripts num lugar, dados de backup em outro.

---

## 🖥️ Hardware

| Componente | Especificação |
|---|---|
| CPU | Intel Xeon E3-1220 v2 (4 cores) |
| RAM | 16 GB DDR3 |
| Disco de sistema | SSD 128 GB |
| Disco de armazenamento | HDD 1 TB |
| Hypervisor | Proxmox VE |

Hardware deliberadamente modesto — o desafio (e a graça) é tirar um serviço confiável dele sem desperdício.

---

## 🧱 Arquitetura

O host Proxmox roda uma VM (`debian-core`) que serve de host Docker para a stack de serviços. O acesso externo acontece exclusivamente pela malha do Tailscale.

```mermaid
flowchart TD
    Host[Host Proxmox] --> VM[VM debian-core · Docker host]
    VM --> NC[Nextcloud]
    VM --> DB[MariaDB]
    VM --> ND[Netdata · monitoramento]
    VM -. acesso remoto .-> TS[Tailscale · VPN mesh]
```

---

## 🐳 Stack de serviços

Containers Docker rodando na VM:

| Serviço | Imagem | Função |
|---|---|---|
| **Nextcloud** | `nextcloud:stable` | Armazenamento pessoal de arquivos |
| **MariaDB** | `mariadb:11` | Banco de dados do Nextcloud |
| **Netdata** | — | Monitoramento de métricas |

---

## 💾 Backup — o coração do projeto

Este é o módulo onde mais valeu investir engenharia. Roda **automático todo dia às 22h** e segue um pipeline com verificação de integridade ponta a ponta:

```mermaid
flowchart LR
    A[MariaDB] -->|dump consistente| S[Snapshot do dia]
    D[Dados Nextcloud] -->|rsync + hard links| S
    S -->|SHA256| C[Checksum]
    S -->|rsync| R[Segunda máquina na LAN]
    R --> V{Checksum confere?}
    V -->|sim| OK[✅ alerta Telegram]
    V -->|não| ERR[❌ alerta Telegram]
```

**O que ele faz de interessante:**

- **Dump consistente do banco** com `--single-transaction` — backup íntegro sem travar o serviço.
- **Snapshots versionados** via `rsync --link-dest`: cada dia é uma cópia completa e navegável, mas arquivos que não mudaram viram *hard links* pro dia anterior. Resultado: **30 dias de histórico ocupam quase o espaço de uma única cópia.**
- **Retenção automática** de 30 dias, com limpeza dos antigos espelhada também na máquina remota.
- **Cópia externa** para uma segunda máquina na rede local (defesa contra falha de disco).
- **Verificação de integridade no destino** — o checksum SHA256 é conferido *depois* da transferência. Backup que chegou corrompido é detectado, não descoberto tarde demais.
- **Tolerante a falha por design**: para no primeiro erro, descarta snapshots incompletos, e avisa no Telegram em qualquer cenário (✅ ou ❌).

---

## 🔔 Notificações

As notificações foram feitas como um **módulo independente e reutilizável** (`notify.sh`), não embutidas no script de backup. Qualquer serviço futuro do lab chama o mesmo módulo — basta apontar o "perfil" do bot.

Custo de recurso: praticamente zero. Não é um daemon — é um script que dispara um request, vive por um segundo e morre. Nada residente na RAM, alinhado com a régua de hardware modesto.

---

## 🗂️ Organização

Separação clara entre **código** (versionável, compartilhável) e **dados/segredos** (ficam só no servidor):

```
/opt/homelab/
├── lib/
│   └── notify.sh            # módulo de alerta (Telegram), reutilizável
├── scripts/
│   └── backup-nextcloud.sh  # pipeline de backup versionado
└── secrets/                 # credenciais — NUNCA versionadas
    └── telegram-backup.env
```

Os dados, snapshots e logs de backup vivem separados, fora da pasta de código.

---

## 🔐 Segurança

- **Segredos fora do versionamento.** Tokens e senhas vivem só no servidor, em arquivos com permissão restrita — nunca neste repositório.
- **Sem exposição pública.** Nenhum serviço é exposto para fora; o acesso remoto é todo intermediado pelo Tailscale.
- **Princípio do mínimo necessário** — se não precisa estar aberto, está fechado.

---

## 🛣️ Próximos passos

- [ ] Backup criptografado ponta a ponta
- [ ] Endurecimento do acesso remoto (Tailscale-only)
- [ ] Hardening do Nextcloud (performance + segurança)
- [ ] Notificações para mais serviços do lab (reaproveitando o módulo)

---

## 📝 Sobre

Construído de forma incremental e documentado conforme cresceu. A prioridade foi sempre a mesma: **estabilidade e simplicidade acima de tudo.** Cada decisão passou pela pergunta *"isso é mesmo necessário, ou é só firula?"*.
