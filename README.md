# 🛠️ Locadora de Ferramentas

Sistema web para gestão de uma locadora de ferramentas, feito em **Python + Django**. Cobre o ciclo completo do negócio: cadastro, locação, devolução e financeiro.

## Funcionalidades

- **Ferramentas:** cadastro com categoria, valores de diária, semanal e mensal, e controle de estoque (quantidade total e disponível)
- **Clientes:** cadastro com CPF/CNPJ, contato e endereço, ativação e desativação
- **Locações:** nova locação com cálculo automático do valor total, validação de datas e registro de devolução
- **Relatórios:** locações em atraso
- **Financeiro:** contas a receber geradas a partir das locações, registro de pagamentos
- **Caixa:** abertura, lançamentos, fechamento e histórico do caixa diário
- **Autenticação:** login de usuários (Django Auth) e painel administrativo

## Tecnologias

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django%206-092E20?logo=django&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![HTML](https://img.shields.io/badge/HTML%2FCSS-E34F26?logo=html5&logoColor=white)

## Como executar

```bash
git clone https://github.com/ReinaldorJr/locadora-ferramentas.git
cd locadora-ferramentas
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Acesse http://127.0.0.1:8000 e entre com o usuário criado.

## Estrutura

```
config/        # configurações do projeto Django
ferramentas/   # app principal: models, views, forms, templates e URLs
```

## Autor

**Reinaldo Rodrigues** · [LinkedIn](https://www.linkedin.com/in/reinaldo-rodrigues-12897947/) · [GitHub](https://github.com/ReinaldorJr)
