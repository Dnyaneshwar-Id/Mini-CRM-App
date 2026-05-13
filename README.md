# Mini-CRM-App
Mini CRM / Campaign Management Module.

# Installation Guide

## Step 1: Create Laravel Project

cd C:\xampp\htdocs

composer create-project laravel/laravel mini_crm_app

## Step 2: Move to Project Folder

cd mini_crm_app

## Step 3: Install PHP Dependencies

composer install

## Step 4: Install Node Modules

npm install

## Step 5: Configure Environment

DB_DATABASE=mini_crm
DB_USERNAME=root
DB_PASSWORD=

## Step 6: Generate Application Key

php artisan key:generate

## Step 7: Run Migrations

php artisan migrate

## Step 8: Seed Database

php artisan db:seed

## Step 9: Start Laravel Server

php artisan serve

## Step 10: Start Vite Server

npm run dev

http://localhost:5173/

# Run Application

Open browser:

http://127.0.0.1:8000/dashboard


# Author

Dnyaneshwar Idhole
