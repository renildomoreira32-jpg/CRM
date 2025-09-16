# CRM de Pontuação + Loja Virtual (Versão Pública)

Este é um **sistema de CRM desenvolvido em Django/Python**, com foco em **programa de pontos** integrado a uma **loja virtual**.  
⚠️ **Atenção:** esta é uma versão pública e contém apenas dados fictícios para demonstração.

---

## 🚀 Funcionalidades
- 🎯 **Gestão de pontuação**: registro e controle de pontos dos usuários  
- 🛒 **Loja virtual**: resgate de produtos usando pontos  
- 👤 **Gerenciamento de usuários**: cadastro, autenticação e perfis  
- 📦 **Controle de pedidos e resgates**  
- 📊 **Dashboard básico**: visão geral das transações  

---

## 🛠️ Tecnologias utilizadas
- **Python 3.11+**
- **Django 5+**
- **SQLite** (padrão, mas pode ser substituído por PostgreSQL)
- **Crispy Forms + Bootstrap 5** (para formulários responsivos)

---

## 📂 Estrutura principal
```
├── manage.py
├── requirements.txt
├── crm_logistica.code-workspace
├── core/                     # Aplicações principais (pontuação, pedidos, usuários)
├── loja/                     # Módulo da loja virtual
├── companies_rows.csv        # Dados fictícios (exemplo)
├── job-areas_rows.csv        # Dados fictícios (exemplo)
├── jobs_rows.csv             # Dados fictícios (exemplo)
└── db.sqlite3                # Banco local (ignorado no Git)
```

---

## ⚙️ Instalação e execução

Clone o repositório:
```bash
git clone https://github.com/seu-usuario/crm-pontos-loja-demo.git
cd crm-pontos-loja-demo
```

Crie o ambiente virtual e instale as dependências:
```bash
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

pip install -r requirements.txt
```

Execute as migrações do banco:
```bash
python manage.py migrate
```

Inicie o servidor local:
```bash
python manage.py runserver
```

O sistema estará disponível em:  
👉 http://127.0.0.1:8000

---

## 🔒 Segurança
- Nenhum dado real está presente nesta versão.  
- Arquivos sensíveis (`db.sqlite3`, `.env`) estão incluídos no `.gitignore`.  
- Para rodar em produção, configure variáveis de ambiente seguras.  

---

## 📸 Demonstração
> Adicione aqui prints da interface ou um GIF mostrando:  
> - tela de login  
> - painel de pontos do usuário  
> - loja virtual com resgate de produtos  

---

## 🤝 Contribuições
Contribuições são bem-vindas!  
Sinta-se à vontade para abrir **issues** e enviar **pull requests**.

---

## 📜 Licença
Este projeto está sob a licença MIT – veja o arquivo [LICENSE](LICENSE) para mais detalhes.
