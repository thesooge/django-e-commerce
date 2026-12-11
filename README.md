# Django E-Commerce

A Django e-commerce project running on Docker with PostgreSQL — a practical starting point for building a containerized Django shop.

## Tech stack

- Django · PostgreSQL
- Docker / docker-compose

## Getting started

Make sure Docker is running, then:

```bash
git clone https://github.com/thesooge/django-e-commerce.git
cd django-e-commerce
docker-compose up --build
```

This starts two containers: one for Django and one for PostgreSQL, with all required packages installed.

### Installing a new package

```bash
docker-compose exec web pip install <package-name>
docker-compose exec web pip freeze > requirements.txt
```

## Author

Mohammadreza Baheriosgouei — AI & Data Science student at JMU Würzburg, backend developer. See also [Mobile-Market](https://mobilemilani.ir), my full-stack Django e-commerce platform in production.
