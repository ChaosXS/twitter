# Rede social — projeto Django

![Python](https://img.shields.io/badge/Python-7C3AED?style=for-the-badge&logo=python&logoColor=white) ![Django](https://img.shields.io/badge/Django-7C3AED?style=for-the-badge&logo=django&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-7C3AED?style=for-the-badge&logo=html5&logoColor=white)


Aplicação web educacional de microblogging, inspirada no conceito de uma rede social. O objetivo é praticar autenticação, relacionamentos entre modelos, templates e desenvolvimento back-end com Django.

## Funcionalidades implementadas
- Cadastro, login, logout e alteração de senha.
- Perfil de usuário, biografia e imagem por URL.
- Feed com publicações próprias e dos usuários seguidos.
- Publicações, comentários e curtidas.
- Ações para seguir usuários.

## Tecnologias
Python, Django, HTML, templates Django e banco de dados configurável (SQLite/PostgreSQL).

## Execução local
```bash
git clone https://github.com/ChaosXS/twitter.git
cd twitter
python -m venv .venv
# Ative o ambiente virtual antes de instalar as dependências.
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
Acesse `http://127.0.0.1:8000/`. Consulte `config/settings.py` para as configurações de ambiente.

## Estrutura
- `twitter/models.py`: perfis, publicações e comentários.
- `twitter/views.py`: lógica da aplicação.
- `twitter/urls.py`: rotas.
- `twitter/templates/`: interfaces.
- `config/`: configuração do Django.

Demonstração de estudo, sem vínculo oficial com plataformas comerciais. Antes de um deploy público, revise a segurança, as permissões e o banco de desenvolvimento; use dados fictícios.

