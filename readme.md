# 🛠️ Pandas Data Cleaner - Tratamento de Dados Corporativos

> **Nota:** Este projeto foi desenvolvido para automatizar uma tarefa real de tratamento de dados, reduzindo o tempo de correção manual de planilhas "sujas" exportadas de sistemas legados.

## 📄 Sobre o Projeto

Este script Python realiza um processo de **ETL (Extract, Transform, Load)** focado na higienização de bases de dados cadastrais brasileiras.

O principal desafio resolvido foi lidar com a corrupção de dados numéricos pelo Excel (que transforma IDs longos em notação científica, ex: `1.23E+10`) e a falta de padronização na entrada de dados de usuários (pontuação, espaços extras, parênteses).

## 🚀 Funcionalidades

* **Correção de "Bugs" do Excel:** Reconverte números transformados em notação científica (ex: `5.54e+10`) para o formato original de texto sem perder precisão.
* **Padronização de CPF/CNPJ:** * Remove caracteres não numéricos.
  * Adiciona zeros à esquerda (*Zero Padding*) automaticamente para completar 11 ou 14 dígitos.
* **Limpeza de Telefones:** * Remove formatação visual `( ) -`.
  * Remove DDI (+55) redundante.
  * Mantém integridade de DDDs.
* **Tratamento de Nulos:** Normaliza células vazias, `NaN` ou `nan` para string vazia.

## 🛠️ Tecnologias

* Python 3
* Pandas (Manipulação de Dataframes)
* Regex (Expressões Regulares)

## 📦 Como Usar

1. **Instale as dependências:**
   ```bash
   pip install pandas