# Análise Estática de Segurança em Infraestrutura como Código (IaC) com Terraform e Checkov

Repositório referente ao Trabalho de Conclusão de Curso (TCC) do **MBA em Engenharia de Software — USP/Esalq**, dedicado ao estudo experimental da identificação e mitigação de vulnerabilidades de segurança em códigos de provisionamento de recursos na nuvem (**Amazon Web Services — AWS**) escritos com **Terraform**, por meio de análise estática com o **Checkov**.

## 📌 Objetivo do Estudo

Investigar como a análise estática de Infraestrutura como Código (IaC) contribui para identificar falhas de configuração e inconformidades de segurança em códigos Terraform voltados à AWS antes do provisionamento, avaliando o impacto da aplicação de recomendações de segurança e boas práticas ao longo dos cenários analisados.

## 🧱 Tecnologias e Serviços Envolvidos

* **Provedor de Nuvem:** Amazon Web Services (AWS)
* **Serviços AWS (conforme escopo do experimento):** Amazon S3, IAM, AWS Lambda e Amazon API Gateway 
* **Infraestrutura como Código (IaC):** Terraform
* **Análise Estática de Segurança (SAST / IaC):** Checkov
* **Automação / Pipeline:** GitHub Actions 

## 📂 Estrutura do Repositório

> *Ajuste os nomes das pastas e arquivos abaixo de acordo com a organização real deste repositório.*

```text
tcc-terraform-security/
├── seguro-api/             # Códigos Terraform corrigidos
├── vulneravel-api/         # Códigos Terraform vulneráveis
└── README.md
