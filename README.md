# 📈 Gerenciador de Orçamentos | Abrindo Portas

Sistema web para gestão de catálogo de serviços e emissão de propostas comerciais personalizadas em PDF e CSV. Este projeto foi desenvolvido para facilitar o cálculo de contratos de fidelidade com diferentes períodos (12 a 60 meses).

## 🚀 Funcionalidades

* **Gestão de Catálogo**: Adicione, edite e remova categorias e itens de serviço com preços base.
* **Cálculo Dinâmico**: Atualização em tempo real de subtotais, descontos mensais e investimento total do contrato.
* **Períodos de Fidelização**: Seletor para contratos de 12, 24, 36, 48 ou 60 meses.
* **Exportação Profissional**:
    * **PDF**: Gera uma proposta comercial timbrada com a identidade visual da marca (Abrindo Portas).
    * **CSV**: Exporta os dados para integração com planilhas e outros sistemas.
* **Persistência Local**: Utiliza `localStorage` para manter o seu catálogo salvo no navegador sem necessidade de banco de dados externo.

## 🛠️ Tecnologias Utilizadas

* **HTML5 & JavaScript (ES6+)**
* **Tailwind CSS**: Framework utilitário para estilização responsiva e moderna.
* **jsPDF & jsPDF-AutoTable**: Bibliotecas para geração dinâmica de documentos PDF.
* **Google Fonts (Inter)**: Tipografia focada em legibilidade e interface profissional.

## 📦 Como usar

1.  **Configuração do Catálogo**:
    * Vá até a aba "Categorias & Itens".
    * Cadastre seus serviços e preços unitários.
2.  **Criação do Orçamento**:
    * Na aba "Novo Orçamento", insira o nome do cliente.
    * Adicione as linhas de serviço e selecione os itens desejados.
    * Aplique um desconto mensal, se necessário.
3.  **Finalização**:
    * Clique em "Gerar PDF Profissional" para baixar a proposta pronta para envio ao cliente.

## 🎨 Layout

O design foi construído utilizando uma paleta de azul profundo (`#002e5d`), focado em transmitir credibilidade e profissionalismo para o ambiente corporativo.

---
Desenvolvido por **Edir Pereira**
