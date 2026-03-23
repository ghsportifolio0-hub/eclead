# ☀️ SolarLeads PRO

> Plataforma de prospecção de leads para o mercado solar fotovoltaico, com inteligência artificial integrada via API da Anthropic (Claude).

![Status](https://img.shields.io/badge/status-ativo-brightgreen)
![Licença](https://img.shields.io/badge/licença-MIT-blue)
![Tecnologia](https://img.shields.io/badge/stack-HTML%20%2F%20CSS%20%2F%20JS-orange)

---

## 📋 Sobre o Projeto

O **SolarLeads PRO** é uma aplicação web single-file (sem dependências de backend) que permite prospectar, qualificar e gerenciar leads de empresas para venda e instalação de energia solar. Toda a inteligência de pesquisa e geração de scripts é fornecida pela IA da Anthropic (Claude).

---

## ✨ Funcionalidades

- 🔍 **Busca com IA** — gera listas de leads por cidade, segmento e perfil ideal usando Claude
- 🏢 **Cards de empresas** — exibe nome, cidade, telefone, e-mail, site, Instagram e CNPJ
- 📊 **Pipeline CRM** — gerencia leads nos status *Pendente*, *Não quis* e *Reunião agendada*
- 📝 **Anotações e histórico** — linha do tempo de interações por lead
- 📤 **Exportação** — exporta o pipeline em `.json` ou `.csv`
- 🔑 **Chave de API configurável** — insira sua própria chave Anthropic diretamente na interface
- 🌐 **100% client-side** — nenhum servidor necessário; tudo roda no navegador

---

## 🚀 Como Usar

### 1. Pré-requisito

Você precisa de uma **chave de API da Anthropic**. Obtenha a sua em:
[https://console.anthropic.com](https://console.anthropic.com)

### 2. Instalação

Não há instalação. Basta abrir o arquivo no navegador:

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/solarleads-pro.git

# Acesse a pasta
cd solarleads-pro

# Abra o arquivo no navegador
open solarleads_pro.html
# ou arraste o arquivo para o navegador
```

### 3. Configuração da API

1. Ao abrir, um modal solicitará sua chave de API da Anthropic
2. Insira a chave no formato `sk-ant-...`
3. A chave é salva localmente no `localStorage` do navegador — nunca é enviada a servidores externos além da própria API da Anthropic

### 4. Prospectando leads

1. Vá para a aba **🔍 Prospecção**
2. Informe cidade, segmento de mercado e perfil de cliente ideal
3. Clique em **Buscar Leads com IA**
4. Analise os resultados e adicione os melhores ao pipeline clicando em **+ Pipeline**

### 5. Gerenciando o CRM

1. Acesse a aba **📋 Pipeline CRM**
2. Expanda um card para ver detalhes e histórico
3. Atualize o status, tentativas, próximo passo e anotações
4. Use os filtros para segmentar por status

---

## 🗂️ Estrutura do Projeto

```
solarleads-pro/
├── solarleads_pro.html   # Aplicação completa (HTML + CSS + JS)
├── README.md             # Documentação
├── LICENSE               # Licença MIT
└── .gitignore            # Arquivos ignorados pelo Git
```

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Uso |
|---|---|
| HTML5 / CSS3 / JavaScript | Interface e lógica da aplicação |
| [Anthropic Claude API](https://docs.anthropic.com) | Geração de leads e scripts com IA |
| Google Fonts (Space Grotesk, Syne, IBM Plex Mono) | Tipografia |
| localStorage (browser) | Persistência de dados local |

---

## ⚙️ Modelo de IA

O projeto utiliza o modelo **`claude-sonnet-4-20250514`** para geração de leads e conteúdo. O modelo pode ser atualizado diretamente no código conforme novos modelos forem lançados.

---

## 🔒 Privacidade e Segurança

- A chave de API é armazenada **somente no seu navegador** (localStorage)
- Nenhum dado é enviado a servidores próprios — apenas as requisições diretas à API da Anthropic
- Os leads e o pipeline ficam salvos localmente no seu dispositivo

---

## 📦 Exportação de Dados

Os leads do pipeline podem ser exportados em dois formatos:

- **JSON** — para integração com outros sistemas
- **CSV** — para importação em planilhas (Excel, Google Sheets etc.)

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Para contribuir:

1. Faça um _fork_ do repositório
2. Crie uma branch: `git checkout -b feature/minha-feature`
3. Faça o commit: `git commit -m 'feat: adiciona minha feature'`
4. Envie para a branch: `git push origin feature/minha-feature`
5. Abra um _Pull Request_

---

## 📄 Licença

Este projeto está licenciado sob a **MIT License** — veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 👤 Autor

Desenvolvido com ☀️ para o mercado de energia solar brasileiro.

---

> **Aviso:** Este software é fornecido para fins comerciais e educacionais. O uso da API da Anthropic está sujeito aos [Termos de Uso da Anthropic](https://www.anthropic.com/legal/usage-policy).
