# ☁️ Azure - Confiabilidade, Armazenamento, VMs e Bancos de Dados

Este repositório reúne conceitos fundamentais para profissionais e estudantes que desejam compreender **confiabilidade em nuvem**, **redundância de dados**, bem como a **criação e configuração de Máquinas Virtuais (VMs)** e **bancos de dados SQL** no **Microsoft Azure**.

---

## 📊 Métricas de Confiabilidade (SLA)

O **SLA (Service Level Agreement)** representa o compromisso do Azure em garantir a disponibilidade mínima de um serviço.  
Veja a relação entre SLA e tempo de inatividade permitido:

| SLA (%)   | Inatividade por semana | Inatividade por mês | Inatividade por ano |
|-----------|------------------------|---------------------|---------------------|
| **99%**      | 1,68 hora             | 7,2 horas           | 3,65 dias           |
| **99,9%**    | 10,1 minutos          | 43,2 minutos        | 8,76 horas          |
| **99,95%**   | 5 minutos             | 21,6 minutos        | 4,38 horas          |
| **99,99%**   | 1,01 minuto           | 4,32 minutos        | 52,56 minutos       |
| **99,999%**  | 6 segundos            | 25,9 segundos       | 5,26 minutos        |

---

## 🗄️ Zonas de Armazenamento e Redundância no Azure

Ao criar uma **conta de armazenamento**, define-se o nível de **redundância**.  
Isso impacta diretamente em custo, disponibilidade e proteção contra falhas.

- **LRS**: 3 cópias locais em um único datacenter.  
- **ZRS**: cópias distribuídas em zonas de disponibilidade.  
- **GRS**: replicação para uma região secundária.  
- **GZRS**: combinação de ZRS + GRS, nível máximo de durabilidade.  
- **RA-GRS/RA-GZRS**: permitem leitura da região secundária.  

---

## 💻 Criação de Máquinas Virtuais (VMs)

As **Máquinas Virtuais do Azure (Azure Virtual Machines)** permitem criar ambientes de computação sob demanda, altamente configuráveis.

### 🔹 Passos principais para criar uma VM no Azure
1. **Acessar o Portal do Azure**  
   - Navegue até **Máquinas Virtuais** > **Criar** > **Máquina Virtual**.

2. **Configurações básicas**
   - **Assinatura** e **Grupo de Recursos**: onde a VM será alocada.  
   - **Nome da VM** e **Região**: define localização geográfica.  
   - **Imagem**: escolha do sistema operacional (Windows Server, Ubuntu, etc.).  
   - **Tamanho**: define quantidade de **vCPUs, memória e custo**.  

3. **Autenticação**
   - Pode ser feita via **usuário e senha** ou **chave SSH** (mais seguro).  

4. **Rede**
   - Criação/uso de uma **VNet** e **Sub-rede**.  
   - Configuração de **IP Público** e regras de firewall (NSG).  

5. **Discos**
   - Disco do sistema operacional (SSD Premium, SSD Standard ou HDD).  
   - Discos adicionais podem ser anexados para dados.  

6. **Alta disponibilidade (opcional)**
   - **Conjuntos de Disponibilidade** ou **Zonas de Disponibilidade** para tolerância a falhas.  

7. **Revisar e Criar**
   - Validar as configurações e provisionar a VM.  

### 🔹 Casos de Uso
- Hospedagem de aplicações legadas.  
- Ambientes de desenvolvimento/teste.  
- Execução de workloads que exigem controle total do SO.  

---

## 🗃️ Criação de Banco de Dados SQL (Azure SQL Database)

O **Azure SQL Database** é um serviço PaaS (Platform as a Service) que fornece banco de dados SQL totalmente gerenciado, escalável e seguro.

### 🔹 Modelos de Implantação
- **Banco Único (Single Database)**: isolado, ideal para aplicações independentes.  
- **Pool Elástico**: vários bancos compartilhando recursos.  
- **Instância Gerenciada (Managed Instance)**: maior compatibilidade com SQL Server on-premises.  

### 🔹 Passos principais para criar um Banco SQL no Azure
1. **Acessar o Portal do Azure**  
   - Ir até **Azure SQL** > **Criar Banco de Dados SQL**.

2. **Configurações básicas**
   - **Assinatura** e **Grupo de Recursos**.  
   - **Nome do banco** e **servidor lógico** (ou criar um novo servidor).  
   - **Região**: define onde os dados serão hospedados.  

3. **Camada de desempenho**
   - **DTU-based**: modelo simplificado (Basic, Standard, Premium).  
   - **vCore-based**: mais flexibilidade, escolha de núcleos virtuais e memória.  

4. **Autenticação e segurança**
   - Definição de **usuário administrador** e senha.  
   - Configuração de **firewall e redes** (permitir IPs específicos ou VNets).  

5. **Backup e Redundância**
   - Backups automáticos incluídos.  
   - Opção de **Geo-replicação Ativa** para alta disponibilidade.  

6. **Revisar e Criar**
   - Validar as configurações e provisionar.  

### 🔹 Casos de Uso
- Aplicações web e mobile modernas.  
- Migração de bases on-premises para nuvem.  
- Cenários de **alta escalabilidade** sem gerenciar infraestrutura de servidor.  

---

## ✅ Conclusão

- **SLA** define o tempo máximo de indisponibilidade aceito.  
- **Zonas de Armazenamento** determinam como e onde os dados são replicados.  
- **Máquinas Virtuais** oferecem flexibilidade para workloads que exigem controle do SO.  
- **Azure SQL Database** entrega banco de dados como serviço, simplificando gestão, backups e escalabilidade.  

📚 Este conteúdo é essencial para quem busca certificações como **AZ-900**, **AZ-104** e **DP-900**, além de profissionais que desejam estruturar soluções resilientes e seguras em nuvem.

---

## 📖 Referências

- [Microsoft Azure - SLA Values](https://learn.microsoft.com/pt-br/azure/well-architected/reliability/metrics#sla-values)  
- [Documentação Oficial - Redundância do Armazenamento](https://learn.microsoft.com/pt-br/azure/storage/common/storage-redundancy)  
- [Criar uma Máquina Virtual no Azure](https://learn.microsoft.com/pt-br/azure/virtual-machines/windows/quick-create-portal)  
- [Criar um Banco de Dados SQL no Azure](https://learn.microsoft.com/pt-br/azure/azure-sql/database/single-database-create-quickstart)  
