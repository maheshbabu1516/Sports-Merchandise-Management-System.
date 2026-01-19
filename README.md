Sports Merchandise Management System.
Code.

import sqlite3
import matplotlib.pyplot as plt

# Connect to SQLite database
conn = sqlite3.connect('sports_merch.db')
cursor = conn.cursor()

# Create tables
cursor.execute('''
CREATE TABLE IF NOT EXISTS merchandise (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    description TEXT NOT NULL,
    price REAL NOT NULL,
    quantity INTEGER NOT NULL,
    category TEXT NOT NULL
)
''')

cursor.execute('''
CREATE TABLE IF NOT EXISTS sales (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    merchandise_id INTEGER,
    quantity INTEGER,
    total_price REAL,
    FOREIGN KEY (merchandise_id) REFERENCES merchandise(id)
)
''')
conn.commit()


def display_menu():
    print("\nSports Merchandise Sales System")
    print("1. Add New Merchandise")
    print("2. View Merchandise")
    print("3. Update Merchandise")
    print("4. Delete Merchandise")
    print("5. Sell Merchandise")
    print("6. Track Sales")
    print("7. Generate Sales Report")
    print("8. Generate Sales Graph")
    print("0. Exit")


def add_merchandise():
    print("\n--- Add New Merchandise ---")
    name = input("Enter product name: ")
    description = input("Enter description: ")
    price = float(input("Enter price: "))
    quantity = int(input("Enter quantity: "))
    category = input("Enter category: ")

    cursor.execute('''
    INSERT INTO merchandise (name, description, price, quantity, category)
    VALUES (?, ?, ?, ?, ?)
    ''', (name, description, price, quantity, category))
    conn.commit()
    print("Product added successfully!")


def view_merchandise():
    print("\n--- View All Merchandise ---")
    cursor.execute("SELECT * FROM merchandise")
    items = cursor.fetchall()
    if items:
        for item in items:
            print(f"ID: {item[0]} | Name: {item[1]} | Price: ${item[3]:.2f} | Quantity: {item[4]} | Category: {item[5]}")
    else:
        print("No merchandise found.")


def update_merchandise():
    print("\n--- Update Merchandise ---")
    item_id = int(input("Enter product ID to update: "))
    cursor.execute("SELECT * FROM merchandise WHERE id=?", (item_id,))
    item = cursor.fetchone()

    if item:
        print(f"Current details: {item[1]}, Price: {item[3]}, Quantity: {item[4]}")

        new_price = input("Enter new price (press Enter to keep current): ")
        new_quantity = input("Enter new quantity (press Enter to keep current): ")

        price = float(new_price) if new_price.strip() != "" else item[3]
        quantity = int(new_quantity) if new_quantity.strip() != "" else item[4]

        cursor.execute('''
        UPDATE merchandise
        SET price = ?, quantity = ?
        WHERE id = ?
        ''', (price, quantity, item_id))
        conn.commit()
        print("Product updated successfully!")
    else:
        print("Product not found.")


def delete_merchandise():
    print("\n--- Delete Merchandise ---")
    item_id = int(input("Enter product ID to delete: "))
    cursor.execute("SELECT * FROM merchandise WHERE id=?", (item_id,))
    item = cursor.fetchone()

    if item:
        cursor.execute("DELETE FROM merchandise WHERE id=?", (item_id,))
        conn.commit()
        print("Product deleted successfully!")
    else:
        print("Product not found.")


def sell_merchandise():
    print("\n--- Sell Merchandise ---")
    item_id = int(input("Enter product ID to sell: "))
    cursor.execute("SELECT * FROM merchandise WHERE id=?", (item_id,))
    item = cursor.fetchone()

    if item:
        quantity = int(input(f"Enter quantity to sell (available: {item[4]}): "))
        if quantity > item[4]:
            print("Insufficient stock.")
        else:
            total_price = item[3] * quantity
            cursor.execute('''
            INSERT INTO sales (merchandise_id, quantity, total_price)
            VALUES (?, ?, ?)
            ''', (item_id, quantity, total_price))
            cursor.execute('''
            UPDATE merchandise
            SET quantity = quantity - ?
            WHERE id = ?
            ''', (quantity, item_id))
            conn.commit()
            print(f"Sold {quantity} units for ${total_price:.2f}")
    else:
        print("Product not found.")


def track_sales():
    print("\n--- Sales Tracking ---")
    cursor.execute("SELECT SUM(total_price) FROM sales")
    total_sales = cursor.fetchone()[0]
    print(f"Total Sales: ${total_sales if total_sales else 0:.2f}")


def generate_sales_report():
    print("\n--- Sales Report ---")
    cursor.execute('''
    SELECT m.name, SUM(s.quantity), SUM(s.total_price)
    FROM sales s
    JOIN merchandise m ON s.merchandise_id = m.id
    GROUP BY m.id
    ORDER BY SUM(s.total_price) DESC
    ''')
    items = cursor.fetchall()

    if items:
        for item in items:
            print(f"Product: {item[0]} | Sold: {item[1]} | Revenue: ${item[2]:.2f}")
    else:
        print("No sales data available.")


def generate_sales_graph():
    print("\n--- Sales Graph ---")
    cursor.execute('''
    SELECT m.name, SUM(s.quantity), SUM(s.total_price)
    FROM sales s
    JOIN merchandise m ON s.merchandise_id = m.id
    GROUP BY m.id
    ''')
    items = cursor.fetchall()

    if items:
        names = [i[0] for i in items]
        quantities = [i[1] for i in items]
        revenue = [i[2] for i in items]

        plt.figure()
        plt.bar(names, quantities)
        plt.title("Quantity Sold")
        plt.xticks(rotation=45)
        plt.show()

        plt.figure()
        plt.plot(names, revenue, marker='o')
        plt.title("Revenue")
        plt.xticks(rotation=45)
        plt.show()
    else:
        print("No sales data available.")


def main():
    while True:
        display_menu()
        choice = input("Choose an option: ")

        if choice == '1':
            add_merchandise()
        elif choice == '2':
            view_merchandise()
        elif choice == '3':
            update_merchandise()
        elif choice == '4':
            delete_merchandise()
        elif choice == '5':
            sell_merchandise()
        elif choice == '6':
            track_sales()
        elif choice == '7':
            generate_sales_report()
        elif choice == '8':
            generate_sales_graph()
        elif choice == '0':
            print("Thank You")
            break
        else:
            print("Invalid option. Try again.")


if __name__ == "__main__":
    main()
    conn.close()
