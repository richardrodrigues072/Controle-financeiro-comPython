# 💰 Controle Financeiro com Python

[![Python](https://img.shields.io/badge/Python-3.13+-blue?style=flat-square&logo=python)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat-square&logo=jupyter)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](#license)

Um projeto inovador e prático para **controle financeiro pessoal** utilizando Python! 🚀 Registre seus gastos, organize em categorias e visualize seus dados em dashboards interativos com Power BI.

---

## 🎯 O Que é Este Projeto?

Este projeto oferece uma solução simples e eficiente para gerenciar suas finanças pessoais através de um **Jupyter Notebook**. O sistema:

- ✅ Coleta informações sobre seus gastos de forma interativa
- ✅ Organiza dados em categorias customizáveis
- ✅ Registra tudo em um arquivo Excel (.xlsx)
- ✅ Integra-se com Power BI para visualizações avançadas
- ✅ Mantém um histórico completo de transações

---

## 🔧 Como Funciona

### Fluxo do Programa

```
1️⃣ Coleta de Dados
   ↓
2️⃣ Processamento (Limpeza e Categorização)
   ↓
3️⃣ Registro em Excel
   ↓
4️⃣ Atualização do Arquivo
   ↓
5️⃣ Visualização em Power BI
```

### Informações Capturadas

Para cada gasto, o sistema registra:
- 📅 **Data**: Quando o gasto foi realizado
- 💵 **Valor**: Quantia gasta
- 👤 **Destinatário**: Para qual pessoa/instituição
- 💳 **Forma de Pagamento**: PIX, Dinheiro, Cartão, etc.
- 🏷️ **Categoria**: Finalidade do gasto (Alimentação, Transporte, Lazer, etc.)

---

## 📦 Requisitos

- **Python** 3.7+
- **openpyxl** - Para manipulação de arquivos Excel
- **Jupyter Notebook** - Para executar o projeto

### Instalação de Dependências

```bash
pip install openpyxl jupyter
```

---

## 🚀 Como Usar

1. **Clone ou baixe este repositório**
   ```bash
   git clone https://github.com/richardrodrigues072/Controle-financeiro-comPython.git
   ```

2. **Abra o Jupyter Notebook**
   ```bash
   jupyter notebook Contabilidade.ipynb
   ```

3. **Execute as células do notebook**
   - Responda as perguntas interativas sobre seus gastos
   - Os dados serão automaticamente salvos em `Gastos.xlsx`

4. **Importe para Power BI** (opcional)
   - Abra Power BI Desktop
   - Importe o arquivo `Gastos.xlsx`
   - Crie visualizações e dashboards personalizados

---

## 📊 Exemplo de Uso

Ao executar o programa, você será questionado:

```
Quando o gasto foi realizado? 15/04/2026
Qual foi o valor gasto? 45.50
Para qual pessoa ou instituição o gasto foi realizado? Supermercado XYZ
Qual foi a forma de pagamento? Débito
Qual foi a finalidade do gasto? Alimentação
```

O gasto será registrado automaticamente em `Gastos.xlsx` com todos os detalhes! 📝

---

## 🎨 Personalizações Possíveis

- Adicionar novas categorias de gastos
- Expandir funcionalidades (filtros por período, relatórios)
- Integrar APIs para dados bancários automatizados
- Criar gráficos e análises avançadas
- Implementar alertas de gastos excessivos

---

## 📁 Estrutura do Projeto

```
Controle-financeiro-comPython/
├── Contabilidade.ipynb          # Notebook principal com o código
├── Gastos.xlsx                  # Arquivo Excel gerado automaticamente
└── README.md                    # Documentação
```

---

## 🤝 Como Contribuir

Sugestões e melhorias são bem-vindas! Sinta-se livre para:

- 💡 Sugerir novas funcionalidades
- 🐛 Relatar bugs
- 📚 Propor outras linguagens ou abordagens
- 🎯 Adicionar mais categorias de gastos
- 📊 Criar templates de visualização

**Faça um fork, crie uma branch, e envie suas contribuições!**

---

## 📝 Licença

Este projeto está disponível sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.

---

## 👤 Autor

**richardrodrigues072**

- GitHub: [@richardrodrigues072](https://github.com/richardrodrigues072)
- Projeto: [Controle Financeiro com Python](https://github.com/richardrodrigues072/Controle-financeiro-comPython)

---

## 📞 Suporte

Tem dúvidas ou encontrou algum problema? Abra uma **Issue** no repositório!

---

**Feito com ❤️ para controlar melhor suas finanças!** 💪