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
> **Atualizado em:** 09/11/2026 a41 21:49 | **Total de Oportunidades Encontradas:** 12

Lista automatizada semanalmente via **GitHub Actions** cruzando APIs oficiais, feeds de cupons 100% OFF e instituicoes publicas de ensino.

### 🌐 Infraestrutura, Redes & Segurança (9)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Monitoramento e governança de segurança**<br><small>Saiba mais sobre monitoramento e governança de segurança com o Microsoft Defender para Nuvem, a Política do Azure, bloqueios de recursos, o Microsoft Defender para Identidade e a integração de Segurança Avançada do GitHu...</small> | `Microsoft Learn (Oficial Gratuito)` | `120 min - advanced` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/security-monitoring-and-governance/?WT.mc_id=api_CatalogApi) |
| **Autenticação e autorização seguras do OpenAI do Azure**<br><small>Saiba mais sobre as considerações de segurança das diferentes formas de autenticação no OpenAI do Azure e como atribuir permissões de controle de acesso baseadas em função a identidades gerenciadas</small> | `Microsoft Learn (Oficial Gratuito)` | `23 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/secure-azure-openai-authentication-authorization/?WT.mc_id=api_CatalogApi) |
| **Validar e testar continuamente cargas de trabalho críticas**<br><small>Saiba como automatizar o Teste de Carga do Azure e o Azure Chaos Studio simultaneamente como parte de seus pipelines de CI/CD.</small> | `Microsoft Learn (Oficial Gratuito)` | `38 min - advanced` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/continuous-validate-test-mission-critical-workloads/?WT.mc_id=api_CatalogApi) |
| **Criar recursos do Azure usando modelos do Azure Resource Manager**<br><small>Saiba como criar e implantar recursos do Azure usando modelos do ARM e Bicep, incluindo componentes de modelo, dependências, modularização e gerenciamento de segredos para infraestrutura como código.</small> | `Microsoft Learn (Oficial Gratuito)` | `29 min - advanced` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/create-azure-resources-using-azure-resource-manager-templates/?WT.mc_id=api_CatalogApi) |
| **Descrever os principais recursos do Microsoft Security Copilot**<br><small>Descreva os principais recursos do Microsoft Security Copilot.</small> | `Microsoft Learn (Oficial Gratuito)` | `60 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/security-copilot-describe-core-features/?WT.mc_id=api_CatalogApi) |
| **Extrair insights usando a Linguagem do Azure e o Banco de Dados do Azure para PostgreSQL**<br><small>Saiba como extrair insights usando a Linguagem do Azure e o Banco de Dados do Azure para PostgreSQL.</small> | `Microsoft Learn (Oficial Gratuito)` | `22 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/extract-insights-using-azure-ai-language-azure-database-postgresq/?WT.mc_id=api_CatalogApi) |
| **Auditar a segurança de Máquinas Virtuais de IaaS do Windows Server**<br><small>Saiba mais sobre o Microsoft Defender para Nuvem e como integrar computadores com Windows Server ao Serviço do Microsoft Defender para Nuvem. Além disso, aprenda sobre o Microsoft Sentinel, o gerenciamento de eventos e i...</small> | `Microsoft Learn (Oficial Gratuito)` | `45 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/audit-security-of-windows-server-iaas-virtual-machines/?WT.mc_id=api_CatalogApi) |
| **Criar uma solução de computação do Azure**<br><small>Os Arquitetos do Azure projetam e recomendam soluções de computação do Azure.</small> | `Microsoft Learn (Oficial Gratuito)` | `61 min - advanced` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/design-compute-solution/?WT.mc_id=api_CatalogApi) |
| **Impor a segurança do modelo do Power BI**<br><small>Restrinja o acesso aos dados do modelo do Power BI por meio da implementação de segurança em nível de linha (RLS) e segurança em nível de objeto (OLS) para proteger informações sensíveis.</small> | `Microsoft Learn (Oficial Gratuito)` | `81 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/enforce-power-bi-model-security/?WT.mc_id=api_CatalogApi) |

### ⚙️ Desenvolvimento & DevOps (1)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Gerenciar o Exchange Online usando o Windows PowerShell**<br><small>Este módulo aborda o gerenciamento de caixas de correio, recursos e funções de administrador no Exchange Online com o PowerShell.</small> | `Microsoft Learn (Oficial Gratuito)` | `43 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/manage-exchange-online-use-windows-powershell/?WT.mc_id=api_CatalogApi) |

### 🐘 Desenvolvimento Backend com PHP (1)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Transformar dados usando o T-SQL no Microsoft Fabric**<br><small>Use o T-SQL em Microsoft Fabric warehouses para transformar e consultar dados, criar exibições reutilizáveis e procedimentos armazenados e criar tabelas dimensionais.</small> | `Microsoft Learn (Oficial Gratuito)` | `84 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/fabric-transform-data-tsql/?WT.mc_id=api_CatalogApi) |

### 🏛️ Governança de TI & Estudos para Concursos (0)
_Nenhum novo curso detectado nesta categoria nesta rodada._

### 🚗 Mecânica & Diagnóstico Automotivo (1)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Trabalhe de forma mais inteligente com Copilot prompts para profissionais de recursos humanos**<br><small>Descubra como as experiências de Microsoft 365 Copilot e Copilot+ PC podem ajudar os profissionais de recursos humanos a planejar seu dia, dar suporte a funcionários e gerentes, colaborar com mais eficiência e se manter ...</small> | `Microsoft Learn (Oficial Gratuito)` | `23 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/work-smarter-copilot-hr/?WT.mc_id=api_CatalogApi) |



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





