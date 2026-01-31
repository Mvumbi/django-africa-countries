# django-africa-countries 🌍

A comprehensive Django package providing ISO data, currencies, and administrative subdivisions (provinces/regions) for all 54 African countries.

[![PyPI version](https://img.shields.io/badge/pypi-v0.1.0-blue.svg)](https://pypi.org/project/django-africa-countries/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Framework: Django](https://img.shields.io/badge/Framework-Django-092e20.svg)](https://www.djangoproject.com/)

## ✨ Features

- **Hybrid Data Access**: Use static Python choices (no database required) or full Django Models for relational data.
- **Complete African Scope**: Detailed data for all 54 countries (ISO 3166-1, Calling Codes, Currencies, Capitals).
- **Subdivisions**: Accurate administrative regions (Provinces, States, Regions) based on ISO 3166-2.
- **Smart Fields**: 
    - `AfricaCountryField`: A specialized select field for African nations.
    - `AfricaProvinceField`: A dependent field that filters provinces based on the selected country (with built-in AJAX for Django Admin).
- **Internationalization (i18n)**: Built-in translations for French, English, Arabic, and Portuguese.

---

## 🚀 Roadmap (The 4 Sprints)

We are currently building this package following a strict sprint-based approach:

- [ ] **Sprint 1**: Foundations & Data (JSON Source of Truth & Project Structure).
- [ ] **Sprint 2**: Static Mode & Helpers (Accessing data via Python constants/tuples).
- [ ] **Sprint 3**: Dynamic Mode & Models (Database Integration, Migrations, and Auto-load commands).
- [ ] **Sprint 4**: UI Components & Smart Fields (Admin Enhancement & JavaScript integration).

---

## 🛠 Installation (Coming Soon)

Once published, install via pip:

```bash
pip install django-africa-countries
```
Ajoutez ensuite africa_countries à votre liste INSTALLED_APPS dans votre fichier settings.py :

```bash
INSTALLED_APPS = [
    ...,
    'africa_countries',
]
```
## Quick Usage Examples
1. Mode Statique (Pas de migration nécessaire)

Idéal pour des formulaires simples sans impacter la base de données.

```bash
from africa_countries.choices import AFRICAN_COUNTRIES_CHOICES

class SignupForm(forms.Form):
     country = forms.ChoiceField(choices=AFRICAN_COUNTRIES_CHOICES)
```
2. Mode Modèle (Relationnel)

Pour lier vos données avec des clés étrangères et faire des requêtes complexes.
```bash
from django.db import models
from africa_countries.models import Country, Province

  class Profile(models.Model):
   user =models.OneToOneField(User,    on_delete=models.CASCADE)
   country = models.ForeignKey(Country, on_delete=models.PROTECT)
   province = models.ForeignKey(Province, on_delete=models.PROTECT)
```
## 🌍 Supported Countries
Le package couvre les 54 États souverains reconnus par l'Union Africaine, incluant leurs subdivisions administratives de premier niveau.

## 🤝 Contributing
Toute aide est la bienvenue ! Pour contribuer :

Forkez le projet.

Créez votre branche de fonctionnalité (git checkout -b feature/NomDeLaFeature).

Commitez vos changements (git commit -m 'Ajout de données pour X country').

Poussez sur la branche (git push origin feature/NomDeLaFeature).

Ouvrez une Pull Request.

## License: Distributed under the MIT License.

## Maintainer: Mvumbi Mabiala Jacques

