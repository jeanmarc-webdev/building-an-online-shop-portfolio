### Building an Online Shop

The project was built while following *Django 5 By Example* by Antonio Melé.

# Note: When you use a cmd make sure you have the same path then your editor.


### Chapter 08. Building an Online Shop

In this chapter, you will learn how to:
- Create a product catalog
- Build a shopping cart using Django sessions
- Create custom template context processors
- Manage customer orders
- Configure Celery in your project with RabbitMQ as a message broker
- Send asynchronous notifications to customers using Celery
- Monitor Celery using Flower

## Functional overview

### Figure 8.1 Diagram of functionalities built in Chapter 8

![Figure 8.1 Diagram of functionalities built in Chapter 8](screenshots/figure_8_1.png)
<p>Figure 8.1 Diagram of functionalities built in Chapter 8</p>

### Creating an online shop project

## Set up:

# Create a virtual environment
- python -m venv env/myshop

# Activate your virtual environment
- .\env\bookmarks\Scripts\activate

# Install Django
- python -m pip install Django~=5.0.4

# Create a startproject
- django-admin startproject myshop .

# Create a startapp
- django-admin startapp shop

## settings.py
- Add `shop.apps.ShopConfig` to `INSTALLED_APPS`

### Creating product catalog models

The Product model fields are as follows:
- category
- slug 
- image 
- description 
- price 
- available 
- created 
- updated 

### Figure 8.2 Models for the product catalog

![Figure 8.2 Models for the product catalog](screenshots/figure_8_2.png)
<p>Figure 8.2 Models for the product catalog</p>

### Figure 8.3 Database tables for the product catalog models

![Figure 8.3 Database tables for the product catalog models](screenshots/figure_8_3.png)
<p>Figure 8.3 Database tables for the product catalog models</p>

# Install Pillow
- python -m pip install Pillow==10.3.0
- python manage.py makemigrations
- python manage.py migrate

### Registering catalog models on the administration site

# Create superuser  
- python manage.py createsuperuser
- Username (leave blank to use 'admin'): admin
- Email address: admin@admin.com
- Password: ********
- Password (again): ********

# Open server (use cmd for runserver, this way you free your editor)
- python manage.py runserver

### Figure 8.4 The product creation form

![Figure 8.4 The product creation form](screenshots/figure_8_4.png)
<p>Figure 8.4 The product creation form</p>

### Figure 8.5 The product change list page

![Figure 8.5 The product change list page](screenshots/figure_8_5.png)
<p>Figure 8.5 The product change list page</p>

### Building catalog views

### Creating catalog templates

## Update settings.py
- MEDIA_URL = 'media/'
- MEDIA_ROOT = BASE_DIR / 'media'

### Figure 8.6 The product list page

![Figure 8.6 The product list page](screenshots/figure_8_6.png)
<p>Figure 8.6 The product list page</p>

### Figure 8.7 The product list displaying a default image for products that have no image

![Figure 8.7 The product list displaying a default image for products that have no image](screenshots/figure_8_7.png)
<p>Figure 8.7 The product list displaying a default image for products that have no image</p>

### Figure 8.8 The product detail page

![Figure 8.8 The product detail page](screenshots/figure_8_8.png)
<p>Figure 8.8 The product detail page</p>

### Building a shopping cart

## Using Django sessions

# You can set a variable in the session like this:
- request.session['foo'] = 'bar'

# You can retrieve a session key as follows:
- request.session.get('foo')

# You can delete a key you previously stored in the session as follows:
- del request.session['foo']

# Session settings
- Database sessions
- File-based sessions
- Cached sessions
- Cached database sessions
- Cookie-based sessions

### Session expiration

## Storing shopping carts in sessions:
- Product ID
- Quantity
- Unit price

# Let’s create an application for managing shopping carts.
- python manage.py startapp cart

# Update settings:
- Add 'cart.apps.CartConfig' to `INSTALLED_APPS`
- Add 'shop.apps.ShopConfig' to `INSTALLED_APPS`

# The add() method takes:
- product
- quantity
- override_quantity

### Creating shopping cart views

### Adding items to cart

### Building cart template

### Figure 8.9 The product detail page, including the Add to cart button

![Figure 8.9 The product detail page, including the Add to cart button](screenshots/figure_8_9.png)
<p>Figure 8.9 The product detail page, including the Add to cart button</p>

### Figure 8.10 The cart detail page

![Figure 8.10 The cart detail page](screenshots/figure_8_10.png)
<p>Figure 8.10 The cart detail page</p>

### Figure 8.11 The cart detail page, including the form to update product quantities

![Figure 8.11 The cart detail page, including the form to update product quantities](screenshots/figure_8_11.png)
<p>Figure 8.11 The cart detail page, including the form to update product quantities</p>

## Creating a context processor for the current cart

# Context processors:
- django.template.context_processors.debug
- django.template.context_processors.request
- django.contrib.messages.context_processors.messages

### You can delete a key you previously stored in the session as follows:

# Add to settings:
- cart.context_processors.cart

### Figure 8.12 The site header displaying the current items in the cart

![Figure 8.12 The site header displaying the current items in the cart](screenshots/figure_8_12.png)
<p>Figure 8.12 The site header displaying the current items in the cart</p>

### Registering customer orders

# Create orders app:
- python manage.py startapp orders

# Update settings:
- Add orders.apps.OrdersConfig

# Create models:
- python manage.py makemigrations
- python manage.py migrate

### Figure 8.13 The Add order form, including OrderItemInline

![Figure 8.13 The Add order form, including OrderItemInline](screenshots/figure_8_13.png)
<p>Figure 8.13 The Add order form, including OrderItemInline</p>

## Creating customer orders
1. Present order form
2. Create Order + OrderItems
3. Clear cart and redirect

### Figure 8.14 The order creation page, including the chart checkout form and order details

![Figure 8.14 The order creation page, including the chart checkout form and order details](screenshots/figure_8_14.png)
<p>Figure 8.14 The order creation page, including the chart checkout form and order details</p>

### Figure 8.15 The order created template displaying the order number

![Figure 8.15 The order created template displaying the order number](screenshots/figure_8_15.png)
<p>Figure 8.15 The order created template displaying the order number</p>

### Figure 8.16 The order change list section of the administration site, including the order created

![Figure 8.16 The order change list section of the administration site, including the order created](screenshots/figure_8_16.png)
<p>Figure 8.16 The order change list section of the administration site, including the order created</p>

### Creating asynchronous tasks

## Workers, queues, brokers

### Figure 8.17 Asynchronous execution using a message queue and workers

![Figure 8.17 Asynchronous execution using a message queue and workers](screenshots/figure_8_17.png)
<p>Figure 8.17 Asynchronous execution using a message queue and workers</p>

### Using Celery + RabbitMQ

### Figure 8.18 Architecture for asynchronous tasks using Django, RabbitMQ, and Celery

![Figure 8.18 Architecture for asynchronous tasks using Django, RabbitMQ, and Celery](screenshots/figure_8_18.png)
<p>Figure 8.18 Architecture for asynchronous tasks using Django, RabbitMQ, and Celery</p>

# Install Celery:
- python -m pip install celery==5.4.0

# Install RabbitMQ:
- docker pull rabbitmq:3.13.1-management
- docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 r

# Open UI:
- http://127.0.0.1:15672/

### Figure 8.19 RabbitMQ login screen

![Figure 8.19 RabbitMQ login screen](screenshots/figure_8_19.png)
<p>Figure 8.19 RabbitMQ login screen</p>

## Enter guest as both the username and the password and click on Login.

### Figure 8.20 RabbitMQ dashboard

![Figure 8.20 RabbitMQ dashboard](screenshots/figure_8_20.png)
<p>Figure 8.20 RabbitMQ dashboard</p>

### Adding Celery to your project

# Run Celery worker:
- celery -A myshop worker -l info

### Figure 8.21 RabbitMQ connections and queues

![Figure 8.21 RabbitMQ connections and queues](screenshots/figure_8_21.png)
<p>Figure 8.21 RabbitMQ connections and queues</p>

# Install Flower:
- python -m pip install flower==2.0.1

# Run Flower:
- celery -A myshop flower
- http://localhost:5555/

### Figure 8.22 Flower dashboard

![Figure 8.22 Flower dashboard](screenshots/figure_8_22.png)
<p>Figure 8.22 Flower dashboard</p>

### Figure 8.23 Flower task queues

![Figure 8.23 Flower task queues](screenshots/figure_8_23.png)
<p>Figure 8.23 Flower task queues</p>

### Figure 8.24 Flower tasks

![Figure 8.24 Flower tasks](screenshots/figure_8_24.png)
<p>Figure 8.24 Flower tasks</p>

# Open http://localhost:8000/

### Figure 8.25 Flower – Celery workers

![Figure 8.25 Flower – Celery workers](screenshots/figure_8_25.png)
<p>Figure 8.25 Flower – Celery workers</p>

### Figure 8.26 Flower – Celery tasks

![Figure 8.26 Flower – Celery tasks](screenshots/figure_8_26.png)
<p>Figure 8.26 Flower – Celery tasks</p>

test'''
Flower should never be deployed openly in a production environment without security. Let’s add authentication to the Flower instance. Stop Flower using Ctrl + C, and restart it with the --basic-auth option by executing the following command:
'''
- celery -A myshop flower --basic-auth=user:pwd

# Open http://localhost:5555/

### Figure 8.27 Basic authentication required to access Flower

![Figure 8.27 Basic authentication required to access Flower](screenshots/figure_8_27.png)
<p>Figure 8.27 Basic authentication required to access Flower</p>

---

### Chapter 09. Managing Payments and Orders

In this chapter, you will:
- Integrate the Stripe payment gateway into your project
- Process credit card payments with Stripe
- Handle payment notifications and mark orders as paid
- Export orders to CSV files
- Create custom views for the administration site
- Generate PDF invoices dynamically

## Functional overview

### Figure 9.1 Diagram of the functionalities built in Chapter 9

![Figure 9.1 Diagram of the functionalities built in Chapter 9](screenshots/figure_9_1.png)
<p>Figure 9.1 Diagram of the functionalities built in Chapter 9</p>

## Integrating a payment gateway

## Creating a Stripe account
- Let’s create an account to test the Stripe API.

Open - https://dashboard.stripe.com/register in your browser

### Figure 9.2 The Stripe signup form

![Figure 9.2 The Stripe signup form](screenshots/figure_9_2.png)
<p>Figure 9.2 The Stripe signup form</p>

### Figure 9.3 The verification email to verify your email address

![Figure 9.3 The verification email to verify your email address](screenshots/figure_9_3.png)
<p>Figure 9.3 The verification email to verify your email address</p>

### Figure 9.4 The Stripe dashboard after verifying the email address

![Figure 9.4 The Stripe dashboard after verifying the email address](screenshots/figure_9_4.png)
<p>Figure 9.4 The Stripe dashboard after verifying the email address</p>

### Figure 9.5 The Stripe account settings

![Figure 9.5 The Stripe account settings](screenshots/figure_9_5.png)
<p>Figure 9.5 The Stripe account settings</p>

### Figure 9.6 The Stripe dashboard header including the account name

![Figure 9.6 The Stripe dashboard header including the account name](screenshots/figure_9_6.png)
<p>Figure 9.6 The Stripe dashboard header including the account name</p>

## Installing the Stripe Python library
- python -m pip install stripe==9.3.0

### Adding Stripe to your project

### Figure 9.7 The Stripe test API keys screen

![Figure 9.7 The Stripe test API keys screen](screenshots/figure_9_7.png)
<p>Figure 9.7 The Stripe test API keys screen</p>

## Create .env file
- STRIPE_PUBLISHABLE_KEY=pk_test_XXXX
- STRIPE_SECRET_KEY=sk_test_XXXX

text'''
Replace the STRIPE_PUBLISHABLE_KEY and STRIPE_SECRET_KEY values with the test Publishable key and Secret key values provided by Stripe.
'''

# Install python-decouple
- python -m pip install python-decouple==3.8

# Update settings.py
- from decouple import config
- STRIPE_PUBLISHABLE_KEY = config('STRIPE_PUBLISHABLE_KEY')
- STRIPE_SECRET_KEY = config('STRIPE_SECRET_KEY')
- STRIPE_API_VERSION = '2024-04-10'

### Building the payment process

## The checkout process will work as follows:
1. Add items to the shopping cart.
2. Check out the shopping cart.
3. Enter credit card details and pay.

## Create payment app:
- python manage.py startapp payment

# Update settings:
- Add payment.apps.PaymentConfig to `INSTALLED_APPS`

### Figure 9.8 The checkout payment flow

![Figure 9.8 The checkout payment flow](screenshots/figure_9_8.png)
<p>Figure 9.8 The checkout payment flow</p>

# Templates:
- payment/process.html
- payment/completed.html
- payment/canceled.html

### Testing checkout

# Start RabbitMQ:
- docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 r

# Start Celery:
- celery -A myshop worker -l info

### Figure 9.9 The payment process page including an order summary

![Figure 9.9 The payment process page including an order summary](screenshots/figure_9_9.png)
<p>Figure 9.9 The payment process page including an order summary</p>

### Figure 9.10 The Stripe checkout payment form

![Figure 9.10 The Stripe checkout payment form](screenshots/figure_9_10.png)
<p>Figure 9.10 The Stripe checkout payment form</p>


## Using test credit cards
Resut	                            Test Credit	            Card	        CVC Expiry date
Successful payment	                4242 4242 4242 4242	    Any 3 digits	Any future date
Failed payment	                    4000 0000 0000 0002	    Any 3 digits	Any future date
Requires 3D secure authentication   4000 0025 0000 3155	    Any 3 digits	Any future date


### Figure 9.11 The payment form with valid test credit card details

![Figure 9.11 The payment form with valid test credit card details](screenshots/figure_9_11.png)
<p>Figure 9.11 The payment form with valid test credit card details</p>

### Figure 9.12 The payment form being processed

![Figure 9.12 The payment form being processed](screenshots/figure_9_12.png)
<p>Figure 9.12 The payment form being processed</p>

### Figure 9.13 The payment form after the payment is successful

![Figure 9.13 The payment form after the payment is successful](screenshots/figure_9_13.png)
<p>Figure 9.13 The payment form after the payment is successful</p>

### Figure 9.14 The successful payment page

![Figure 9.14 The successful payment page](screenshots/figure_9_14.png)
<p>Figure 9.14 The successful payment page</p>

### Figure 9.15 The payment object with the status Succeeded in the Stripe dashboard

![Figure 9.15 The payment object with the status Succeeded in the Stripe dashboard](screenshots/figure_9_15.png)
<p>Figure 9.15 The payment object with the status Succeeded in the Stripe dashboard</p>

### Figure 9.16 Payment details for a Stripe transaction

![Figure 9.16 Payment details for a Stripe transaction](screenshots/figure_9_16.png)
<p>Figure 9.16 Payment details for a Stripe transaction</p>

### Figure 9.17 Payment method used in the Stripe transaction

![Figure 9.17 Payment method used in the Stripe transaction](screenshots/figure_9_17.png)
<p>Figure 9.17 Payment method used in the Stripe transaction</p>

### Figure 9.18 Events and logs for a Stripe transaction

![Figure 9.18 Events and logs for a Stripe transaction](screenshots/figure_9_18.png)
<p>Figure 9.18 Events and logs for a Stripe transaction</p>

## Using webhooks

### Create webhook endpoint

# Open https://dashboard.stripe.com/test/webhooks

### Figure 9.19 The Stripe Webhooks default screen

![Figure 9.19 The Stripe Webhooks default screen](screenshots/figure_9_19.png)
<p>Figure 9.19 The Stripe Webhooks default screen</p>

### Figure 9.20 The Stripe webhook setup screen

![Figure 9.20 The Stripe webhook setup screen](screenshots/figure_9_20.png)
<p>Figure 9.20 The Stripe webhook setup screen</p>

# Install Stripe CLI and run:
- stripe login
- stripe listen --forward-to 127.0.0.1:8000/payment/webhook/

### Figure 9.21 The Stripe CLI pairing screen

![Figure 9.21 The Stripe CLI pairing screen](screenshots/figure_9_21.png)
<p>Figure 9.21 The Stripe CLI pairing screen</p>

### Figure 9.22 The Stripe CLI pairing confirmation

![Figure 9.22 The Stripe CLI pairing confirmation](screenshots/figure_9_22.png)
<p>Figure 9.22 The Stripe CLI pairing confirmation</p>

### Figure 9.23 The Stripe Webhooks page

![Figure 9.23 The Stripe Webhooks page](screenshots/figure_9_23.png)
<p>Figure 9.23 The Stripe Webhooks page</p>

### Figure 9.24 An order marked as paid in the admin site

![Figure 9.24 An order marked as paid in the admin site](screenshots/figure_9_24.png)
<p>Figure 9.24 An order marked as paid in the admin site</p>

## Orders integration

### Figure 9.25 The Stripe id field with payment intent ID

![Figure 9.25 The Stripe id field with payment intent ID](screenshots/figure_9_25.png)
<p>Figure 9.25 The Stripe id field with payment intent ID</p>

### Figure 9.26 The Stripe payment ID for an order object

![Figure 9.26 The Stripe payment ID for an order object](screenshots/figure_9_26.png)
<p>Figure 9.26 The Stripe payment ID for an order object</p>

### Going live

## Exporting orders to CSV files

## Adding custom actions to the administration site

### Figure 9.27 Shows where the actions are located on the administration site

![Figure 9.27 Delete selected users](screenshots/figure_9_27.png)
<p>Figure 9.27: The drop-down menu for Django administration actions</p>

### Figure 9.28 Using the Export to CSV admin action

![Figure 9.28 Using the Export to CSV admin action](screenshots/figure_9_28.png)
<p>Figure 9.28 Using the Export to CSV admin action</p>

### Figure 9.29 The View link in order rows

![Figure 9.29 The View link in order rows](screenshots/figure_9_29.png)
<p>Figure 9.29 The View link in order rows</p>

## Custom admin views

### Figure 9.30 Custom order detail admin page

![Figure 9.30 Custom order detail admin page](screenshots/figure_9_30.png)
<p>Figure 9.30 Custom order detail admin page</p>

### PDF invoices

# Install WeasyPrint:
- python -m pip install WeasyPrint==61.2

### Figure 9.31 PDF link in order row

![Figure 9.31 PDF link in order row](screenshots/figure_9_31.png)
<p>Figure 9.31 PDF link in order row</p>

### Figure 9.32 PDF invoice unpaid order

![Figure 9.32 PDF invoice unpaid order](screenshots/figure_9_32.png)
<p>Figure 9.32 PDF invoice unpaid order</p>

### Figure 9.33 PDF invoice paid order

![Figure 9.33 PDF invoice paid order](screenshots/figure_9_33.png)
<p>Figure 9.33 PDF invoice paid order</p>

# Send PDF by email:
- payment/tasks.py

# Update settings:
- EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'

---

### Chapter 10. Extending Your Shop

# This chapter will cover the following points:
- Creating a coupon system
- Applying coupons to the shopping cart
- Applying coupons to orders
- Creating coupons for Stripe Checkout
- Storing products that are usually bought together
- Building a product recommendation engine with Redis

## Functional overview

### Figure 10.1 Diagram of functionalities built in Chapter 10

![Figure 10.1 Diagram of functionalities built in Chapter 10](screenshots/figure_10_1.png)
<p>Figure 10.1 Diagram of functionalities built in Chapter 10</p>

###  Creating a coupon system

# Create a new application inside the myshop project:
- python manage.py startapp coupons

# Update settings:
- Add `coupons.apps.CouponsConfig` to `INSTALLED_APPS`

# Run migrations:
- python manage.py makemigrations
- python manage.py migrate

# Coupon model fields:
- code
- valid_from
- valid_to
- discount
- active

# Open: http://127.0.0.1:8000/admin/coupons/coupon/add/

### Figure 10.2 The Add coupon form on the Django administration site

![Figure 10.2 The Add coupon form on the Django administration site](screenshots/figure_10_2.png)
<p>Figure 10.2 The Add coupon form on the Django administration site</p>

### Figure 10.3 The Add coupon form with sample data

![Figure 10.3 The Add coupon form with sample data](screenshots/figure_10_3.png)
<p>Figure 10.3 The Add coupon form with sample data</p>

### Figure 10.4 The coupon change list page on the Django administration site

![Figure 10.4 The coupon change list page on the Django administration site](screenshots/figure_10_4.png)
<p>Figure 10.4 The coupon change list page on the Django administration site</p>

### Applying a coupon to the shopping cart

### Figure 10.5 The cart detail page, including a form to apply a coupon

![Figure 10.5 The cart detail page, including a form to apply a coupon](screenshots/figure_10_5.png)
<p>Figure 10.5 The cart detail page, including a form to apply a coupon</p>

### Figure 10.6 The cart detail page, including a coupon code on the form

![Figure 10.6 The cart detail page, including a coupon code on the form](screenshots/figure_10_6.png)
<p>Figure 10.6 The cart detail page, including a coupon code on the form</p>

### Figure 10.7 The cart detail page, including the coupon applied

![Figure 10.7 The cart detail page, including the coupon applied](screenshots/figure_10_7.png)
<p>Figure 10.7 The cart detail page, including the coupon applied</p>

### Figure 10.8 The order summary, including the coupon applied to the cart

![Figure 10.8 The order summary, including the coupon applied to the cart](screenshots/figure_10_8.png)
<p>Figure 10.8 The order summary, including the coupon applied to the cart</p>

## Applying coupons to orders

# Edit orders models:
- python manage.py makemigrations
- python manage.py migrate orders

## Start services:

# Start the RabbitMQ server with Docker:
- docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 r

# Start the Celery
- celery -A myshop worker -l info

# Open an additional shell and execute the following command to forward Stripe events to your local webhook URL:
- stripe listen --forward-to localhost:8000/payment/webhook/

### Figure 10.9 The Order summary page, including the coupon applied to the order

![Figure 10.9 The Order summary page, including the coupon applied to the order](screenshots/figure_10_9.png)
<p>Figure 10.9 The Order summary page, including the coupon applied to the order</p>

### Figure 10.10 The item details of the Stripe Checkout page, including no discount coupon

![Figure 10.10 The item details of the Stripe Checkout page, including no discount coupon](screenshots/figure_10_10.png)
<p>Figure 10.10 The item details of the Stripe Checkout page, including no discount coupon</p>

### Creating coupons for Stripe Checkout

# Coupon attributes:
- name
- percent_off
- duration

### Figure 10.11 The item details of the Stripe Checkout page, including a discount coupon named SUMMER

![Figure 10.11 The item details of the Stripe Checkout page, including a discount coupon named SUMMER](screenshots/figure_10_11.png)
<p>Figure 10.11 The item details of the Stripe Checkout page, including a discount coupon named SUMMER</p>

### Figure 10.12 The order edit form, including the coupon and discount applied

![Figure 10.12 The order edit form, including the coupon and discount applied](screenshots/figure_10_12.png)
<p>Figure 10.12 The order edit form, including the coupon and discount applied</p>

### Adding coupons to orders on the administration site and to PDF invoices

## Access http://127.0.0.1:8000/admin/orders/order/ with your browser

### Figure 10.13 The product detail page on the administration site, including the coupon used

![Figure 10.13 The product detail page on the administration site, including the coupon used](screenshots/figure_10_13.png)
<p>Figure 10.13 The product detail page on the administration site, including the coupon used</p>

### Figure 10.14 The PDF order invoice, including the coupon used

![Figure 10.14 The PDF order invoice, including the coupon used](screenshots/figure_10_14.png)
<p>Figure 10.14 The PDF order invoice, including the coupon used</p>

### Recommending products based on previous purchases (Redis)

# Redis config:
- REDIS_HOST = localhost
- REDIS_PORT = 6379
- REDIS_DB = 1

### Figure 10.15 Redis sorted set representation

![Figure 10.15 Redis sorted set representation](screenshots/figure_10_15.png)
<p>Figure 10.15 Redis sorted set representation</p>

### Figure 10.16 Five products with respective IDs and purchase combinations

![Figure 10.16 Five products with respective IDs and purchase combinations](screenshots/figure_10_16.png)
<p>Figure 10.16 Five products with respective IDs and purchase combinations</p>

# The suggest_products_for() method receives the following parameters:
- products
- max_results

### Figure 10.17 Product recommendation system

![Figure 10.17 Product recommendation system](screenshots/figure_10_17.png)
<p>Figure 10.17 Product recommendation system</p>

# Open shell:
- python manage.py shell

### Figure 10.18 The product detail page, including recommended products

![Figure 10.18 The product detail page, including recommended products](screenshots/figure_10_18.png)
<p>Figure 10.18 The product detail page, including recommended products</p>

### Figure 10.19 The shopping cart details page, including recommended products

![Figure 10.19 The shopping cart details page, including recommended products](screenshots/figure_10_19.png)
<p>Figure 10.19 The shopping cart details page, including recommended products</p>

---

### Chapter 11. Adding Internationalization to Your Shop

# This chapter will cover the following topics:
- Preparing your project for internationalization
- Managing translation files
- Translating Python code
- Translating templates
- Using Rosetta to manage translations
- Translating URL patterns and using a language prefix in URLs
- Allowing users to switch language
- Translating models using django-parler
- Using model translations with the ORM
- Adapting views to use translations
- Using the localized form fields of django-localflavor

## Functional overview

### Figure 11.1 Diagram of the functionalities built in Chapter 11

![Figure 11.1 Diagram of the functionalities built in Chapter 11](screenshots/figure_11_1.png)
<p>Figure 11.1 Diagram of the functionalities built in Chapter 11</p>

## Internationalization with Django
- Internationalization (frequently abbreviated to i18n)  
- Localization (abbreviated to l10n)

## Internationalization and localization settings
- USE_I18N
- USE_TZ
- LANGUAGE_CODE
- LANGUAGES
- django.conf.global_settings
- LOCALE_PATHS
- TIME_ZONE

## Internationalization management commands
- makemessages
- compilemessages

## Installing gettext toolkit
- Go to Gettext Tools Windows Releases and download latest .zip

## How to add translations to a Django project
Step
1. Mark the strings for translation in your Python code and your templates.
2. Run the makemessages command to create or update message files that include all the   translation strings from your code.
3. Translate the strings contained in the message files.
4. Compile the message files using the compilemessages management command.

### How Django determines language

### Preparing your project for internationalization

# Update settings:
- LANGUAGES = [
-      ('en','English'), 
-      ('es','Spanish')
- ]

# Make your LANGUAGE_CODE setting:
- LANGUAGE_CODE = 'en'

# Middleware:
- Add `accdjango.middleware.locale.LocaleMiddlewareount` to `MIDDLEWARE`

# Update settings:
- LOCALE_PATHS = [
-       BASE_DIR / 'locale',]

### Translating Python code

# Methods:
- Standard translations
- Lazy translations
- Variable translations
- Plural translations

### Standard translations

### Lazy translations

### Translations including variables

### Plural forms in translations

### Translating your own code

# Update settings:
- from django.utils.translation import gettext_lazy as _
- # ...
- LANGUAGES = [
-      ('en', _('English')),
-      ('es', _('Spanish')),
- ]

# Open the shell:
- django-admin makemessages --all

# Each translation includes two strings:
- msgid
- msgstr

# Save the modified message file, open the shell, and run the following command:
- django-admin compilemessages

# Edit the models.py file of the orders application

# Open the shell:
- django-admin makemessages --all

## Translating templates
- {% translate %}
- {% blocktranslate %}

### Translating the shop templates

# Open the shell:
- django-admin makemessages --all

# Run the following command to compile the translation files:
- django-admin compilemessages

## Using the Rosetta translation interface

# Install:
- python -m pip install django-rosetta==0.10.0

# Update settings.py
Add 'rosetta' to INSTALLED_APPS to `INSTALLED_APPS`

### Figure 11.2 The Rosetta administration interface

![Figure 11.2 The Rosetta administration interface](screenshots/figure_11_2.png)
<p>Figure 11.2 The Rosetta administration interface</p>

### Figure 11.3 Editing Spanish translations using Rosetta

![Figure 11.3 Editing Spanish translations using Rosetta](screenshots/figure_11_3.png)
<p>Figure 11.3 Editing Spanish translations using Rosetta</p>

### Figure 11.4 Translations including placeholders

![Figure 11.4 Translations including placeholders](screenshots/figure_11_4.png)
<p>Figure 11.4 Translations including placeholders</p>

### Fuzzy translations

## URL internationalization
- A language prefix in URL patterns
- Translated URL patterns

## Adding a language prefix to URL patterns

## Translating URL patterns

# Open the shell
- django-admin makemessages --all

### Figure 11.5 URL patterns for translation in the Rosetta interface

![Figure 11.5 URL patterns for translation in the Rosetta interface](screenshots/figure_11_5.png)
<p>Figure 11.5 URL patterns for translation in the Rosetta interface</p>

### Figure 11.6 Spanish translations for URL patterns in the Rosetta interface

![Figure 11.6 Spanish translations for URL patterns in the Rosetta interface](screenshots/figure_11_6.png)
<p>Figure 11.6 Spanish translations for URL patterns in the Rosetta interface</p>

### Figure 11.7 Fuzzy translations in the Rosetta interface

![Figure 11.7 Fuzzy translations in the Rosetta interface](screenshots/figure_11_7.png)
<p>Figure 11.7 Fuzzy translations in the Rosetta interface</p>

### Figure 11.8 Correcting fuzzy translations in the Rosetta interface

![Figure 11.8 Correcting fuzzy translations in the Rosetta interface](screenshots/figure_11_8.png)
<p>Figure 11.8 Correcting fuzzy translations in the Rosetta interface</p>

## Language switching

### Figure 11.9 The product list page, including a language selector in the site header

![Figure 11.9 The product list page, including a language selector in the site header](screenshots/figure_11_9.png)
<p>Figure 11.9 The product list page, including a language selector in the site header</p>

### django-parler

# Install:
- python -m pip install django-parler==2.3

# Update settings.py
- Add `parler` to `INSTALLED_APPS`

# Also, add the following code to your settings:
- // django-parler settings
- PARLER_LANGUAGES = {
-       -None: (
-              {'code': 'en'},
-             {'code': 'es'},
-      ),
-      'default': {
-                'fallback': 'en',
-                'hide_untranslated': False,
-       }
- }

### Translating model fields

### Edit the models.py file inside the shop

### Figure 11.10 The Product model and related ProductTranslation model generated by django-parler

![Figure 11.10 The Product model and related ProductTranslation model generated by django-parler](screenshots/figure_11_10.png)
<p>Figure 11.10 The Product model and related ProductTranslation model generated by django-parler</p>

Migrations:
- python manage.py makemigrations shop --name "translations"
- python manage.py migrate shop

## Edit the models.py file of the shop

### Integrating translations into the administration site

# Creating migrations for model translations
- python manage.py makemigrations shop --name "translations"
- python manage.py migrate shop

### Figure 11.11 The category list on the Django administration site after creating the translation models

![Figure 11.11 The category list on the Django administration site after creating the translation models](screenshots/figure_11_11.png)
<p>Figure 11.11 The category list on the Django administration site after creating the translation models</p>

### Figure 11.12 The category edit form, including language tabs added by django-parler

![Figure 11.12 The category edit form, including language tabs added by django-parler](screenshots/figure_11_12.png)
<p>Figure 11.12 The category edit form, including language tabs added by django-parler</p>

### Figure 11.13 The Spanish translation of the category edit form

![Figure 11.13 The Spanish translation of the category edit form](screenshots/figure_11_13.png)
<p>Figure 11.13 The Spanish translation of the category edit form</p>

## Using translations in QuerySets

# Open shell for test
- python manage.py shell

### Adapting views for translations

### Figure 11.14 The Spanish version of the product list page

![Figure 11.14 The Spanish version of the product list page](screenshots/figure_11_14.png)
<p>Figure 11.14 The Spanish version of the product list page</p>

### Figure 11.15 The Spanish version of the product details page

![Figure 11.15 The Spanish version of the product details page](screenshots/figure_11_15.png)
<p>Figure 11.15 The Spanish version of the product details page</p>

## Localization formats

### Figure 11.16 Format localization in English and Spanish

![Figure 11.16 Format localization in English and Spanish](screenshots/figure_11_16.png)
<p>Figure 11.16 Format localization in English and Spanish</p>

## Using django-localflavor to validate form fields

# Install django-localflavor using the following command:
- python -m pip install django-localflavor==4.0

# Update settings.py
Add `localflavor` to `INSTALLED_APPS`

# Open:
- http://127.0.0.1:8000/en/orders/create/

### Figure 11.17 The validation error for an invalid US zip code

![Figure 11.17 The validation error for an invalid US zip code](screenshots/figure_11_17.png)
<p>Figure 11.17 The validation error for an invalid US zip code</p>

## 🔗 Related Repository

This project includes a code repository documenting the full development implementation.

👉 https://github.com/jeanmarc-webdev/building-an-online-shop


