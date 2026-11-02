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
> **Atualizado em:** 02/11/2026 a54 21:14 | **Total de Oportunidades Encontradas:** 12

Lista automatizada semanalmente via **GitHub Actions** cruzando APIs oficiais, feeds de cupons 100% OFF e instituicoes publicas de ensino.

### 🌐 Infraestrutura, Redes & Segurança (10)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Obter dicas e truques para ensinar o exame IA-900 Fundamentos da IA do Microsoft Azure**<br><small>Obter dicas e truques para ensinar o exame IA-900 Fundamentos da IA do Microsoft Azure</small> | `Microsoft Learn (Oficial Gratuito)` | `54 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/get-tips-tricks-teach-ai-900-microsoft-azure-ai-fundamentals/?WT.mc_id=api_CatalogApi) |
| **Ajustar consultas no Banco de Dados do Azure para PostgreSQL**<br><small>Os bancos de dados relacionais armazenam muitos tipos diferentes de dados para muitos tipos diferentes de aplicativos. Alguns bancos de dados têm milhares de usuários e outros têm apenas um usuário. Algumas tabelas têm d...</small> | `Microsoft Learn (Oficial Gratuito)` | `31 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/tune-queries-azure-database-for-postgresql/?WT.mc_id=api_CatalogApi) |
| **Gerenciar tarefas de PaaS do Azure usando automação**<br><small>Gerenciar tarefas de PaaS do Azure usando automação</small> | `Microsoft Learn (Oficial Gratuito)` | `68 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/manage-azure-paas-resources-using-automated-methods/?WT.mc_id=api_CatalogApi) |
| **Introdução ao Azure Local**<br><small>Neste módulo, você aprenderá como o Azure Local ajuda você a executar máquinas virtuais locais usando a infraestrutura hiperconvergente. Você também descobrirá como usar os serviços do Azure para gerenciamento centraliza...</small> | `Microsoft Learn (Oficial Gratuito)` | `15 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/azure-local/?WT.mc_id=api_CatalogApi) |
| **Gerenciar o Microsoft Defender no cliente Windows**<br><small>Este módulo explica os recursos de segurança internos dos clientes Windows e como implementá-los usando políticas.</small> | `Microsoft Learn (Oficial Gratuito)` | `42 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/manage-defender-windows-client/?WT.mc_id=api_CatalogApi) |
| **Descrever conceitos de segurança e conformidade**<br><small>Descreva os conceitos de segurança e conformidade.</small> | `Microsoft Learn (Oficial Gratuito)` | `48 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/describe-security-concepts-methodologies/?WT.mc_id=api_CatalogApi) |
| **Entender como o Microsoft Defender para Nuvem dá suporte à segurança e à governança de IA no Azure**<br><small>Entenda como o Microsoft Defender para Nuvem fortalece a segurança de IA no Azure por meio do gerenciamento de postura e da integração com os principais serviços de governança e identidade.</small> | `Microsoft Learn (Oficial Gratuito)` | `26 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/defender-for-cloud-ai-understand-protections/?WT.mc_id=api_CatalogApi) |
| **Backup e recuperação de Active Directory avançados**<br><small>Crie, valide e execute decisões de backup e recuperação com suporte para Active Directory Domain Services no Windows Server 2025.</small> | `Microsoft Learn (Oficial Gratuito)` | `130 min - advanced` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/active-directory-backup-recovery/?WT.mc_id=api_CatalogApi) |
| **Implementar criptografia de disco para máquinas virtuais Azure**<br><small>Selecione e configure a abordagem de criptografia de disco correta para máquinas virtuais Azure. Compare as opções de criptografia de disco gerenciado, configure a criptografia no host com chaves gerenciadas pelo cliente...</small> | `Microsoft Learn (Oficial Gratuito)` | `25 min - intermediate` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/implement-disk-encryption-azure-virtual-machines/?WT.mc_id=api_CatalogApi) |
| **Implementar a implantação azul-verde e as alternâncias de funcionalidades**<br><small>Conheça as estratégias de implantação azul-verde, o gerenciamento de slots de implantação do Azure e a implementação de alternância de funcionalidades para entrega progressiva e mitigação de riscos.</small> | `Microsoft Learn (Oficial Gratuito)` | `26 min - advanced` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/implement-blue-green-deployment-feature-toggles/?WT.mc_id=api_CatalogApi) |

### ⚙️ Desenvolvimento & DevOps (1)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Projeto de desafio – Criar um minijogo com o GitHub Copilot e o .NET**<br><small>Demonstre sua capacidade de analisar, criar e usar métodos diferentes para desenvolver um minigame de console no .NET com o GitHub Codespaces e o GitHub Copilot.</small> | `Microsoft Learn (Oficial Gratuito)` | `35 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/challenge-project-create-mini-game-with-copilot-dotnet/?WT.mc_id=api_CatalogApi) |

### 🐘 Desenvolvimento Backend com PHP (0)
_Nenhum novo curso detectado nesta categoria nesta rodada._

### 🏛️ Governança de TI & Estudos para Concursos (0)
_Nenhum novo curso detectado nesta categoria nesta rodada._

### 🚗 Mecânica & Diagnóstico Automotivo (1)
| Curso | Plataforma / Fonte | Destaque | Link Direto |
| :--- | :--- | :---: | :---: |
| **Design com inclusividade em mente**<br><small>Saiba como executar o design de produto inclusivo para usuários com funcionalidades diversas.</small> | `Microsoft Learn (Oficial Gratuito)` | `33 min - beginner` | [Acessar Curso](https://learn.microsoft.com/pt-br/training/modules/inclusive-design-principles/?WT.mc_id=api_CatalogApi) |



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




