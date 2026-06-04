# Guia: Criação de Instância de Bases de Dados Gerenciada do Azure SQL

Este serviço (Azure SQL Managed Instance) foi projetado para migrar bancos de dados de forma inteligente para a nuvem, centralizando-os em um único local seguro e escalável, aproveitando as robustas ferramentas já disponíveis na plataforma Azure SQL.

---

## Índice
1. [Assinatura do Serviço Azure](#1-assinatura-do-serviço-azure)
2. [Acessando o Portal do Azure](#2-acessando-o-portal-do-azure)
3. [Configurando a Instância](#3-configurando-a-instância)
   - [Configurações Básicas](#31-configurações-básicas)
   - [Computação e Armazenamento](#32-computação-e-armazenamento)
   - [Backup e Redundância](#33-backup-e-redundância)
   - [Configurações Adicionais](#34-configurações-adicionais)
4. [Considerações Finais](#4-considerações-finais)

---

## 1. Assinatura do Serviço Azure

Como é típico em serviços de nuvem, o Azure opera em um modelo de pagamento conforme o uso (*Pay-as-you-go*). O primeiro passo para obter acesso é criar uma conta Microsoft e escolher uma assinatura. 

As opções mais comuns incluem:

*   **Assinatura Pré-paga:** É o tipo de conta padrão. Fornece acesso a todos os recursos da plataforma, com cobrança baseada estritamente no uso dos recursos.
*   **Assinatura para Estudantes:** Uma conta gratuita que oferece até US$ 100 em créditos para gastar em serviços. O crédito é válido por 365 dias (requer verificação acadêmica).
*   **Assinatura de Avaliação (Free Trial):** Opção inicial com até US$ 200 em créditos por um período de 30 dias. Após esse prazo, pode ser convertida para uma assinatura pré-paga.

  <img width="1374" height="956" alt="Captura de Tela (111)" src="https://github.com/user-attachments/assets/4daffe71-f330-4dce-a562-b8e7530a018a" />
  <img width="1492" height="632" alt="Captura de Tela (112)" src="https://github.com/user-attachments/assets/86cf0cc0-8431-4ede-b680-2b4894afeeb2" />

---

## 2. Acessando o Portal do Azure

Após escolher a assinatura desejada, acesse o [Portal do Azure](https://portal.azure.com/).

1. Na barra de pesquisa ou no menu inicial, procure por **"Azure SQL"**.
2. Selecione a opção **Instâncias gerenciadas do SQL** (SQL Managed Instances).
3. Clique no botão **`+ Criar`** para iniciar o processo.

  <img width="1692" height="838" alt="Captura de Tela (127)" src="https://github.com/user-attachments/assets/451ad5ad-5a88-4a58-b115-7245298ec7bc" />
---

## 3. Configurando a Instância

Uma nova seção será aberta contendo diferentes guias para configurar a sua nova instância:

### 3.1. Configurações Básicas

Nesta aba, você definirá os pilares de organização e acesso do seu recurso:

*   **Assinatura:** Selecione qual assinatura (configurada no passo 1) será usada para faturamento deste serviço.
*   **Grupo de Recursos:** Contêineres lógicos que agrupam recursos relacionados (como rede, discos e a própria instância) para facilitar a administração, segurança e a cobrança. Você pode usar um existente ou criar um novo.
*   **Nome da Instância:** Nome exclusivo ou rótulo que identificará a sua instância.
*   **Região:** A localização geográfica dos data centers onde a instância será fisicamente hospedada (ex: *East US*).
*   **Pool de Instâncias:** *(Opcional)* Se outras instâncias já tiverem sido implementadas, é possível criar um pool onde os recursos são compartilhados dentro de uma mesma infraestrutura, otimizando custos e arquitetura.
*   **Autenticação:** Escolha o método de acesso, recomenda-se utilizar a **Autenticação do Microsoft Entra ID (antigo Azure AD)** em conjunto com a **Autenticação do SQL** (usuário e senha tradicionais).

  <img width="1386" height="916" alt="Captura de Tela (115)" src="https://github.com/user-attachments/assets/44ab2cae-f04e-4043-847e-f464a2bf9516" />


### 3.2. Computação e Armazenamento

Aqui você dimensiona os ajustes de potência e capacidade do seu banco de dados clicando em *Configurar Instância*.

*   **Camada de Serviço:** Escolha a arquitetura com a melhor compatibilidade para a sua carga de trabalho (ex: *Uso Geral* ou *Comercialmente Crítico*).
*   **Geração de Hardware:** Atualmente existem opções como *Série Standard*, *Série Premium* e *Série Premium Otimizada para Memória*. Cada uma possui limites técnicos e preços diferentes.
*   **Núcleos (vCores):** O número de núcleos de processamento dedicados à máquina virtual.
*   **Memória:** A quantidade de memória RAM disponível no servidor.
*   **Armazenamento:** Espaço em disco dedicado exclusivamente ao armazenamento de dados, logs e backups temporários.
*   **IOPS:** O limite de operações de Entrada/Saída por segundo (afeta diretamente a velocidade de leitura e gravação no banco).

<img width="1316" height="920" alt="Captura de Tela (116)" src="https://github.com/user-attachments/assets/e230ea35-273e-4f60-a06f-c1dc28600023" />
<img width="1322" height="922" alt="Captura de Tela (117)" src="https://github.com/user-attachments/assets/3d1e5ada-8f57-441e-af31-71504ed4371c" />
<img width="1326" height="918" alt="Captura de Tela (118)" src="https://github.com/user-attachments/assets/17d2e4d0-f096-42d1-ae47-f126fc4d861e" />


### 3.3. Backup e Redundância

Para garantir a Alta Disponibilidade e a recuperação de dados em caso de falhas, o Azure implementa vários níveis de redundância de armazenamento de backup:

| Tipo de Redundância | Descrição | Nível de Proteção |
| :--- | :--- | :--- |
| **Local (LRS)** | 3 cópias de dados sincronizadas em um único data center na região local. | Econômica, protege apenas contra falhas de hardware no rack/servidor. |
| **Zona (ZRS)** | Cópias de dados distribuídas em 3 Zonas de Disponibilidade diferentes dentro da mesma região. | Protege contra a falha de um data center inteiro (ex: incêndios, enchentes locais). |
| **Geográfica (GRS)** | 3 cópias locais + replicação assíncrona em uma região secundária distante (totalizando 6 cópias). | Protege contra interrupções em larga escala que afetem uma região inteira do país. |
| **Zona Geográfica (GZRS)** | A combinação máxima das opções ZRS e GRS. | Maior proteção possível contra desastres regionais e de infraestrutura complexa. |

<img width="1321" height="917" alt="image" src="https://github.com/user-attachments/assets/3e80985d-ed46-4608-8de9-d1064e09cc7d" />


### 3.4. Configurações Adicionais

Nas abas seguintes, você definirá regras avançadas do ambiente:

*   **Rede (Networking):** Configurações essenciais da sua Virtual Network (VNet), sub-redes, regras de proxy, direcionamento de tráfego seguro (TLS), e endpoints privados ou públicos.
*   **Fuso Horário:** Horário base do sistema do servidor. Por padrão da indústria, recomenda-se manter em **UTC**.
*   **Replicação Geográfica:** Configuração de banco de dados secundário em outra região para failover ativo (uma camada extra de estabilidade após os backups).
*   **Janela de Manutenção:** Escolha um cronograma (ex: fins de semana ou madrugadas) dedicado para que a Microsoft aplique atualizações automáticas de sistema sem impactar seus usuários no horário comercial.

<img width="1396" height="922" alt="Captura de Tela (126)" src="https://github.com/user-attachments/assets/461c6b3a-a7ff-40ae-948f-53d8f3c12c15" />


---

## 4. Considerações Finais

Após revisar todas as configurações, clique em **`Revisar + Criar`** e confirme a implantação. A criação da instância pode levar alguns minutos. 

A partir do momento em que o *Deploy* for concluído, a instância estará pronta para receber a migração de seus bancos de dados locais ou ser integrada a outros serviços nativos do Microsoft Azure.

### Boas Práticas e Documentação Oficial

Este guia cobre o fluxo principal de criação. No entanto, para ambientes de produção, é fortemente recomendado aprofundar-se nos seguintes temas para evitar falhas de segurança e custos excessivos:

*   [Documentação Oficial: Azure SQL Managed Instance](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview)
*   [Arquitetura de Conectividade e Redes Seguras](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/connectivity-architecture-overview)
*   [Otimização de Custos no Azure](https://learn.microsoft.com/pt-br/azure/cost-management-billing/costs/cost-mgt-best-practices)
