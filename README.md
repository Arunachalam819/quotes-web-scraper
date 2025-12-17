# Quotes Web Scraping and MySQL Database Integration

## 📌 Project Description
This project is a Python-based web scraping application that extracts quotes and author details from a public website and stores them in a MySQL database with duplicate prevention.

## 🛠 Technologies Used
- Python
- Requests
- BeautifulSoup
- MySQL
- SQL
- MySQL Workbench

## ⚙️ Features
- Multi-page web scraping
- Data storage in MySQL
- Duplicate record prevention using UNIQUE constraints
- Clean and structured database storage

## ▶️ How to Run
1. Install dependencies:
    pip install -r requirements.txt
2. Create database and table in MySQL:
`sql
CREATE DATABASE quotes_db;
USE quotes_db;
CREATE TABLE quotes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    quote TEXT,
    author VARCHAR(255),
    UNIQUE KEY unique_quote_author (quote(255), author)
);
3. Run the Scraper:
    python scraper.py