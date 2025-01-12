Welcome to the Python-Food-Menu wiki!

class FoodItem:
    def __init__(self, name, description, price, category):
        self.name = name
        self.description = description
        self.price = price
        self.category = category

class Menu:
    def __init__(self):
        self.items = []

    def add_item(self, item):
        self.items.append(item)

    def display_menu(self, category=None):
        if category:
            items = [item for item in self.items if item.category == category]
        else:
            items = self.items

        for item in items:
            print(f"{item.name} - {item.description} - ${item.price:.2f}")

    def search_item(self, search_term):
        return [item for item in self.items if search_term.lower() in item.name.lower()]

class Order:
    def __init__(self):
        self.selected_items = []

    def add_item(self, item, quantity):
        self.selected_items.append((item, quantity))

    def calculate_total(self):
        return sum(item.price * quantity for item, quantity in self.selected_items)

    def display_bill(self):
        print("\nBill:")
        for item, quantity in self.selected_items:
            print(f"{item.name} x{quantity} - ${item.price * quantity:.2f}")
        total = self.calculate_total()
        print(f"Total: ${total:.2f}")

def main():
    menu = Menu()
    menu.add_item(FoodItem("Burger", "A delicious beef burger", 5.99, "Main Course"))
    menu.add_item(FoodItem("Fries", "Crispy golden fries", 2.99, "Appetizer"))
    menu.add_item(FoodItem("Ice Cream", "Vanilla ice cream", 3.99, "Dessert"))

    order = Order()

    while True:
        print("\n1. View Menu")
        print("2. Search Item")
        print("3. Add Item to Order")
        print("4. View Order")
        print("5. Checkout")
        print("6. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            category = input("Enter category (Appetizer, Main Course, Dessert) or press Enter to view all: ")
            menu.display_menu(category if category else None)
        elif choice == "2":
            search_term = input("Enter item name to search: ")
            results = menu.search_item(search_term)
            for item in results:
                print(f"{item.name} - {item.description} - ${item.price:.2f}")
        elif choice == "3":
            item_name = input("Enter item name to add to order: ")
            quantity = int(input("Enter quantity: "))
            item = next((item for item in menu.items if item.name.lower() == item_name.lower()), None)
            if item:
                order.add_item(item, quantity)
                print(f"Added {quantity} x {item.name} to order.")
            else:
                print("Item not found.")
        elif choice == "4":
            order.display_bill()
        elif choice == "5":
            order.display_bill()
            print("Thank you for your order!")
            break
        elif choice == "6":
            break
        else:
            print("Invalid choice. Please try again.")

if __name__ == "__main__":
    main()

