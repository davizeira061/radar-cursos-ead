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
> **Atualizado em:** 08/12/2026 a24 01:03 | **Total de Oportunidades Encontradas:** 12

Lista automatizada semanalmente via **GitHub Actions** cruzando APIs oficiais, feeds de cupons 100% OFF e instituicoes publicas de ensino.

### 🌐 Infraestrutura, Redes & Segurança (8)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Configurar o Serviço de Aplicativo do Azure**<br><small>Configurar o Serviço de Aplicativo do Azure</small> | `Microsoft Learn (Oficial Gratuito)` | `44 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/configure-azure-app-services/?WT.mc_id=api_CatalogApi) |
| **Proteger seus computadores híbridos com múltiplas nuvens usando servidores habilitados para Azure Arc**<br><small>Saiba mais sobre os benefícios e como integrar servidores habilitados para Azure Arc ao Microsoft Defender para Nuvem, ao Microsoft Defender para Servidores e ao Microsoft Sentinel.</small> | `Microsoft Learn (Oficial Gratuito)` | `38 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/secure-azure-arc-enabled-servers/?WT.mc_id=api_CatalogApi) |
| **Introdução ao uso da Identidade Gerenciada para autenticar no Azure OpenAI no Microsoft Foundry Models com .NET**<br><small>Como implementar o controle de acesso baseado em funções e a autenticação de identidade gerenciada no Azure OpenAI nos Modelos do Microsoft Foundry com .NET.</small> | `Microsoft Learn (Oficial Gratuito)` | `13 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/intro-azure-openai-managed-identity-auth-dotnet/?WT.mc_id=api_CatalogApi) |
| **Instrumentar um aplicativo com OpenTelemetry**<br><small>Saiba como instrumentar aplicativos distribuídos com o OpenTelemetry no Azure para capturar rastreamentos distribuídos, diagnosticar problemas de latência e obter uma observabilidade profunda nos componentes da solução d...</small> | `Microsoft Learn (Oficial Gratuito)` | `79 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/instrument-app-opentelemetry/?WT.mc_id=api_CatalogApi) |
| **Ingerir dados no Catálogo do Unity**<br><small>Saiba como ingerir dados de diversas fontes em tabelas do Catálogo do Unity no Azure Databricks usando conectores gerenciados, notebooks, comandos SQL, streaming e pipelines declarativos.</small> | `Microsoft Learn (Oficial Gratuito)` | `101 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/ingest-data-into-unity-catalog/?WT.mc_id=api_CatalogApi) |
| **Operações de segurança e fluxos de trabalho de correção com GitHub Advanced Security**<br><small>Este módulo orienta você pelo gerenciamento operacional de alertas do GitHub Advanced Security. Você aprenderá a aplicar um ciclo de vida de alerta padronizado, priorizar vulnerabilidades usando informações de CVE, CWE e...</small> | `Microsoft Learn (Oficial Gratuito)` | `21 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/security-remediation/?WT.mc_id=api_CatalogApi) |
| **Introdução ao SAP no Microsoft Cloud**<br><small>Neste módulo, você aprenderá a integrar a SAP Business Technology Platform ao Azure Cloud, incluindo a configuração do provedor de identidade, a integração de dados e a implementação da Impressão Universal para impressão...</small> | `Microsoft Learn (Oficial Gratuito)` | `69 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/introduction-sap-microsoft-cloud/?WT.mc_id=api_CatalogApi) |
| **Usar GitHub Copilot para operações de nuvem**<br><small>Saiba como usar o GitHub Copilot para criar modelos de Infraestrutura como Código, aplicar técnicas de engenharia de prompt e gerar scripts para CLI do Azure e PowerShell para tarefas de operações de nuvem.</small> | `Microsoft Learn (Oficial Gratuito)` | `136 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/use-github-copilot-cloud-operations/?WT.mc_id=api_CatalogApi) |

### ⚙️ Desenvolvimento & DevOps (3)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Noções básicas sobre o pipeline do Windows PowerShell**<br><small>Este módulo explica sobre o pipeline do Windows PowerShell e algumas técnicas básicas para executar vários comandos nele.</small> | `Microsoft Learn (Oficial Gratuito)` | `30 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/understand-windows-powershell-pipeline/?WT.mc_id=api_CatalogApi) |
| **Gerenciar o SharePoint Online usando o Windows PowerShell**<br><small>Gerenciar o SharePoint Online usando o Windows PowerShell</small> | `Microsoft Learn (Oficial Gratuito)` | `46 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/manage-sharepoint-online-use-windows-powershell/?WT.mc_id=api_CatalogApi) |
| **Descrever como o Git gerencia o controle do código-fonte**<br><small>Descrever como o Git gerencia o controle do código-fonte</small> | `Microsoft Learn (Oficial Gratuito)` | `30 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/describe-how-git-manages-source-control/?WT.mc_id=api_CatalogApi) |

### 🐘 Desenvolvimento Backend com PHP (0)
_Nenhum novo curso detectado nesta categoria nesta rodada._

### 🏛️ Governança de TI & Estudos para Concursos (0)
_Nenhum novo curso detectado nesta categoria nesta rodada._

### 🚗 Mecânica & Diagnóstico Automotivo (1)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Introdução à IA**<br><small>Conheça as práticas recomendadas para interagir com ferramentas de IA, incluindo como solicitar a IA com eficiência, resumir artigos e criar imagens. Este módulo fornece termos básicos de IA e habilidades práticas para a...</small> | `Microsoft Learn (Oficial Gratuito)` | `50 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/get-started-with-ai/?WT.mc_id=api_CatalogApi) |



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









