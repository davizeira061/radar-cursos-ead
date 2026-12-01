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
> **Atualizado em:** 01/12/2026 a40 00:47 | **Total de Oportunidades Encontradas:** 12

Lista automatizada semanalmente via **GitHub Actions** cruzando APIs oficiais, feeds de cupons 100% OFF e instituicoes publicas de ensino.

### 🌐 Infraestrutura, Redes & Segurança (11)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Criar uma arquitetura Azure Local, um modelo de implantação e um plano de suporte**<br><small>Crie uma arquitetura Azure Local selecionando um modelo de implantação com suporte, mapeando dependências, calculando a capacidade de estado de falha e definindo a responsabilidade pelo suporte.</small> | `Microsoft Learn (Oficial Gratuito)` | `120 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/azure-local-architecture-deployment-support/?WT.mc_id=api_CatalogApi) |
| **Acelere sua jornada de migração, modernização e inovação de armazenamento para Azure**<br><small>Planeje sua migração de armazenamento para Azure avaliando seu ambiente, selecionando ferramentas e validando a integridade dos dados.</small> | `Microsoft Learn (Oficial Gratuito)` | `63 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/azure-storage-migration/?WT.mc_id=api_CatalogApi) |
| **Implementar o Monitoramento do Azure para cargas de trabalho do SAP em VMs do Azure**<br><small>Explore a configuração do Monitoramento do Azure para cargas de trabalho SAP em Máquinas Virtuais do Azure.</small> | `Microsoft Learn (Oficial Gratuito)` | `23 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/implement-azure-monitoring-sap-workloads-azure-virtual-machines/?WT.mc_id=api_CatalogApi) |
| **Introdução ao Banco de Dados do Azure para MySQL**<br><small>Descreva como o Banco de Dados do Azure para MySQL dá suporte a cargas de trabalho críticas com desempenho previsível e escalabilidade dinâmica. Determine se você deve implementar o Banco de Dados do Azure para MySQL a f...</small> | `Microsoft Learn (Oficial Gratuito)` | `33 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/intro-to-azure-database-for-mysql/?WT.mc_id=api_CatalogApi) |
| **Configurar e gerenciar soluções de automação e monitoramento de segurança**<br><small>Saiba como configurar o Azure Monitor e o Microsoft Sentinel para o monitoramento automático de segurança e resposta nas configurações de nuvem.</small> | `Microsoft Learn (Oficial Gratuito)` | `72 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/security-monitoring-automation-solutions/?WT.mc_id=api_CatalogApi) |
| **Criar aplicativos RAG com Azure Cosmos DB para NoSQL**<br><small>Trabalhe com o loop de geração aumentada por recuperação no Azure Cosmos DB for NoSQL: prepare o conteúdo para recuperação, baseie e cite uma resposta gerada, defenda o limite entre evidência e instrução e orquestre o pi...</small> | `Microsoft Learn (Oficial Gratuito)` | `100 min - advanced` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/build-retrieval-augmented-generation-applications-azure-cosmos-db-nosql/?WT.mc_id=api_CatalogApi) |
| **Introdução ao Gateway de VPN do Azure**<br><small>Saiba o que o Gateway de VPN do Azure faz, como ele funciona e quando você deve optar por usar o Gateway de VPN do Azure como uma solução para atender às necessidades da sua organização.</small> | `Microsoft Learn (Oficial Gratuito)` | `18 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/intro-to-azure-vpn-gateway/?WT.mc_id=api_CatalogApi) |
| **Integrar os Serviços de Nuvem do Azure ao projeto do Unity no HoloLens 2**<br><small>Adicione serviços de nuvem do Azure, como o Armazenamento do Azure e a Visão Personalizada do Azure para seu aplicativo de realidade misturada.</small> | `Microsoft Learn (Oficial Gratuito)` | `27 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/azure-cloud-services-tutorials/?WT.mc_id=api_CatalogApi) |
| **Orquestrar a movimentação e a transformação de dados no Azure Data Factory**<br><small>Orquestrar a movimentação e a transformação de dados no Azure Data Factory</small> | `Microsoft Learn (Oficial Gratuito)` | `38 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/orchestrate-data-movement-transformation-azure-data-factory/?WT.mc_id=api_CatalogApi) |
| **Comprar o plano de economia do Azure para computação**<br><small>Comprar o plano de economia do Azure para computação ajuda os clientes a minimizar os próprios custos operacionais.</small> | `Microsoft Learn (Oficial Gratuito)` | `27 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/azure-savings-plan-for-compute/?WT.mc_id=api_CatalogApi) |
| **Explorar licenciamento, preço e suporte para SAP em máquinas virtuais do Azure**<br><small>Este módulo explora os custos e requisitos de licenciamento do Azure e do SAP e percorre o processo de solicitação de suporte para máquinas virtuais do Azure. Prepare-se para o Exame AZ-120 Planning and Administering Mic...</small> | `Microsoft Learn (Oficial Gratuito)` | `12 min - advanced` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/explore-licensing-pricing-support/?WT.mc_id=api_CatalogApi) |

### ⚙️ Desenvolvimento & DevOps (0)
_Nenhum novo curso detectado nesta categoria nesta rodada._

### 🐘 Desenvolvimento Backend com PHP (1)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Combinar resultados de consulta com operadores de conjunto**<br><small>Combine os resultados da consulta com operadores de conjunto usando Transact-SQL.</small> | `Microsoft Learn (Oficial Gratuito)` | `48 min - advanced` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/combine-query-results-set-operators/?WT.mc_id=api_CatalogApi) |

### 🏛️ Governança de TI & Estudos para Concursos (0)
_Nenhum novo curso detectado nesta categoria nesta rodada._

### 🚗 Mecânica & Diagnóstico Automotivo (0)
_Nenhum novo curso detectado nesta categoria nesta rodada._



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








