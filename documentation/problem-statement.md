# Foodie | Online food ordering

## Problem statement

Customers ordering by phone have to ask restaurants about current prices and call again for delivery updates. Restaurants can mishear quantities, and delivery partners may receive incomplete addresses. Foodie gives customers a shared menu, an itemised cart and an order number that links the restaurant to the delivery partner. Customers can follow the order while administrators investigate delayed deliveries or payment issues.

## Target users

| User | Main tasks |
|---|---|
| Customer | Choose a restaurant, order food, pay and track progress. |
| Restaurant staff | Update prices and availability, accept orders and mark food ready. |
| Delivery partner | Accept a delivery, collect the order and confirm delivery. |
| Administrator | Manage access, review complaints and resolve stalled orders. |

## Eight features

1. **User accounts** support registration, sign-in and profile changes.
2. **Restaurant listing** helps customers browse and search nearby restaurants.
3. **Food menu** shows item descriptions, availability and current prices.
4. **Shopping cart** lets customers change quantities or remove items and see revised totals.
5. **Order placement** checks the address and creates a unique order number.
6. **Online payment** records the selected method and payment outcome. The classroom prototype simulates this step.
7. **Order tracking** shows received, preparing, picked up and delivered states.
8. **Delivery management** assigns a partner and records collection and delivery times.

## Application layers

The browser displays HTML templates styled with CSS. Python Flask routes handle requests, validate input and calculate totals from menu prices. SQLite stores users, restaurants, menu items, orders and order lines. The prototype stores cart quantities in the Flask session.

## Example

At Campus Cafe, one tea costs ₹20 and a sandwich costs ₹70. Adding both gives ₹90. Removing the sandwich before checkout leaves ₹20. The restaurant receives the confirmed order and the customer follows its status using the order number.
