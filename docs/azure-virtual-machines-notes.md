# Documentação Técnica – Gerenciamento de Máquinas Virtuais no Azure

## Introdução

As máquinas virtuais são um dos serviços mais utilizados em plataformas de computação em nuvem. No Microsoft Azure, esse recurso permite criar ambientes computacionais completos na nuvem, possibilitando a execução de sistemas operacionais e aplicações sem a necessidade de adquirir hardware físico.

Este documento apresenta um resumo técnico dos conceitos relacionados ao gerenciamento de máquinas virtuais no Azure.

---

# Modelo de Computação em Nuvem

A computação em nuvem oferece três modelos principais de serviço.

## Infrastructure as a Service (IaaS)

Neste modelo, o provedor de nuvem fornece:

* Infraestrutura física
* Rede
* Armazenamento
* Virtualização

O usuário é responsável por:

* Sistema operacional
* Aplicações
* Configuração da VM
* Segurança do sistema

As máquinas virtuais fazem parte desse modelo.

---

# Arquitetura de uma Máquina Virtual

Uma VM no Azure é composta por diversos componentes.

## Resource Group

É um container lógico que agrupa recursos relacionados dentro da Azure.

Exemplos de recursos:

* Máquinas virtuais
* Redes virtuais
* Discos
* Endereços IP

---

## Virtual Network (VNet)

Uma rede virtual permite que os recursos se comuniquem entre si dentro da nuvem.

Ela funciona de forma semelhante a uma rede local tradicional.

---

## Subnet

A subnet divide uma rede virtual em segmentos menores, permitindo melhor organização e controle de tráfego.

---

## Network Interface

A interface de rede conecta a máquina virtual à rede virtual.

Cada VM precisa de pelo menos uma NIC.

---

## Discos

Uma máquina virtual utiliza discos gerenciados pelo Azure.

Tipos principais:

* Disco do sistema operacional
* Discos de dados

---

# Tipos de Máquinas Virtuais

O Azure oferece diversas famílias de máquinas virtuais para diferentes cenários.

## Série B

Indicada para cargas de trabalho de baixo custo e uso moderado.

---

## Série D

Uso geral, adequada para grande parte das aplicações.

---

## Série E

Otimizada para aplicações que exigem grande quantidade de memória.

---

## Série F

Otimizada para aplicações que exigem maior poder de processamento.

---

# Segurança em Máquinas Virtuais

Para proteger as máquinas virtuais, o Azure oferece diversos mecanismos.

## Network Security Groups

Permitem criar regras de firewall que controlam o tráfego de entrada e saída.

Exemplo de regras:

* Permitir SSH (porta 22)
* Permitir RDP (porta 3389)
* Bloquear portas não utilizadas

---

## RBAC – Role Based Access Control

Permite controlar quais usuários podem acessar ou modificar recursos do Azure.

---

## Azure Defender

Ferramenta de segurança que monitora vulnerabilidades e possíveis ameaças.

---

# Conexão com Máquinas Virtuais

## Conexão SSH

Utilizada para acessar máquinas Linux.

Exemplo:

```
ssh usuario@ip-da-maquina
```

---

## Conexão RDP

Utilizada para acessar máquinas Windows.

Ferramentas comuns:

* Remote Desktop
* Microsoft Remote Desktop

---

# Gerenciamento do Ciclo de Vida da VM

Uma máquina virtual pode passar por diversos estados:

* Running
* Stopped
* Deallocated
* Restarting

É importante entender esses estados pois eles influenciam diretamente no custo da VM.

Por exemplo:

Uma VM **Stopped (Deallocated)** não gera custo de processamento.

---

# Boas Práticas

Algumas boas práticas para utilização de máquinas virtuais no Azure incluem:

* Utilizar Resource Groups para organização
* Monitorar uso de CPU e memória
* Aplicar regras de segurança nas portas
* Realizar backups periódicos
* Desligar máquinas virtuais quando não estiverem em uso
* Utilizar discos separados para sistema e dados

---

# Monitoramento

O Azure oferece ferramentas para monitoramento de recursos.

Principais ferramentas:

* Azure Monitor
* Log Analytics
* Application Insights

Essas ferramentas permitem coletar métricas e logs importantes para análise de desempenho.

---

# Conclusão

O gerenciamento de máquinas virtuais no Azure é um processo essencial para quem trabalha com infraestrutura em nuvem.

Compreender os conceitos de rede, armazenamento, segurança e monitoramento é fundamental para criar ambientes confiáveis, seguros e escaláveis.

O conhecimento adquirido neste laboratório representa uma base importante para o desenvolvimento de habilidades em cloud computing e administração de infraestrutura.

---
