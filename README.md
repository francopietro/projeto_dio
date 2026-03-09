# Laboratório Azure - Gerenciamento de Máquinas Virtuais

## 📌 Descrição

Este repositório foi criado como parte do desafio prático da DIO com o objetivo de documentar o aprendizado sobre **gerenciamento de máquinas virtuais no Microsoft Azure**.

O projeto reúne **anotações, resumos, conceitos importantes e boas práticas** relacionadas à criação e administração de máquinas virtuais na plataforma Azure.

O material pode servir como **guia de consulta para estudos futuros e implementações práticas em ambientes de nuvem.**

---

# 🎯 Objetivos do laboratório

Durante este desafio foram aplicados os seguintes conceitos:

- Criação e gerenciamento de **máquinas virtuais no Microsoft Azure**
- Compreensão da arquitetura de **infraestrutura como serviço (IaaS)**
- Configuração de rede, armazenamento e segurança em VMs
- Documentação técnica utilizando **Markdown**
- Utilização do **GitHub como plataforma de compartilhamento técnico**

---

# ☁️ O que são Máquinas Virtuais no Azure

As **Máquinas Virtuais do Azure (Azure Virtual Machines)** são um serviço de computação que permite executar sistemas operacionais e aplicações na nuvem sem a necessidade de gerenciar hardware físico.

Esse serviço faz parte do modelo **Infrastructure as a Service (IaaS)**, onde o provedor de nuvem oferece a infraestrutura enquanto o usuário gerencia o sistema operacional e as aplicações.

Entre os principais benefícios estão:

- Escalabilidade sob demanda
- Alta disponibilidade
- Pagamento baseado em uso
- Integração com outros serviços da Azure

No Azure, as máquinas virtuais podem executar sistemas operacionais **Windows ou Linux** e são utilizadas para diversos cenários como servidores web, aplicações empresariais, ambientes de testes e desenvolvimento. :contentReference[oaicite:0]{index=0}

---

# 🧱 Componentes principais de uma VM no Azure

Uma máquina virtual no Azure é composta por vários recursos associados.

### 1️⃣ Compute
Responsável pela capacidade de processamento da VM, incluindo:

- CPU
- Memória RAM
- Tamanho da instância

O Azure oferece diversos **tipos de tamanhos de VM**, adequados para diferentes cargas de trabalho.

---

### 2️⃣ Storage

Cada VM possui discos associados:

- **Disco do sistema operacional**
- **Discos de dados adicionais**

Uma boa prática é manter os dados em discos separados do sistema operacional para facilitar recuperação em caso de falhas. :contentReference[oaicite:1]{index=1}

---

### 3️⃣ Rede

Os principais componentes de rede incluem:

- Virtual Network (VNet)
- Subnet
- Network Interface
- IP público ou privado

Também é possível aplicar regras de segurança através de **Network Security Groups (NSG)** para controlar o tráfego de entrada e saída.

---

### 4️⃣ Segurança

A segurança pode ser configurada através de:

- NSG (Network Security Groups)
- Microsoft Defender for Cloud
- Controle de acesso via RBAC
- Autenticação SSH ou RDP

---

# ⚙️ Etapas para criação de uma VM no Azure

A criação de uma máquina virtual pode ser realizada através de:

- Portal Azure
- Azure CLI
- PowerShell
- Templates ARM ou Bicep
- Terraform

### Passo a passo usando o Portal Azure

1. Acessar o **Portal do Azure**
2. Selecionar **Virtual Machines**
3. Clicar em **Create Virtual Machine**
4. Definir configurações básicas:
   - Subscription
   - Resource Group
   - Nome da VM
   - Região
5. Escolher a imagem do sistema operacional
6. Definir o tamanho da máquina virtual
7. Configurar autenticação
8. Definir rede e regras de segurança
9. Revisar configurações
10. Criar a máquina virtual

Após a criação, é possível acessar a VM através de:

- **RDP (Windows)**
- **SSH (Linux)**

---

# 📊 Alta disponibilidade

O Azure oferece diversas estratégias para garantir alta disponibilidade das máquinas virtuais:

### Zonas de Disponibilidade

As zonas são datacenters fisicamente separados dentro de uma região do Azure, garantindo maior resiliência em caso de falhas. :contentReference[oaicite:2]{index=2}

### Conjuntos de Dimensionamento (Scale Sets)

Permitem gerenciar grupos de máquinas virtuais e realizar **auto scaling** baseado na demanda. :contentReference[oaicite:3]{index=3}

---

# 💰 Modelo de custos

O custo das máquinas virtuais é baseado principalmente em:

- Tamanho da VM
- Sistema operacional
- Tempo de execução
- Tipo de armazenamento utilizado

O Azure cobra normalmente **por hora ou por minuto de uso**, enquanto o armazenamento é cobrado separadamente. :contentReference[oaicite:4]{index=4}

---

# 📚 Aprendizados adquiridos

Durante a realização do laboratório foi possível compreender:

- Como criar e configurar uma VM na Azure
- Estrutura de recursos dentro de um Resource Group
- Configuração de rede e segurança
- Gerenciamento do ciclo de vida de uma máquina virtual
- Monitoramento básico de recursos

Também foi possível perceber a importância da **documentação técnica para registrar processos e aprendizados**.

---

# 📂 Estrutura do repositório
projeto_dio
│
├── README.md
├── docs
│ └── azure-virtual-machines-notes.md
│
├── images
│ └── capturas de tela do laboratório
