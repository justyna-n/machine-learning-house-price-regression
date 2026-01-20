# Projekt Uczenia Maszynowego - Przewidywanie Cen Domów

## Opis Projektu
Program służy do analizy i przewidywania cen nieruchomości na podstawie parametrów takich jak metraż, wiek domu czy liczba pokoi. 

## Funkcjonalności
- Pobieranie i czyszczenie danych (usuwanie braków, filtrowanie).
- Inżynieria cech (wyliczanie wieku domu, ceny za stopę kw.).
- Porównanie modeli: Regresja Liniowa oraz Random Forest.
- Automatyczny dobór parametrów (GridSearchCV).

## Jak uruchomić?
1. Zainstaluj wymagane biblioteki: `pip install -r requirements.txt`
2. Uruchom notebook `projekt.ipynb` lub skrypt `main.py`.

## Testy
Testy jednostkowe można uruchomić komendą: `python -m unittest tests.py`