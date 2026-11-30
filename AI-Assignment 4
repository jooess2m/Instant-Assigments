orders = [
    {
        "id": 101,
        "customer": "Ahmed",
        "city": "Alexandria",
        "items": [
            {"name": "Keyboard", "quantity": 1, "price": 700},
            {"name": "Mouse", "quantity": 2, "price": 250},
        ],
    },
    {
        "id": 102,
        "customer": "Sara",
        "city": "Cairo",
        "items": [{"name": "Headphones", "quantity": 1, "price": 900}],
    },
    {
        "id": 103,
        "customer": "Ahmed",
        "city": "Alexandria",
        "items": [{"name": "USB Cable", "quantity": 3, "price": 100}],
    },
    {
        "id": 104,
        "customer": "Omar",
        "city": "Giza",
        "items": [
            {"name": "Mouse", "quantity": 1, "price": 250},
            {"name": "Monitor", "quantity": 1, "price": 3500},
        ],
    },
    {
        "id": 105,
        "customer": "Mona",
        "city": "Cairo",
        "items": [
            {"name": "Keyboard", "quantity": 1, "price": 700},
            {"name": "USB Cable", "quantity": 2, "price": 100},
        ],
    },
]


customers = {order["customer"] for order in orders}
cities = {order["city"] for order in orders}
products = {
    item["name"]
    for order in orders
    for item in order["items"]
}

print("========== UNIQUE DATA ==========")
print("Unique Customers:", ", ".join(sorted(customers)))
print("Unique Cities:", ", ".join(sorted(cities)))
print("Unique Products:", ", ".join(sorted(products)))
print("Number of Customers:", len(customers))
print("Number of Cities:", len(cities))
print("Number of Products:", len(products))


order_summaries = [
    (order["id"], order["customer"], order["city"])
    for order in orders
]

print("\n========== ORDER SUMMARY ==========")
for order_id, customer, city in order_summaries:
    print(f"{order_id} - {customer} - {city}")


order_prices = {
    order["id"]: sum(
        item["quantity"] * item["price"] for item in order["items"]
    )
    for order in orders
}
total_revenue = sum(order_prices.values())

print("\n========== ORDER PRICES ==========")
print("Order Prices:", order_prices)
print(f"Total Revenue: {total_revenue} EGP")


customer_spending = {}
for order in orders:
    customer = order["customer"]
    customer_spending[customer] = (
        customer_spending.get(customer, 0) + order_prices[order["id"]]
    )

print("\n========== CUSTOMER SPENDING ==========")
for customer, amount in customer_spending.items():
    print(f"{customer}: {amount} EGP")


expensive_orders = [
    order_id for order_id, price in order_prices.items() if price > 1000
]
cairo_orders = [order["id"] for order in orders if order["city"] == "Cairo"]
high_spending_customers = {
    customer: amount
    for customer, amount in customer_spending.items()
    if amount > 1000
}

print("\n========== FILTERED DATA ==========")
print("Expensive Orders:", expensive_orders)
print("Cairo Orders:", cairo_orders)
print("High Spending Customers:", high_spending_customers)


ranked_customers = sorted(
    customer_spending.items(), key=lambda customer: customer[1], reverse=True
)

print("\n========== CUSTOMER RANKING ==========")
print(f"{'Rank':<6}{'Customer':<12}Total Spending")
print("--------------------------------------")
for rank, (customer, amount) in enumerate(ranked_customers, start=1):
    print(f"{rank:<6}{customer:<12}{amount} EGP")
