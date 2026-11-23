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
> **Atualizado em:** 23/11/2026 a19 23:11 | **Total de Oportunidades Encontradas:** 12

Lista automatizada semanalmente via **GitHub Actions** cruzando APIs oficiais, feeds de cupons 100% OFF e instituicoes publicas de ensino.

### 🌐 Infraestrutura, Redes & Segurança (7)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Implementar processos de ciclo de vida de desenvolvimento no Azure Databricks**<br><small>Saiba como implementar processos de ciclo de vida de desenvolvimento em Azure Databricks, incluindo controle de versão do Git, estratégias de ramificação, abordagens de teste e implantação declarativa do Pacote de Automa...</small> | `Microsoft Learn (Oficial Gratuito)` | `87 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/implement-development-lifecycle-processes-in-azure-databricks/?WT.mc_id=api_CatalogApi) |
| **Ajustar o sensor do Microsoft Defender para IoT OT**<br><small>Saiba como preparar sua implantação do Microsoft Defender para IoT para monitorar sua rede OT.</small> | `Microsoft Learn (Oficial Gratuito)` | `54 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/defender-iot-fine-tune-deployment/?WT.mc_id=api_CatalogApi) |
| **Criar back-ends de IA sem servidor com o Azure Functions**<br><small>Saiba como usar o Azure Functions como computação leve sem servidor para cargas de trabalho de IA, incluindo pontos de extremidade de inferência, processadores de eventos e integração com os serviços do Azure.</small> | `Microsoft Learn (Oficial Gratuito)` | `98 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/build-backends-azure-functions/?WT.mc_id=api_CatalogApi) |
| **Criar um aplicativo Web de chamadas de voz com os Serviços de Comunicação do Azure**<br><small>Neste módulo, você cria um aplicativo Web básico que pode ser usado para chamadas de voz com os Serviços de Comunicação do Azure.</small> | `Microsoft Learn (Oficial Gratuito)` | `16 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/communication-services-voice-calling-web-app/?WT.mc_id=api_CatalogApi) |
| **Criar um aplicativo cliente do Azure Content Understanding**<br><small>Use a API de Compreensão de Conteúdo do Azure para análise de conteúdo multimodal e extração de informações.</small> | `Microsoft Learn (Oficial Gratuito)` | `60 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/analyze-content-ai-api/?WT.mc_id=api_CatalogApi) |
| **Introdução à autenticação de identidade gerenciada do Azure OpenAI com JavaScript**<br><small>Saiba mais sobre a autenticação de identidade gerenciada do Azure OpenAI com JavaScript.</small> | `Microsoft Learn (Oficial Gratuito)` | `29 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/intro-azure-openai-managed-identity-auth-javascript/?WT.mc_id=api_CatalogApi) |
| **Entender o banco de dados Active Directory Domain Services e o SYSVOL**<br><small>Entenda como Active Directory controladores de domínio armazenam e replicam dados de diretório e SYSVOL.</small> | `Microsoft Learn (Oficial Gratuito)` | `69 min - advanced` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/understand-active-directory-database/?WT.mc_id=api_CatalogApi) |

### ⚙️ Desenvolvimento & DevOps (2)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Organizar dados com coleções**<br><small>Saiba como organizar dados relacionados em Python usando listas e dicionários e escolher a estrutura certa para o trabalho.</small> | `Microsoft Learn (Oficial Gratuito)` | `51 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/organize-data-with-collections-python/?WT.mc_id=api_CatalogApi) |
| **IA responsável com GitHub Copilot**<br><small>Esse módulo explora o uso responsável da IA ​​no contexto do GitHub Copilot, uma ferramenta de IA generativa para desenvolvedores. Ele fornecerá a você o conhecimento e as habilidades para aproveitar o Copilot de forma e...</small> | `Microsoft Learn (Oficial Gratuito)` | `15 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/responsible-ai-with-github-copilot/?WT.mc_id=api_CatalogApi) |

### 🐘 Desenvolvimento Backend com PHP (0)
_Nenhum novo curso detectado nesta categoria nesta rodada._

### 🏛️ Governança de TI & Estudos para Concursos (2)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Os princípios da Engenharia de Software Sustentável**<br><small>A Engenharia de Software Sustentável é uma disciplina emergente na interseção de ciência do clima, software, hardware, mercados de eletricidade e design de data center. Os princípios da Engenharia de Software Sustentável...</small> | `Microsoft Learn (Oficial Gratuito)` | `25 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/sustainable-software-engineering-overview/?WT.mc_id=api_CatalogApi) |
| **Planejar, implementar e gerenciar a revisão de acesso**<br><small>Depois que a identidade é implantada, a governança apropriada que usa revisões de acesso é necessária para uma solução segura. Explore como planejar e implementar as revisões de acesso.</small> | `Microsoft Learn (Oficial Gratuito)` | `50 min - advanced` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/plan-implement-manage-access-review/?WT.mc_id=api_CatalogApi) |

### 🚗 Mecânica & Diagnóstico Automotivo (1)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Descobrir insights mais rápidos com pesquisa de Windows aprimorada**<br><small>Neste módulo, você aprenderá como o Improved Windows Search usa a IA para interpretar a intenção do usuário e fornecer resultados mais relevantes por meio de consultas de linguagem natural. Você também explora como recur...</small> | `Microsoft Learn (Oficial Gratuito)` | `20 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/improved-windows-search/?WT.mc_id=api_CatalogApi) |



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







