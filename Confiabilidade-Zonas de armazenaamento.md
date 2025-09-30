# 🔐 Confiabilidade e Redundância no Azure

Este repositório documenta de forma clara e detalhada dois conceitos fundamentais em **Cloud Computing** com foco no **Microsoft Azure**:

1. 📊 **Métricas de Confiabilidade (SLA)**
2. 🗄️ **Zonas de Armazenamento e Redundância**

---

## 📊 Métricas de Confiabilidade (SLA)

O **SLA (Service Level Agreement)** representa o compromisso do provedor de nuvem com a **disponibilidade mínima garantida** de um serviço.  
Na prática, ele define o tempo máximo de indisponibilidade permitido dentro de um período (semana, mês ou ano).

| SLA (%)   | Inatividade por semana | Inatividade por mês | Inatividade por ano |
|-----------|------------------------|---------------------|---------------------|
| **99%**      | 1,68 hora             | 7,2 horas           | 3,65 dias           |
| **99,9%**    | 10,1 minutos          | 43,2 minutos        | 8,76 horas          |
| **99,95%**   | 5 minutos             | 21,6 minutos        | 4,38 horas          |
| **99,99%**   | 1,01 minuto           | 4,32 minutos        | 52,56 minutos       |
| **99,999%**  | 6 segundos            | 25,9 segundos       | 5,26 minutos        |

➡️ **Quanto mais "noves", menor o tempo máximo de indisponibilidade**.  
Exemplo prático:
- Um blog pode sobreviver com **99%**.  
- Um sistema bancário precisa de **99,99% ou mais**.  

---

## 🗄️ Zonas de Armazenamento e Redundância no Azure

Ao criar uma **conta de armazenamento no Azure**, é necessário definir o **nível de redundância**.  
Essa escolha impacta diretamente em **custo, resiliência e disponibilidade**.

### 🔹 Tipos de Redundância

#### 1. **LRS (Locally Redundant Storage)**
- Mantém **3 cópias dentro de um único datacenter**.  
- Proteção básica contra falhas de hardware.  
- Mais econômico, mas **não protege contra falha regional**.  
- **Cenário recomendado:** sistemas não críticos.

#### 2. **ZRS (Zone-Redundant Storage)**
- Cópias distribuídas em **múltiplas zonas de disponibilidade** dentro da mesma região.  
- Resiste a falhas em **um datacenter inteiro**.  
- **Cenário recomendado:** aplicações que exigem **alta disponibilidade**.

#### 3. **GRS (Geo-Redundant Storage)**
- Replicação assíncrona para uma **região secundária** distante.  
- Protege contra falhas **regionais inteiras**.  
- **Cenário recomendado:** **backup e recuperação de desastres**.

#### 4. **GZRS (Geo-Zone-Redundant Storage)**
- Combina **ZRS + GRS**.  
- Replicação em múltiplas zonas da região primária **e** em uma região secundária.  
- Oferece o **nível máximo de durabilidade**.  
- **Cenário recomendado:** **dados críticos de missão** (bancos digitais, sistemas de saúde, e-commerce global).

#### 5. **RA-GRS / RA-GZRS**
- Versões que permitem **acesso de leitura na região secundária**.  
- Ideal para manter dados acessíveis **mesmo durante falhas regionais**.

---

## 📌 SLA x Redundância

| Redundância | Proteção contra falhas | Alcance | Nível de SLA típico |
|-------------|------------------------|---------|---------------------|
| **LRS**     | Disco / Servidor       | Local   | 99%                 |
| **ZRS**     | Datacenter             | Regional| 99,9%+              |
| **GRS**     | Região                 | Geo     | 99,9%+              |
| **GZRS**    | Zona + Região          | Geo     | 99,99%+             |

---

## ✅ Conclusão

- **SLA** define **quanto tempo um serviço pode ficar fora do ar**.  
- **Redundância** define **onde e como os dados são replicados** para suportar falhas.  
- A escolha correta depende do **nível de criticidade do sistema** e do **orçamento disponível**.

📚 Esse conhecimento é essencial para certificações como **AZ-900** e **AZ-104**, além de boas práticas no **design de soluções em nuvem**.

---

## 📖 Referências

- [Microsoft Azure - SLA Values](https://learn.microsoft.com/pt-br/azure/well-architected/reliability/metrics#sla-values)  
- [Documentação Oficial - Redundância do Armazenamento](https://learn.microsoft.com/pt-br/azure/storage/common/storage-redundancy)  
