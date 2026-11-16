# 🛰️ Radar Semanal de Cursos Gratuitos EAD

[![Radar Semanal de Cursos Gratuitos EAD](https://github.com/davizeira/radar-cursos-ead/actions/workflows/radar-cursos.yml/badge.svg)](https://github.com/davizeira/radar-cursos-ead/actions/workflows/radar-cursos.yml)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1%20%7C%207+-5391FE?logo=powershell&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-Automated-2088FF?logo=github-actions&logoColor=white)
![Licença](https://img.shields.io/badge/Licen%C3%A7a-MIT-green)

Robô inteligente de automação que executa **1 vez por semana** (toda segunda-feira às 09:00 BRT) via **GitHub Actions**, combinando **PowerShell** e **Python** para garimpar cursos gratuitos online (EAD), certificações oficiais e cupons 100% OFF nos principais pilares de interesse técnico e profissional.

---

## 🎯 Pilares Monitorados

O robô filtra os cursos ativamente com base nas palavras-chave configuradas em [`config/keywords.json`](./config/keywords.json):

| Ícone | Pilar de Conhecimento | Tópicos Centrais |
| :---: | :--- | :--- |
| 🌐 | **Infraestrutura, Redes & Segurança** | Redes de Computadores, Cisco, Active Directory, Windows Server, Linux, Cibersegurança, Firewalls, DNS, Cloud (Azure/AWS), Virtualização. |
| ⚙️ | **Desenvolvimento & DevOps** | Python, PowerShell, Git, GitHub Actions, Docker, CI/CD, Automação, Shell Scripting, Containers. |
| 🐘 | **Desenvolvimento Backend com PHP** | PHP moderno (8.x+), Laravel, PSRs, APIs RESTful, Bancos Relacionais (MySQL, PostgreSQL), Clean Code, MVC. |
| 🏛️ | **Governança de TI & Concursos** | COBIT, ITIL, LGPD, Gestão de TI, Engenharia de Software, Questões e Metodologias Ágeis (Cebraspe/FGV/FCC). |
| 🚗 | **Mecânica & Diagnóstico Automotivo** | Injeção Eletrônica, Diagnóstico com Scanners (OBD2/VCDS/KKL), Leitura de Sensores e Parâmetros de ECU, Eletroeletrônica Veicular. |

---

## 📡 Fontes de Dados Integradas

1. **Microsoft Learn Catalog API**: Módulos e trilhas oficiais em português com sandboxes práticas, crachás e preparação para certificações (Azure, PowerShell, Redes, AD, Python).
2. **Discudemy (Udemy 100% OFF)**: Garimpagem contínua de cupons de gratuidade integral para cursos da Udemy em TI, programação e eletrônica.
3. **Escola Virtual de Governo (EV.G / ENAP)**: Cursos oficiais com emissão gratuita de certificado Gov.br (Governança de TI, LGPD, Segurança da Informação, Gestão Pública).
4. **Cisco Skills For All & NetAcad**: Formações fundamentadas em Redes, Cibersegurança e Programação com certificação Cisco.
5. **IFRS MOOC (Instituto Federal)**: Cursos abertos com certificado MEC cobrindo Informática, Redes e Mecânica/Eletricidade Básica Automotiva.

---

## ⚙️ Como a Automação Funciona

```mermaid
flowchart TD
    Cron["⏰ Cron Semanal (Segunda-feira 09:00 BRT)<br/>ou Disparo Manual (workflow_dispatch)"] --> Runner["🐧 GitHub Actions Runner (Ubuntu / pwsh)"]
    Runner --> SetupPy["🐍 Configura Python 3.11 & Dependências"]
    SetupPy --> PWSH["📜 Orquestrador Invoke-CourseRadar.ps1"]
    PWSH --> PyFetch["🔍 fetch_courses.py (APIs, Feeds & Scraping)"]
    PyFetch --> Filter["🎯 Filtro por Palavras-Chave & Deduplicação (history.json)"]
    Filter --> OutMD["📝 Gera latest_courses.md & JSON"]
    OutMD --> Summary["📊 Alimenta GitHub Step Summary (Visualização no Actions)"]
    OutMD --> Archive["📁 Arquiva em reports/AAAA-MM-DD-cursos-gratuitos.md"]
    Archive --> ReadmeUpdate["🔄 Atualiza seção dinâmica no README.md"]
    ReadmeUpdate --> GitCommit["🚀 Git Commit & Push Automático [skip ci]"]
```

---

## 🚀 Como Publicar este Repositório no GitHub

Para subir este projeto para a sua conta do GitHub:

1. **Crie o repositório no seu GitHub**:
   - Acesse [github.com/new](https://github.com/new)
   - Nome do repositório: `radar-cursos-ead`
   - Visibilidade: **Público** (para ter GitHub Actions gratuito ilimitado) ou **Privado**
   - **Não** inicialize com README, .gitignore ou licença (já configuramos tudo aqui!).

2. **Execute o assistente rápido em PowerShell** dentro desta pasta:
   ```powershell
   ./setup-github-repo.ps1
   ```
   *Ou faça manualmente via terminal:*
   ```powershell
   git init -b main
   git add .
   git commit -m "feat: setup inicial do radar de cursos ead com powershell e python"
   git remote add origin https://github.com/SEU_USUARIO/radar-cursos-ead.git
   git push -u origin main
   ```

3. **Habilitar permissões de escrita para o GitHub Actions Bot**:
   - No seu repositório no GitHub, vá em **Settings** > **Actions** > **General**.
   - Na seção **Workflow permissions**, selecione: **Read and write permissions**.
   - Marque a caixa **Allow GitHub Actions to create and approve pull requests**.
   - Clique em **Save**.

---

## 📋 Cursos em Destaque (Última Rodada)

<!-- COURSES_START -->

## Radar Semanal de Cursos Gratuitos EAD
> **Atualizado em:** 16/11/2026 a23 21:29 | **Total de Oportunidades Encontradas:** 12

Lista automatizada semanalmente via **GitHub Actions** cruzando APIs oficiais, feeds de cupons 100% OFF e instituicoes publicas de ensino.

### 🌐 Infraestrutura, Redes & Segurança (9)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Introdução ao Microsoft Sentinel**<br><small>Familiarize-se com o Microsoft Sentinel, um serviço de SIEM (gerenciamento de evento e informações de segurança) nativo de nuvem.</small> | `Microsoft Learn (Oficial Gratuito)` | `29 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/intro-to-azure-sentinel/?WT.mc_id=api_CatalogApi) |
| **Implantar e usar o Registro de Contêiner do Azure**<br><small>Saiba como criar um serviço de registro privado para criar, armazenar e gerenciar imagens de contêiner e artefatos relacionados.</small> | `Microsoft Learn (Oficial Gratuito)` | `39 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/deploy-use-azure-container-registry/?WT.mc_id=api_CatalogApi) |
| **Sites, topologia e replicação do Active Directory**<br><small>Projete a topologia de sites do Active Directory e analise os metadados de replicação do Active Directory, incluindo o controle de prioridade de replicação do Windows Server 2025.</small> | `Microsoft Learn (Oficial Gratuito)` | `190 min - advanced` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/active-directory-site-replication/?WT.mc_id=api_CatalogApi) |
| **Medir o desempenho no Azure Cosmos DB for NoSQL**<br><small>Aprendemos a usar o Azure Monitor para criar e analisar dados de monitoramento para o Azure Cosmos DB.</small> | `Microsoft Learn (Oficial Gratuito)` | `42 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/measure-performance-azure-cosmos-db-sql-api/?WT.mc_id=api_CatalogApi) |
| **Implementar a Eliminação de Duplicação de Dados do Windows Server**<br><small>Saiba como implementar a Eliminação de Duplicação de Dados em Windows Server para reduzir o consumo de armazenamento para compartilhamentos de arquivos, implantações de VDI, distribuição de software e volumes de backup.</small> | `Microsoft Learn (Oficial Gratuito)` | `45 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/implement-windows-server-data-deduplication/?WT.mc_id=api_CatalogApi) |
| **Implementar controles de segurança para Serviço de Kubernetes do Azure**<br><small>Implementar controles de segurança para Serviço de Kubernetes do Azure. Configure a integração com o Microsoft Entra e o RBAC do Kubernetes para autenticação e autorização do servidor da API, e imponha políticas de rede ...</small> | `Microsoft Learn (Oficial Gratuito)` | `31 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/implement-security-controls-kubernetes/?WT.mc_id=api_CatalogApi) |
| **Microsoft Azure Well-Architected Framework – Otimização de custos**<br><small>Aplique as diretrizes de otimização de custos em sua arquitetura para sustentar e melhorar o retorno sobre o investimento (ROI).</small> | `Microsoft Learn (Oficial Gratuito)` | `64 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/azure-well-architected-cost-optimization/?WT.mc_id=api_CatalogApi) |
| **Resumir dados com as Ferramentas Foundry e o Banco de Dados do Azure para PostgreSQL**<br><small>Saiba como resumir dados com as Ferramentas Foundry (Foundry Tools) e o Banco de Dados do Azure para PostgreSQL.</small> | `Microsoft Learn (Oficial Gratuito)` | `21 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/summarize-data-azure-ai-services-azure-database-postgresql/?WT.mc_id=api_CatalogApi) |
| **Gerenciar certificados e monitorar Azure Key Vault**<br><small>Gerencie o ciclo de vida de certificados no Azure Key Vault por meio de emissão integrada pela AC e renovação automática, e habilite o registro de logs de diagnóstico para criar uma trilha de auditoria pronta para invest...</small> | `Microsoft Learn (Oficial Gratuito)` | `20 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/manage-certificates-monitor-key-vault/?WT.mc_id=api_CatalogApi) |

### ⚙️ Desenvolvimento & DevOps (1)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Criar e gerenciar trabalhos agendados usando o Windows PowerShell**<br><small>Criar e gerenciar trabalhos agendados usando o Windows PowerShell</small> | `Microsoft Learn (Oficial Gratuito)` | `48 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/create-manage-scheduled-jobs-use-windows-powershell/?WT.mc_id=api_CatalogApi) |

### 🐘 Desenvolvimento Backend com PHP (0)
_Nenhum novo curso detectado nesta categoria nesta rodada._

### 🏛️ Governança de TI & Estudos para Concursos (0)
_Nenhum novo curso detectado nesta categoria nesta rodada._

### 🚗 Mecânica & Diagnóstico Automotivo (2)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Armazenar e recuperar arquivos JSON**<br><small>Saiba como serializar e desserializar cadeias de caracteres JSON (JavaScript Object Notation) usando a classe JsonSerializer, a classe JsonSerializerOptions e objetos de transferência de dados.</small> | `Microsoft Learn (Oficial Gratuito)` | `72 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/store-retrieve-json-files/?WT.mc_id=api_CatalogApi) |
| **Obter visibilidade das cargas de trabalho de IA com o Gerenciador de Tarefas do Windows**<br><small>Neste módulo, você explorará como Windows Gerenciador de Tarefas fornece visibilidade das cargas de trabalho de IA em execução em dispositivos com suporte. Você aprenderá a monitorar a utilização do mecanismo neural de N...</small> | `Microsoft Learn (Oficial Gratuito)` | `32 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/ai-workload-visibility/?WT.mc_id=api_CatalogApi) |



<!-- COURSES_END -->

---

## 🛠️ Personalização

Para adicionar ou remover termos de busca, edite o arquivo [`config/keywords.json`](./config/keywords.json):

```json
{
  "categories": {
    "infra_redes_seguranca": {
      "name": "Infraestrutura, Redes & Segurança",
      "icon": "🌐",
      "keywords": ["rede", "cisco", "active directory", "linux", "firewall", "azure"]
    }
  }
}
```

---

## 📜 Licença

Distribuído sob a licença [MIT](./LICENSE).






