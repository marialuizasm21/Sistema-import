# Gatekeeper de Dados: Sistema de Validação e Importação para HubSpot

Sistema automatizado de auditoria, limpeza e processamento de leads construído em Google Apps Script. O projeto atua como um "Gatekeeper", utilizando Expressões Regulares (Regex) e lógicas de negócios complexas para interceptar e higienizar 100% das informações antes da importação para o CRM.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maria-luiza-moraes-98a6b22a8/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/marialuizasm21)

---

## Skills Técnicas Aplicadas

<div align="center">

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Apps Script](https://img.shields.io/badge/Apps_Script-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Regex](https://img.shields.io/badge/Regex-000000?style=for-the-badge)
![Data Quality](https://img.shields.io/badge/Data_Quality-34A853?style=for-the-badge)
![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?style=for-the-badge&logo=hubspot&logoColor=white)

</div>

---

## O Desafio vs. A Solução

**O Problema:** A entrada de novos dados no HubSpot exigia validação manual de mais de 18 campos obrigatórios por lead. A base sofria com dados inconsistentes (CNPJs com formatos variados, URLs quebradas, nomes em maiúsculas) e os erros só eram descobertos *após* a importação, gerando horas de retrabalho e duplicidade de esforços para a equipe de Inteligência de Mercado.

**A Solução:** Desenvolvi um sistema de 3 camadas integradas (Validação, Limpeza e Processamento). Antes de qualquer lead ser enviado para importação, o script varre os dados, aplica regras de formatação padrão do HubSpot e verifica a consistência das informações. Leads limpos seguem o fluxo; leads com problemas são retidos e os responsáveis são notificados automaticamente.

---

## 🛠️ Arquitetura do Sistema (3 Camadas)

### 1. Validação Inteligente (Trava de Qualidade)
A função central `validarLead()` analisa 18 campos obrigatórios e retém contatos com alertas críticos:
* **Capitalização:** Rejeita Nomes ou Sobrenomes preenchidos em letras MAIÚSCULAS.
* **Integridade de Documento:** Trava CNPJs que contenham menos de 14 dígitos.
* **Regras de Negócio (Outcome):** * *Bad-fit:* Exige motivo de descarte (isentando 6 campos de preenchimento).
  * *Fit Sympla:* Exige motivo de não atribuição imediata.
  * *Timing:* Trava o lead se não houver uma "Data ideal para prospecção" mapeada.

### 2. Limpeza Automática de Dados (Regex)
Padroniza 10 tipos de dados automaticamente para evitar falhas de tipagem no banco do CRM:
* **CNPJ e Telefone:** `/\D/g` remove pontos, traços, parênteses e espaços (só números).
* **Data e URLs:** Força o padrão `dd/MM/yyyy` e adiciona protocolo `https://` em links quebrados.
* **Taxas Financeiras:** Converte strings com `%` ou `,` para *float* puro.
* **Automação de Autoria:** Converte o nome do LDR preenchido em texto (ex: *Malu Moraes*) diretamente para o e-mail corporativo padrão.

### 3. Processamento Automático e Revalidação
O sistema orquestra o fluxo de correção separando a base de forma autônoma:
* ✅ **0 Erros:** Lead vai para a aba de *Importação* com checkbox de liberação marcado.
* ❌ **1+ Erros:** Lead vai para a aba de *Alerta*. O script insere uma `@menção` diretamente na célula da planilha notificando o vendedor responsável sobre o erro exato. Quando corrigido, o script **revalida** o lead antes de liberar a importação.

---

## 🔄 Fluxo de Trabalho Contínuo (Loop de Validação)

    A[Lead na Aba NUTRIÇÃO<br/>Status = 'Importar'] --> B{MOTOR DE VALIDAÇÃO<br/>Verifica 18 campos e Regras}
    
    %% Caminho de Sucesso
    B -->|0 Erros| C[✅ Aba Importação<br/>Lead Aprovado]
    C --> F[🧹 Limpeza Automática Regex<br/>Padronização e formatação]
    F --> G((✅ Pronto para HubSpot))
    
    %% Caminho de Erro e Retrabalho (Loop)
    B -->|1+ Erros| D[⚠️ Aba Alerta<br/>@menção ao Vendedor + Detalhes do Erro]
    D --> E[Status retorna para 'Correção'<br/>na Aba Nutrição]
    E --> H([👤 Usuário corrige os dados<br/>e muda Status para 'Importar' novamente])
    H -->|Nova tentativa| B


## 🚀 Resultados e Impacto do Projeto

* **Ganho de Eficiência:** Economia direta de 5 a 10 minutos por lead eliminados em validação visual e manual.
* **Performance do Script:** O sistema valida lotes de 50 a 100 leads em cerca de 10 a 15 segundos.
* **Redução de Erros no CRM:** Queda de ~80% nas falhas de sincronização na plataforma HubSpot.
* **Rastreabilidade:** Fim da comunicação descentralizada; 100% dos erros agora possuem um responsável notificado via tag na própria célula.
* **Eliminação de Retrabalho:** Zerou o reprocessamento manual das bases de correção através do loop inteligente de revalidação.


## Autor

**Maria Luiza Moraes**
Estagiária • Estratégia, Gestão e M&A @ Sympla


> **Nota de Confidencialidade:** Este repositório documenta a lógica de negócio, expressões regulares e arquitetura de governança de dados para fins de portfólio profissional. Scripts internos com chaves de API diretas do CRM foram intencionalmente descaracterizados.
